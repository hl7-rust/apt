# hl7-cli APT Repository

Official Debian/Ubuntu APT repository for **hl7-cli** (latest: `0.6.2`).

## Installation

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://hl7-rust.github.io/apt/hl7-cli.asc | sudo tee /etc/apt/keyrings/hl7-cli.asc >/dev/null
sudo chmod 644 /etc/apt/keyrings/hl7-cli.asc

cat <<SOURCES | sudo tee /etc/apt/sources.list.d/hl7-cli.sources >/dev/null
Types: deb
URIs: https://hl7-rust.github.io/apt
Suites: ./
Signed-By: /etc/apt/keyrings/hl7-cli.asc
SOURCES

sudo apt update
sudo apt install hl7
```

## Available Packages

- [hl7-cli_0.6.2_amd64.deb](https://hl7-rust.github.io/apt/hl7-cli_0.6.2_amd64.deb)
- [hl7-cli_0.6.2_arm64.deb](https://hl7-rust.github.io/apt/hl7-cli_0.6.2_arm64.deb)

