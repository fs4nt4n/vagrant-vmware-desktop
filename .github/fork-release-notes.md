**Unofficial build** of the Vagrant VMware Utility for Windows from this fork, until the fixes are merged upstream. It is not signed by HashiCorp, so Windows SmartScreen may show "Unknown publisher".

## What it fixes

- **VMware Workstation 26H1 and newer on Windows** ([hashicorp/vagrant-vmware-desktop#177](https://github.com/hashicorp/vagrant-vmware-desktop/issues/177), PR [#182](https://github.com/hashicorp/vagrant-vmware-desktop/pull/182)):
  - The installer no longer fails with "requires a valid installation of VMware Workstation".
  - The service detects the 64-bit install and uses VMware's live network configuration (vmnets, NAT port forwards) instead of stale 32-bit registry data.
  - It works with or without the `WOW6432Node` registry workaround.
- **vmrest on VMware 25.x and older**: the utility now detects the SYSTEM account correctly, so `vmrest` starts instead of silently falling back.
- **Renamed guests** (PR [#187](https://github.com/hashicorp/vagrant-vmware-desktop/pull/187), related [#132](https://github.com/hashicorp/vagrant-vmware-desktop/issues/132)): a guest that changes its hostname (for example through `config.vm.hostname`) no longer leaves Vagrant stuck at "Waiting for the VM to receive an address".

## Install

1. Download `vagrant-vmware-utility_<version>_windows_amd64.msi` and check it against `SHA256SUMS`.
2. Run it. It upgrades an installed 1.0.24 in place and keeps your settings and certificates in `C:\ProgramData\HashiCorp\vagrant-vmware-desktop`.
3. Optionally, remove the `WOW6432Node` registry keys you added as the #177 workaround. They are no longer needed.

**To go back** to the official build, uninstall this one, then install the official 1.0.24 MSI from [releases.hashicorp.com](https://releases.hashicorp.com/vagrant-vmware-utility/).

## Tested

- Windows 11 + Workstation 25H2, then the same VM upgraded to 26H1, plus a clean 26H1: installer, service, nested `vagrant up` / `ssh` / forwarded ports / `destroy`, and the renamed-guest lease test.
- Ubuntu 24.04 + Workstation 26H1 for Linux: no change in behaviour.
- macOS: builds only.
