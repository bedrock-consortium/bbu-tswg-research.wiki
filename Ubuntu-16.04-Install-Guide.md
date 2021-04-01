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

`apt-get install -y git wget python3 python3-pip python-setuptools python3-nacl apt-transport-https ca-certificates supervisor`

`sudo pip3 install setuptools`

Install Indy

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys CE7709D068DB5E88 || apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys CE7709D068DB5E88`
        
`sudo echo "deb https://repo.sovrin.org/deb xenial master" >> /etc/apt/sources.list`

`sudo apt-get update -y && apt-get install -y python3-pyzmq indy-plenum indy-node python3-indy-crypto libindy-crypto python3-orderedset python3-psutil python3-pympler vim`

`sudo apt-get install indy-node` **<< Broken dependencies here - stopping point to investigate**
