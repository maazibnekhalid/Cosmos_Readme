### Pick latest release for your architecture from:
```bash
#https://go.dev/dl/
#and replace <LATEST_RELEASE>
sudo rm -rf /usr/local/go
wget https://go.dev/dl/go<LATEST_RELEASE>.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.23.8.linux-amd64.tar.gz

echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
```

### initialize with the right chain-id 
```bash
gaiad init merkle --chain-id cosmoshub-4
sudo apt install jq
```


### Set up state sync from here:

https://polkachu.com/state_sync/cosmos
as well as persistent peers and seed peers

### Clone Gaia and Checkout v25.1.1
```bash
cd $HOME
git clone https://github.com/cosmos/gaia.git
cd gaia
git checkout v25.1.1   # v25.x tag
```
### Build & Install gaiad

First build failed due to old Go, then succeeded after toolchain update.
```bash
make install
```

After fixing Go toolchain:
```bash
source /root/.bashrc
hash -r
go version
# go version go1.24.3 linux/amd64

make install
```

Binary ends up at:

/root/go/bin/gaiad

### Download Genesis + Addrbook (initial attempt)
```bash
curl -s https://raw.githubusercontent.com/cosmos/chain-registry/master/cosmoshub/genesis.json \
  > /root/.gaia/config/genesis.json

curl -s https://raw.githubusercontent.com/cosmos/chain-registry/master/cosmoshub/addrbook.json \
  > /root/.gaia/config/addrbook.json
```

Genesis CLI changed in v25, so validation is:
```bash
gaiad genesis validate /root/.gaia/config/genesis.json
```

Problem found: download returned 404 / HTML.
Checked with:
```bash
head -n 5 /root/.gaia/config/genesis.json
wc -c /root/.gaia/config/genesis.json
# output showed: "404: Not Found"
```
### Configure Minimum Gas Price
```bash
sed -i 's/minimum-gas-prices = ""/minimum-gas-prices = "0.0025uatom"/' \
  /root/.gaia/config/app.toml
```
### Configure Seeds
```bash
PEERS=$(curl -s https://raw.githubusercontent.com/cosmos/chain-registry/master/cosmoshub/chain.json \
  | jq -r '[.peers.seeds[] | "\(.id)@\(.address)"] | join(",")')

sed -i "s|^seeds *=.*|seeds = \"$PEERS\"|g" /root/.gaia/config/config.toml
```

### State Sync Attempt (trust height + hash)
```bash
RPC="https://rpc.cosmos.network:443"
LATEST=$(curl -s $RPC/block | jq -r .result.block.header.height)
H=$((LATEST-1000))
HASH=$(curl -s $RPC/block?height=$H | jq -r .result.block_id.hash)

CONFIG=/root/.gaia/config/config.toml
sed -i 's/enable = false/enable = true/' $CONFIG
sed -i "s/trust_height = 0/trust_height = $H/" $CONFIG
sed -i "s/trust_hash = \"\"/trust_hash = \"$HASH\"/" $CONFIG
sed -i 's|rpc_servers = ""|rpc_servers = "https://rpc.cosmos.network:443,https://cosmos-rpc.polkachu.com:443"|' $CONFIG
```

Issue: RPC responses were invalid / timed out, so trust height stayed 0 and snapshots kept getting rejected.

### First Start + Addrbook Panic

Start attempt:
```bash
gaiad start
```

Panic from invalid addrbook:

panic: Error reading file /root/.gaia/config/addrbook.json: json: cannot unmarshal number ...


Fix: remove it and restart.
```bash
rm -f /root/.gaia/config/addrbook.json
gaiad start
```

Then seeds failed DNS lookup (container DNS problem):

lookup seeds.whispernode.com on 127.0.0.53: no such host

### Container DNS Inspection
```bash
cat /etc/resolv.conf
```

Tried override but file is bind-mounted:
```bash
rm -f /etc/resolv.conf
tee /etc/resolv.conf >/dev/null <<'EOF'
nameserver 1.1.1.1
nameserver 8.8.8.8
EOF
# rm: cannot remove '/etc/resolv.conf': Device or resource busy
```

Also noticed ping missing:
```bash
ping -c 2 google.com
# bash: ping: command not found
```
### State Sync Eventually Started, But RPC Light Client Kept Timing Out

Logs showed snapshot discovery and chunk application, but also:

context deadline exceeded

Snapshot rejected

no witnesses connected

State sync became unreliable on this network.

### systemd Service Attempt (fails in container)
```bash
sudo tee /etc/systemd/system/gaiad.service >/dev/null <<'EOF'
[Unit]
Description=Gaia Cosmos Hub Node
After=network-online.target

[Service]
User=root
ExecStart=/root/go/bin/gaiad start
Restart=on-failure
RestartSec=3
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable gaiad
sudo systemctl start gaiad
```

Result:

System has not been booted with systemd as init system (PID 1).
Failed to connect to bus: Host is down


So node must be run in foreground or via tmux/nohup instead.

### Wasm Pinned Codes Panic (from partial state)

On restart after partial state sync:

panic: wasmlckeeper failed initialize pinned codes Error calling the VM: Cache error: Error opening Wasm file for reading


This indicates corrupted/partial wasm state → requires full reset + snapshot restore.

### Full Reset + Snapshot Approach (Minimal Quicksync)

Reset + re-init:
```bash
pkill gaiad || true

CONFIG=/root/.gaia/config/config.toml
sed -i 's/^enable = true/enable = false/' $CONFIG

rm -rf /root/.gaia/data /root/.gaia/wasm
gaiad init maaz --chain-id cosmoshub-4 --home /root/.gaia

curl -sL https://raw.githubusercontent.com/cosmos/chain-registry/master/cosmoshub/genesis.json \
  -o /root/.gaia/config/genesis.json

```
Created missing validator state file:

```bash
mkdir -p /root/.gaia/data
cat > /root/.gaia/data/priv_validator_state.json <<'EOF'
{
  "height": "0",
  "round": 0,
  "step": 0
}
EOF

```
Installed tools (aria2, zstd):
```bash
apt update
apt install -y aria2 lz4 zstd curl jq

```


### Genesis Still Invalid (HTML/404)

After another start:

panic: failed to read genesis ... invalid character ':' after top-level value


Meaning genesis file was not JSON (likely HTML or “404: Not Found”).
Correct fix is always:
```bash
wc -c /root/.gaia/config/genesis.json
head -c 60 /root/.gaia/config/genesis.json; echo
```

If invalid, re-download from a stable source and re-validate.