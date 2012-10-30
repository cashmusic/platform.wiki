We've included multiple installers: a web installer for general users that works via upload, a command-line installer for developers, and a cloud installer is in the works for quick Cloud Foundry deploys aimed at multi-user installs. 

##Web Installer  
We've included a web installer specifically meant for installing over FTP to a web host. Just download it [here](https://github.com/cashmusic/platform/downloads), create a new folder for it on your web host, upload, and visit in a web browser. The installer will do the rest. It downloads all release files from our S3 account, moves them into place, and sets up a SQLite database. All you need to do is provide an email address and password after verifying the install location.

##Command-line
Just fork/clone this repo, cd into the new /platform folder, and run: 

```
make install
````

You'll be prompted to choose MySQL or SQLite, choosing SQLite will get you up and running fastest. You'll also be asked to provide a login email and password. 

You will also be given the option to install using default system hashes and forcing HMAC functions for the password hash. The first lets you drop an old SQLite database in place without needing to know the hash from the previous config. The latter basically forces a PHP 5.2 compatible install. (We use the strongest available encryption, but since PHP doesn't do many of the Blowfish crypts well we implement an SHA256 encryption using HMAC functions — not their intended purpose, but they guarantee access to SHA256 where 5.2 password encryption functions do not.)

Next just point Apache or MAMP at the /platform directory and view http://localhost/ in a browser.  

##Cloud installer
More soon. This will use [launcher.io](http://launcher.io) as a base for deploying.
