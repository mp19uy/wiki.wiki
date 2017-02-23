# Firewall
* Litlle Snitch: https://www.obdev.at/products/littlesnitch/index.html
* Hands Off: https://www.oneperiodic.com/products/handsoff/

# ComputerName vs. LocalHostName vs. HostName on OS X
> (taken from this blog: http://ilostmynotes.blogspot.com/2012/03/computername-vs-localhostname-vs.html)  

Hostnames on OS X are...complicated. Using **`scutil`** is probably the easiest way to get at them, although there are others. It looks like scutil just parses this plist:

    /Library/Preferences/SystemConfiguration/preferences.plist

> Note: If you want to get/set these values without shelling out to scutil, check out `SCPreferencesPathGetValue` and `SCPreferencesPathSetValue` part of the [SystemConfiguration Framework](https://developer.apple.com/reference/systemconfiguration) called from python like [this](https://code.google.com/p/pymacadmin/source/browse/lib/PyMacAdmin/SCUtilities/SCPreferences.py).

## ComputerName
This is the computer name visible in the GUI in Preferences | Sharing | Computer Name and the scutil manpage describes it as **'The user-friendly name for the system.'**

    scutil --get ComputerName

> Apple [says](http://images.apple.com/server/docs/Worksheet_v10.4.pdf):  
The AppleTalk name and the default name used for SLP/DA. The Network browser in the Finder uses SMB/CIFS to find computers that provide Windows file sharing.

SCPreferencesPath: `/System/System/ComputerName`

## LocalHostName
This appears to be only used for Bonjour-aware services on the local network.

    scutil --get LocalHostName

> Apple [says](http://images.apple.com/server/docs/Worksheet_v10.4.pdf):  
The name that designates a computer on a local subnet.
>
> and as of [10.6](http://support.apple.com/kb/HT3473):  
Host names that contain only one label in addition to local, for example "My-Computer.local", are resolved using Multicast DNS (Bonjour) by default. Host names that contain two or more labels in addition to local, for example "server.domain.local", are resolved using a DNS server by default.

SCPreferencesPath: `/System/Network/HostNames/LocalHostName`

## HostName
The name associated with hostname(1) and gethostname(3). Displayed in the default terminal command prompt (user@hostname).

    scutil --get HostName

> Apple [says](http://support.apple.com/kb/HT3473):  
You can’t specify this name during server setup. Server Assistant sets the host name to AUTOMATIC in /etc/hostconfig. This setting causes the server’s host name to be the first name that’s true in this list:
    - The name provided by the DHCP or BootP server for the primary IP address
    - The first name returned by a reverse DNS (address-to-name) query for the primary IP address
    - The local hostname
    - The name “localhost”

SCPreferencesPath: `/System/System/HostName`


# Remote Desktop (MAC -> Ubuntu)
http://www.makeuseof.com/tag/ubuntu-remote-desktop-builtin-vnc-compatible-dead-easy/
Usando Screen Sharing
http://interwebworld.co.uk/2014/11/23/fix-screen-sharing-mac-os-x-ubuntu/
