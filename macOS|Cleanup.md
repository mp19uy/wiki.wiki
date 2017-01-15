# Homebrew Cache
(from `man brew`)

You can clean the homebrew cache with the following command:  

    brew cleanup [-n] [-s]

* Without parameters, it does the following:  
For  all installed or specific formulae, remove any older versions from the cellar. In addition, old downloads from the Homebrew download-cache are deleted.

* If `-n` is passed, show what would be removed, **but do not actually remove anything**.

* If `-s` is passed, scrubs the cache, removing downloads **for even the latest versions of formulae**.  
Note downloads for any installed formulae will still not be deleted. If you want to delete those too: **`rm -rf $(brew --cache)`**
        

