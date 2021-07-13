## CLI Node used for key generation

**Download Sovrin's repo key and install it**
```
wget https://repo.sovrin.org/sdk/deb/pubkey.gpg && sudo apt-key add pubkey.gpg
```
**Add the repos for the indy software**
```
sudo add-apt-repository "deb https://repo.sovrin.org/sdk/deb xenial stable" && sudo add-apt-repository "deb https://repo.sovrin.org/deb xenial stable"
```
**Update all of the local repos so you can install the software**
```
sudo apt-get update -y
```
**Install the software and the dependencies (it will pull them all down for you)**
```
sudo apt-get install -y indy-cli
```

## Indy Node install

**Download Sovrin's repo key and install it**
```
wget https://repo.sovrin.org/sdk/deb/pubkey.gpg && sudo apt-key add pubkey.gpg
```
**Add the repos for the indy software**
```
sudo add-apt-repository "deb https://repo.sovrin.org/sdk/deb xenial stable" && sudo add-apt-repository "deb https://repo.sovrin.org/deb xenial stable"
```
**Update all of the local repos so you can install the software**
```
sudo apt-get update -y
```
**Install the software and the dependencies (it will pull them all down for you)**

```
sudo apt-get install -y libindy-crypto=0.4.5 python3-indy-crypto=0.4.5 indy-plenum=1.12.4 indy-node
```
**If you just want to copy and paste the above into the terminal and run it - copy below**

```
wget https://repo.sovrin.org/sdk/deb/pubkey.gpg && sudo apt-key add pubkey.gpg
sudo add-apt-repository "deb https://repo.sovrin.org/sdk/deb xenial stable" && sudo add-apt-repository "deb https://repo.sovrin.org/deb xenial stable"
sudo apt-get update -y
sudo apt-get install -y libindy-crypto=0.4.5 python3-indy-crypto=0.4.5 indy-plenum=1.12.4 indy-node
```

## Configure Indy

**Set the network on the Indy Node**

edit /etc/indy/indy_config.py

change NETWORK_NAME = None to NETWORK_NAME = 'bbutestnet'

**Pick your host name and generate the seeds - Replace YOUR_HOST_NAME with what you want to call your node**
```
init_indy_node YOUR_HOST_NAME YOUR_NODE_IP 9701 YOUR_OTHER_NODE_IP 9702
```
The last three entries will be used for the spreadsheet for the Genesis.
```
Verification key is DKVxG2fXXTU8yT5N7hGEbXB3dfdAnYv1JczDUHpmDxya
BLS Public key is 3WFpdbg7C5cnLYZwFZevJqhubkFALBfCBBok15GdrKMUhUjGsk3jV6QKj6MZgEubF7oqCafxNdkm7eswgA4sdKTRc82tLGzZBd6vNqU8dupzup6uYUf32KTHTPQbuUM8Yk4QFXjEf2Usu2TJcNkdgpyeUSX42u5LqdDDpNSWUK5deC5
Proof of possession for BLS key is QwDeb2CkNSx6r8QC8vGQK3GRv7Yndn84TGNijX8YXHPiagXajyfTjoR87rXUu4G4QLk2cF8NNyqWiYMus1623dELWwx57rLCFqGh7N4ZRbGDRP4fnVcaKg1BcUxQ866Ven4gw8y4N56S5HzxXNBZtLYmhGHvDtk6PFkFwCvxYrNYjh
```
**On your CLI host - not your node - generate your DID as the Steward or Trustee**

Pick a key to use for the wallet that is secure - change <wallet_key> for that secure key
```
indy-cli
wallet create my_wallet key=<wallet key>
wallet open my_wallet key=<wallet key>
did new
```
Save this information and record this information in the Genesis spreadsheet on the BBU Tech Group

**Once we have the 4 nodes ready download each tab of the spreadsheet - one will be the nodes and one will be the trustees**

Copy these to the node and remember their names and locations on the node.

Grab the genesis creating tool
```
wget https://raw.githubusercontent.com/sovrin-foundation/steward-tools/master/create_genesis/genesis_from_files.py
```
**On the node create the genesis information**
```
python3 genesis_from_files.py --pool bbutestnetpool --domain bbutestnet --trustees trustees.csv --stewards indy_nodes.csv
```
copy those files to the /var/lib/indy/bbutestnet directory as the following as the indy user
```
cp bbutestnet_genesis /var/lib/indy/bbutestnet/domain_transactions_genesis
cp bbutestnetpool_genesis /var/lib/indy/bbutestnet/pool_transactions_genesis
```

**STILL VALIDATING - MAYBE MISSING STEPS - NH**

The logs for the node on this network will be in /var/logs/indy/<network_name>. Look there for any errors.


**Have indy-node start upon reboot**

```
sudo systemctl start indy-node
sudo systemctl status indy-node
sudo systemctl enable indy-node
sudo validator-info
```

If for some reason the node does not start via the scripts:

**Start the node**
```
start_indy_node <node_name> <node_ip> 9701 <node_ip_2> 9702 &
```

