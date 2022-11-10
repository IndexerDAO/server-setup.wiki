# Host device 
[Hetzner AX41-NVME](https://www.hetzner.com/dedicated-rootserver/ax41-nvme)

## Setup Steps

1. Activate the [Hetzner Rescue System](https://docs.hetzner.com/robot/dedicated-server/troubleshooting/hetzner-rescue-system/) via the [Hetzner Robot administrative panel](https://docs.hetzner.com/robot/general/overview/)

1. Login to your server as `root` via [`ssh`](https://en.wikipedia.org/wiki/Secure_Shell)
    1. Username/Password method

1. Run [`installimage`](https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage/) script.
    1. You may need to update script parameters to reflect your server configuration

    `
installimage -n slimdexor -r no -i images/Ubuntu-2204-jammy-amd64-base.tar.gz -d nvme0n1,nvme1n1 -p /boot:ext3:512M,lvm:vg0:all -v vg0:root:/:ext4:all
`

1. Reboot your machine

    `reboot`