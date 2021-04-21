
Download Sovrin's repo key and install it\n
`wget https://repo.sovrin.org/sdk/deb/pubkey.gpg && sudo apt-key add pubkey.gpg`

Add the repos for the indy software\n
sudo add-apt-repository "deb https://repo.sovrin.org/sdk/deb xenial stable" && sudo add-apt-repository "deb https://repo.sovrin.org/deb xenial stable"

Update all of the local repos so you can install the software\n
`sudo apt-get update -y`

Install the software and the dependencies (it will pull them all down for you)\n
`sudo apt-get install -y libindy-crypto=0.4.5 python3-indy-crypto=0.4.5 indy-plenum=1.12.4 indy-node indy-cli`

Configure Indy
