## # Work in progress

Note your IPs for public and private

Update your system

`sudo apt-get update`

`sudo apt-get -y upgrade`

`sudo apt-get -y dist-upgrade`

`sudo apt-get -y autoremove
`


Reboot if necessary

Install dependencies

**ADD HERE**

Install Indy

`wget -qO - https://repo.sovrin.org/deb/pubkey.gpg | sudo apt-key add -`

`sudo bash -c 'echo "deb https://repo.sovrin.org/deb xenial stable" >> /etc/apt/sources.list'`

`sudo apt-get update`

`sudo apt-get install indy-node` **<< Broken dependencies here - stopping point to investigate**
