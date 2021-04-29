
**Download Sovrin's repo key and install it**

`wget https://repo.sovrin.org/sdk/deb/pubkey.gpg && sudo apt-key add pubkey.gpg`

**Add the repos for the indy software**

`sudo add-apt-repository "deb https://repo.sovrin.org/sdk/deb xenial stable" && sudo add-apt-repository "deb https://repo.sovrin.org/deb xenial stable"`

**Update all of the local repos so you can install the software**

`sudo apt-get update -y`

**Install the software and the dependencies (it will pull them all down for you)**

`sudo apt-get install -y libindy-crypto=0.4.5 python3-indy-crypto=0.4.5 indy-plenum=1.12.4 indy-node indy-cli`

**If you just want to copy and paste the above into the terminal and run it - copy below**

```
wget https://repo.sovrin.org/sdk/deb/pubkey.gpg && sudo apt-key add pubkey.gpg
sudo add-apt-repository "deb https://repo.sovrin.org/sdk/deb xenial stable" && sudo add-apt-repository "deb https://repo.sovrin.org/deb xenial stable"
sudo apt-get update -y
sudo apt-get install -y libindy-crypto=0.4.5 python3-indy-crypto=0.4.5 indy-plenum=1.12.4 indy-node indy-cli
```

**Have indy-node start upon reboot**

```
sudo systemctl start indy-node
sudo systemctl status indy-node
sudo systemctl enable indy-node
```

**Configure Indy**

**Set the network**

edit /etc/indy/indy_config.py

set NETWORK_NAME = None to NETWORK_NAME = 'bbu_testnet'

**Pick your host name and generate the seeds - Replace YOUR_HOST_NAME with what you want to call your node**

`init_indy_node YOUR_HOST_NAME 0.0.0.0 9701 0.0.0.0 9702 [--seed 111111111111111111111111111YOUR_HOST_NAME]`

**Grab the fake genesis file and load it**

```
wget https://raw.githubusercontent.com/bedrock-consortium/bbu-tswg-research/main/dev_genesis_fake
indy-cli
indy> pool create bbudev-pool gen_txn_file=dev_genesis_fake
```

STOPPING Here - need to validate - NH
