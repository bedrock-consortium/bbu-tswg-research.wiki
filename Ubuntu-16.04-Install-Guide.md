## # Work in progress

Note your IPs for public and private

Update your system

`apt-get update`

`apt-get -y upgrade`

`apt-get -y dist-upgrade`

`apt-get -y autoremove
`


Reboot if necessary

Install dependencies

**ADD HERE**

Install Indy

`wget -qO - https://repo.sovrin.org/deb/pubkey.gpg | sudo apt-key add -`

`sudo bash -c 'echo "deb https://repo.sovrin.org/deb xenial stable" >> /etc/apt/sources.list'`

`sudo apt-get update`

`sudo apt-get install indy-node` **<< Broken dependencies here - stopping point to investigate**
