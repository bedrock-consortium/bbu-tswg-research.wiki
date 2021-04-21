## # Work in progress

Note your IPs for public and private

# Install environment

Update your sources and install dependencies

`sudo apt-get update -y && sudo apt-get install -y 
        git 
        wget 
        python3.5 
        python3-pip 
        python-setuptools 
        python3-nacl 
        apt-transport-https 
        ca-certificates 
        supervisor`

Install python setuptools version compatible with Indy (DO NOT PIP3 RUN AS SUDO)

`pip3 install -U 
        pip==9.0.3 
        setuptools`

Pull in the keys for Indy/Sovrin

`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys CE7709D068DB5E88
indy_stream='master'`

`wget https://repo.sovrin.org/sdk/deb/pubkey.gpg && sudo apt-key add pubkey.gpg`

`sudo add-apt-repository "deb https://repo.sovrin.org/sdk/deb xenial stable" &&`
`sudo add-apt-repository "deb https://repo.sovrin.org/deb xenial stable"`

`sudo apt-get update -y`


Install Indy and more dependencies

`sudo apt-get install -y libindy-crypto=0.4.5 python3-indy-crypto=0.4.5 indy-plenum=1.12.4 indy-node indy-cli`

`wget https://repo.sovrin.org/sdk/deb/pubkey.gpg && sudo apt-key add pubkey.gpg

sudo add-apt-repository "deb https://repo.sovrin.org/sdk/deb xenial stable" && sudo add-apt-repository "deb https://repo.sovrin.org/deb xenial stable"

sudo apt-get update -y

sudo apt-get install -y libindy-crypto=0.4.5 python3-indy-crypto=0.4.5 indy-plenum=1.12.4 indy-node indy-cli
`

Configure Indy
