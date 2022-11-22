## Host device 
[Hetzner AX41-NVME](https://www.hetzner.com/dedicated-rootserver/ax41-nvme)
> The AX41-NVMe Dedicated Root Server houses the powerful third generation Ryzen™ 5 3600 CPU from AMD, which is based on Zen 2 architecture. With two speedy 512 NVME SSDs and 64 GB of DDR4 RAM, this model is perfect for creative workloads and applications that have high multi-threading requirements. 
>
> -Hetzner Docs

## Setup Steps

1. Activate the [Hetzner Rescue System](https://docs.hetzner.com/robot/dedicated-server/troubleshooting/hetzner-rescue-system/) via the [Hetzner Robot administrative panel](https://docs.hetzner.com/robot/general/overview/)

1. Login to your server as `root` via [`ssh`](https://en.wikipedia.org/wiki/Secure_Shell)
    1. Username/Password method

    `ssh root@148.251.235.145`

1. Run [`installimage`](https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage/) script.
    1. You may need to update script parameters to reflect your server configuration as this reflects AX41-NVME specs

    `
installimage -n slimdexor -r no -i images/Ubuntu-2204-jammy-amd64-base.tar.gz -d nvme0n1,nvme1n1 -p /boot:ext3:512M,lvm:vg0:all -v vg0:root:/:ext4:all
`

1. Reboot your machine

    `reboot`

1. Add your public ssh key to the server

    ```
    nano ~/.ssh/authorized_keys
    #add your public key
    ctrl + x
    y
    ```