The reddit install script is a bash script designed for use on Ubuntu Linux. It is supported on Ubuntu 14.04 (Trusty Tahr). The script will install the majority of the reddit stack from scratch. ***Don't run this on a production system or anything with valuable data. We recommend using a dedicated environment (such as a VM) with at least 4GB of RAM***

## Initial server setup
1. Run the server setup as from the .ISO. No LVM for the hard drive and only install the openssh server.
2. SSH into the server
3. Run the commands below
```bash
$ sudo addgroup redditgrp
$ sudo adduser --home /home/redditusr redditusr
$ sudo adduser redditusr redditgrp
$ sudo usermod -aG sudo redditusr
```
4. Log out and log back into your server as redditusr

## Usage
1. Get the [latest version of the install script](https://github.com/thetrentus/Reddit-Test/blob/master/install-reddit.sh).
2. Run the script. (It doesn't need to be invoked as root, but it'll ask for `sudo` as it runs)

```bash
$ wget https://raw.github.com/thetrentus/Reddit-Test/master/install-reddit.sh
$ chmod +x install-reddit.sh
$ sudo ./install-reddit.sh
```
3. Say no after the script downloads the initial files
4. Run `sudo install/install.cfg` and set `REDDIT_DOMAIN` to `REDDIT_DOMAIN=${REDDIT_DOMAIN:-myipor.domain}` where myipor.domain is your server IP address or configured domain name.
5. Run `sudo ./install-reddit.sh` again and say yes. 

This script will download the installer and config from [the reddit github repository](https://github.com/thetrentus/Reddit-Test/tree/master/install) before asking you to reconfigure the config file to make reddit. After step 5 the system will automatically setup reddit.

Reddit is now available and listening on port 80.  Resolving to the appropriate domain name is beyond the scope of this document, but the easiest thing is probably editing `/etc/hosts` on the host machine.  If you used the default domain and have name resolution working correctly, try going to http://reddit.local/

## Test data

To populate the database with test data, including a variety of Accounts, Subreddits, Links and Comments do the following.

```bash
$ cd $REDDIT_HOME/src/reddit
$ reddit-run scripts/inject_test_data.py -c 'inject_test_data()'
```

This will take a while and spew a lot of trace to the console, but the result is a reddit with plenty of test data.

## Troubleshooting

See [[FAQ]] for some common issues.