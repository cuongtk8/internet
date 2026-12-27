# internet

> **Note:** an old note, no longer maintained. WARP CLI commands may have changed since. Follow the rules of the network you are on.

> Connect to the world | Setup VPN for Linux.

A small note on setting up the Cloudflare WARP client on Linux, with shell aliases to turn it on and off.

## Installation first

### 1. Setup WARP Client

```sh
sudo apt install cloudflare-warp
warp-cli register
warp-cli connect
curl https://www.cloudflare.com/cdn-cgi/trace/
```

### 2. Setup alias to turn on/off VPN

```sh
code ~/.zshrc
```

Add some "magic code" to .zshrc file.

```sh
alias internet='warp-cli connect'
alias internet_on='warp-cli connect'
alias internet_off='warp-cli disconnect'
```

```sh
source ~/.zshrc
```

## And cheers!!

### Turn on VPN
```sh
internet
# or
internet_on
```

### Turn off VPN
```sh
internet_off
```
