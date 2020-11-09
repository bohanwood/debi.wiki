Debian 10 Buster supports UEFI Secure Boot.

In the Hyper-V virtual machine settings, set the Secure Boot template to 'Microsoft UEFI Certificate Authority'. [See](https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/learn-more/generation-2-virtual-machine-security-settings-for-hyper-v#secure-boot-setting-in-hyper-v-manager)

Note that `--no-install-recommends` flag should **not** be used, since [grub-efi-amd64-bin](https://packages.debian.org/buster/grub-efi-amd64-bin) recommends [grub-efi-amd64-signed](https://packages.debian.org/sid/grub-efi-amd64-signed), which contains the binaries signed by Debian UEFI CA and is required for Secure Boot.