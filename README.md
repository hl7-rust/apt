# hl7 APT Repository

Official Debian/Ubuntu APT repository for **hl7** (latest: `0.9.0`).

## Installation

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://hl7-rust.github.io/apt/hl7.asc | sudo tee /etc/apt/keyrings/hl7.asc >/dev/null
sudo chmod 644 /etc/apt/keyrings/hl7.asc

cat <<SOURCES | sudo tee /etc/apt/sources.list.d/hl7.sources >/dev/null
Types: deb
URIs: https://hl7-rust.github.io/apt
Suites: ./
Signed-By: /etc/apt/keyrings/hl7.asc
SOURCES

sudo apt update
sudo apt install hl7
```

## Available Packages

- [hl7_0.7.0_amd64.deb](https://hl7-rust.github.io/apt/hl7_0.7.0_amd64.deb)
- [hl7_0.7.0_arm64.deb](https://hl7-rust.github.io/apt/hl7_0.7.0_arm64.deb)
- [hl7_0.8.0_amd64.deb](https://hl7-rust.github.io/apt/hl7_0.8.0_amd64.deb)
- [hl7_0.8.0_arm64.deb](https://hl7-rust.github.io/apt/hl7_0.8.0_arm64.deb)
- [hl7_0.9.0_amd64.deb](https://hl7-rust.github.io/apt/hl7_0.9.0_amd64.deb)
- [hl7_0.9.0_arm64.deb](https://hl7-rust.github.io/apt/hl7_0.9.0_arm64.deb)
- [hl7-cli_0.6.2_amd64.deb](https://hl7-rust.github.io/apt/hl7-cli_0.6.2_amd64.deb)
- [hl7-cli_0.6.2_arm64.deb](https://hl7-rust.github.io/apt/hl7-cli_0.6.2_arm64.deb)

