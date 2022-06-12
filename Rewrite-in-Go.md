## Why Go?

* i want to learn Go
* feel more safe to have type safety
* awesome tooling ([GoReleaser](https://goreleaser.com) FTW)
* single binary with no dependency
* allow the use of the [official WireGuard library](https://pkg.go.dev/golang.zx2c4.com/wireguard/wgctrl) instead of parsing shell command ouput

## Breaking changes

* config file path and format has changed: `/etc/wirelogd.cfg` -> `/etc/wirelogd/config.{toml,yaml,json}`
* `sudo` setting has been removed, please use `cap_net_admin` capability instead
* log output format has changed
* support for [Wg Gen Web](https://github.com/vx3r/wg-gen-web) has been dropped for now, i plan to re-add it later with other options (ie. parsing WireGuard config for comments)

## What is the future for the Python version?

* it is in maintenance mode
* i will gladly accept patches on the `python` branch
* i will try to fix issues in low effort mode
* i will make 0.x.y releases if needed