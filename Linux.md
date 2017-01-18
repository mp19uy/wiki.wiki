# Linux

## Make sudo session last longer
    
    sudo visudo

Replace ` Defaults      env_reset` with ` Defaults      env_reset,timestamp_timeout=x` where **x** is the ammount of minutes.  
If x is set -1, it will ask the user password only once per session.  
If you want to modify the timeout for a specific user you can use: `Defaults:user      timestamp_timeout=x`

http://superuser.com/a/149740