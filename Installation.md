switchboard is a single binary. Install it on every machine that runs agents, and on the machine
you work from if that is a different one.

## Requirements

- Linux, macOS or a BSD (on Windows: inside WSL)
- GNU screen, tested with 4.09 and 5.0; the packages install it as a dependency
- Go 1.26 or newer, only to build from source
- For other hosts: ssh access without a password prompt, for example with a key in your ssh agent

## Debian, Ubuntu and derivatives (apt)

For amd64, arm64 and armhf, from the signed apt repository:

```sh
curl -fsSL https://pkg.switchboard.jens-schendel.com/signing-key.asc | sudo gpg --dearmor -o /usr/share/keyrings/switchboard.gpg
echo "deb [signed-by=/usr/share/keyrings/switchboard.gpg] https://pkg.switchboard.jens-schendel.com/apt stable main" | sudo tee /etc/apt/sources.list.d/switchboard.list
sudo apt update
sudo apt install switchboard
```

## Fedora, RHEL and openSUSE (dnf)

```sh
sudo rpm --import https://pkg.switchboard.jens-schendel.com/signing-key.asc
sudo tee /etc/yum.repos.d/switchboard.repo <<'EOF'
[switchboard]
name=switchboard
baseurl=https://pkg.switchboard.jens-schendel.com/rpm/stable/$basearch
enabled=1
gpgcheck=1
gpgkey=https://pkg.switchboard.jens-schendel.com/signing-key.asc
EOF
sudo dnf install switchboard
```

## Homebrew (macOS and Linux)

```sh
brew install jagottsicher/switchboard/switchboard
```

## What the packages do

- install GNU screen as a dependency,
- put `switchboard` into `/usr/bin` (Homebrew: its own `bin`) and add the short name `swb`,
- install the README and SECURITY.md under `/usr/share/doc/switchboard`,
- bring the SSH server for guests as a service that is **not** enabled until you enable it
  (systemd user unit `switchboard-guests`, or `brew services start switchboard`), see [[Guests]].

Updates come with `apt upgrade`, `dnf upgrade` or `brew upgrade`. The `.deb` and `.rpm` files are
also attached to every [release](https://github.com/jagottsicher/switchboard/releases).

## Release archives

Every release has binaries for Linux (amd64, arm64, ARMv7, ARMv6), macOS (amd64, arm64), FreeBSD
(amd64, ARMv7), OpenBSD and NetBSD (amd64, arm64):

```sh
sha256sum -c --ignore-missing checksums.txt
tar xzf switchboard_*_linux_amd64.tar.gz
install -m 0755 switchboard ~/.local/bin/
ln -sf switchboard ~/.local/bin/swb      # optional short name
```

To update, do the same with a newer release.

## From source

```sh
go install github.com/jagottsicher/switchboard/cmd/switchboard@latest
```

The binary ends up in `$(go env GOPATH)/bin`, usually `~/go/bin`; set `GOBIN` to put it
elsewhere. `@develop` gives you the current development state:

```sh
GOBIN=~/.local/bin go install github.com/jagottsicher/switchboard/cmd/switchboard@develop
```

## The short name `swb`

`swb` is the same program under a shorter name; every command works the same way. The packages
create it. Otherwise add it yourself:

```sh
ln -s switchboard "$(dirname "$(command -v switchboard)")/swb"  # works in scripts and over ssh
alias swb=switchboard                                        # interactive shells only
```

## Switching from a self-built binary to a package

If `switchboard --version` still shows an old or self-built version after installing a package,
an older binary comes first in your `PATH`. See
[Troubleshooting](Troubleshooting#the-version-is-wrong-after-installing-a-package).

## Next steps

1. `switchboard hooks install` on every machine that runs agents ([[Agent Status and Hooks]]).
2. Open the overview: `switchboard` ([[Quick Start]]).
3. Optionally add other machines ([[Several Hosts]]).
