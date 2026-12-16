# DevNexus package repositories

## Debian / Ubuntu (APT)

```bash
# Unsigned for now (a signed keyring will be published here later):
echo "deb [trusted=yes] https://devxnexuspro.github.io/DevNexus/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/devnexus.list

sudo apt update && sudo apt install dev-nexus
```

## Fedora / RHEL (DNF)

```bash
sudo curl -fsSL -o /etc/yum.repos.d/devnexus.repo \
  https://devxnexuspro.github.io/DevNexus/devnexus.repo
sudo dnf install dev-nexus
```

## Arch Linux (devnexus repo)

```bash
# /etc/pacman.conf:
# [devnexus]
# SigLevel = Never
# Server = https://devxnexuspro.github.io/DevNexus/arch/$arch
sudo pacman -Sy devnexus
```
