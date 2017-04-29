# Linux

## Make sudo session last longer
    
    sudo visudo

Replace ` Defaults      env_reset` with ` Defaults      env_reset,timestamp_timeout=x` where **x** is the ammount of minutes.  
If x is set -1, it will ask the user password only once per session.  
If you want to modify the timeout for a specific user you can use: `Defaults:user      timestamp_timeout=x`

http://superuser.com/a/149740

## Install oh-my-zsh without sudo

1 -> http://stackoverflow.com/a/15293565/1710845  
2 -> http://superuser.com/a/1114839/175518


## Centos 7

### Change timezone
http://unix.stackexchange.com/a/213114


## Open WRT
### Add SWAP
    
    opkg update
    opkg install block-mount
    dd if=/dev/zero of=/swapfile count=10000 bs=1k
    mkswap /swapfile
    swapon /swapfile