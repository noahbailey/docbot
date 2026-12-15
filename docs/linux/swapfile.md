# Swap File

Create an empty file:

    sudo fallocate -l 4G /swap.img

Set permissions:

    sudo chmod 0600 /swap.img

Configure swap & make active:

    sudo mkswap /swap.img
    sudo swapon /swap.img

Make swap persistent on reboot:

`/etc/fstab`

    /swap.img    none    swap    sw    0    0

