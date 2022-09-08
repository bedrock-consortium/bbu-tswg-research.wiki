A network upgrade or pool upgrade is when each node on an Indy network updates the Indy Node software packages and dependencies on the machine.  This can be done manually, of course, however not all upgrades are created equal and some upgrades could potentially cause issues on a network where not all machines are running the same versions of software.  So the manual approach isn't encouraged.  Indy allows for a more automated approach where the upgrade can be better controlled.  Upgrades do not require machine reboots.  The indy-node service will be stopped, the upgrade applied, and the service will be restarted.

Not all of the Stewards have to be present when the network is updated, but it is recommended in case something goes wrong and a node needs to take action.

### The Preparation

There is information that will be useful during an upgrade of an Indy network.

Make sure you have the verkeys for all nodes on the network.  These verkeys were returned in the response when each steward ran `init_indy_node` when provisioning their node.  For Didymium, these have been collected along with each node's DID, and are kept in a document in our Google Docs folder, [Node Operator Validator Registration (Responses)](https://docs.google.com/spreadsheets/d/1-UNocWeP-fIXIjXmPc8cyyW2tqOhR3IUtx1lV2nZTdE/edit#gid=2116182814).  These verkey values will be used when creating the upgrade schedule below.

Make sure you have recorded the package versions for the current, pre-upgrade environment.  These may be important to know if an upgraded node needs to be reverted (covered below).  Packages and versions can be found by running `sudo validator-info -v` and looking for the `Installed_packages` key in the response.

Make sure everyone has the correct apt key for Sovrin packages prior to the upgrade.  Your current keys can be found by running `sudo apt-key list`.  Lynn said to be sure that you have the latest key, you can run:

 ```sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys CE7709D068DB5E88```
 
This command will take no action if the latest key is already in the apt key store.

### The Transaction

The transaction to upgrade a pool of nodes must be run by a trustee in the indy-cli.  By default, on a dev network, only one trustee is needed.  Once auth rules are in place, this normally requires multiple trustees to sign the transaction.  Essentially what happens is that the CLI is telling the nodes to upgrade themselves, telling each node what package to get, what version to get and at what time.

The upgrade can be specified to happen all at once or it can be staged.  If it happens all at once, all nodes will attempt to upgrade at the same time.  This will cause the network to go down for a period of about 5 minutes.  However, if issues could arise between upgraded and non-upgraded nodes on the same network, this may be the safest course.  If the upgrade is staged, each node can be scheduled individually.  In this case, the network will not need to be unavailable at any time and an attentive body of stewards can ensure that problems experienced on a node can be identified early and rollout can be cancelled before other nodes are potentially affected.  It is recommended that each scheduled node in the upgrade have start times that are at least 5 minutes apart.

The packages for each network can certainly be their own, depending on each network's individual needs.  The packages currently used by the Didymium dev network are published by Sovrin.

An example of a scheduled update can be found in [Lynn's Steward onboarding tips and tricks document](https://docs.google.com/document/d/13ti3vd6eXfpO6DvooONAqLwv_IPDfn_C/edit).  Here it is:

_ledger pool-upgrade name=MainNetUpgrade20190128 version=1.6.82 action=start sha256=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 schedule={"GWgp6huggos5HrzHVDy5xeBkYHxPvrRZzjPNAyJAqpjA":"2019-01-28T10:05:00.555000-07:00","BnubzSjE3dDVakR77yuJAuDdNajBdsh71ZtWePKhZTWe":"2019-01-28T10:05:00.555000-07:00","476kwEjDj5rxH5ZcmTtgnWqDbAnYJAGGMgX7Sq183VED":"2019-01-28T10:05:00.555000-07:00","Et6M1U7zXQksf7QM6Y61TtmXF1JU23nsHCwcp1M9S8Ly":"2019-01-28T10:05:00.555000-07:00","D9oXgXC3b6ms3bXxrUu6KqR65TGhmC1eu7SUUanPoF71":"2019-01-28T10:05:00.555000-07:00","8gM8NHpq2cE13rJYF33iDroEGiyU6wWLiU1jd2J4jSBz":"2019-01-28T10:05:00.555000-07:00","HMJedzRbFkkuijvijASW2HZvQ93ooEVprxvNhqhCJUti":"2019-01-28T10:05:00.555000-07:00","8gGDjbrn6wdq6CEjwoVStjQCEj3r7FCxKrA5d3qqXxjm":"2019-01-28T10:05:00.555000-07:00","C8W35r9D2eubcrnAjyb4F3PC3vWQS1BHDg7UvDkvdV6Q":"2019-01-28T10:05:00.555000-07:00","3SD8yyJsK7iKYdesQjwuYbBGCPSs1Y9kYJizdwp2Q1zp":"2019-01-28T10:05:00.555000-07:00","BMFVNmQZPcbn4FhZmmsTHo76nwTQUC8QZJ1FSkXnn63u":"2019-01-28T10:05:00.555000-07:00","BrVSq23mLDYKJaxb9874MMA1ZudNq6YrUHziuMKjbEeL":"2019-01-28T10:05:00.555000-07:00","43b7dodfwaFVHdP4PJHRkYfsjV9BqqBth4uiLoWsYwF2":"2019-01-28T10:05:00.555000-07:00","C4e4rEwPZ4bM341VEL9ysnAgBiMW42RH3UmbriPuzoCb":"2019-01-28T10:05:00.555000-07:00","5WT8V8Km66ut5rv1Yu37UuCoGmoSehZNapfuHkxGSTUH":"2019-01-28T10:05:00.555000-07:00","5fKwygs8KEGoUPGa65qz1oCm7h6Fb7HrML9r4jmZ9cic":"2019-01-28T10:05:00.555000-07:00","7JYQmTE6mBxa5RAZwXAj4bxqetAy64tcEUShqzJjLRrE":"2019-01-28T10:05:00.555000-07:00","TZxmZoXwNk1X5o48pXqbDFz6mTJT5QkiRme9z5p86KQ":"2019-01-28T10:05:00.555000-07:00","Eq7m7GMFKPeq5Ek3HH1PkHxzZ46R9VL1Eube3U9wfjp5":"2019-01-28T10:05:00.555000-07:00","HU8AkmtsqvcfEtvdWAZgZZFfvKYH8vu2YdgkkHrmNDGP":"2019-01-28T10:05:00.555000-07:00","2FZAgVmRC87ZbJXSh6seFi6n7AMfBo9HaCh8HseHi37U":"2019-01-28T10:05:00.555000-07:00","5bQhBNkoFKCFAtCxe1vcXBoq6FsnJ3nWKYwUfyVS3129":"2019-01-28T10:05:00.555000-07:00","58uCeMaEiMHSi8MdEdcgVbpmzMKmiLSYCEz1vxPGJND6":"2019-01-28T10:05:00.555000-07:00","2p77huA99n3pmj5hxYapzXMrEgATHAoQX2CkxS4TNya7":"2019-01-28T10:05:00.555000-07:00"} timeout=15 force=true package=indy-node_

#### Parameters breakdown

To get command line help, in indy-cli type: `ledger pool-upgrade help`.  Run the transaction command in plenty of time before the first scheduled node in order to detect any syntax errors.

**name:** Can be anything.  Lynn suggests that the name contain:

* what is being upgraded
* the date

	For example, `MainNetUpgrade20190128`.  This name should be unique and can be used to cancel a running action.
	
**action:** Possible values:

* start
* cancel

**version:** Version of the package to use.  You need to get the correct version to use by staying in communication with the community that produces the package.

**sha256:** The Sha256 hash (aka checksum) for the given version of the package.  Unfortunately, this value is never checked (per Lynn, a known issue).  Currently just needs to be a valid checksum.

**timeout:** This is how long the CLI will give a node to try to upgrade before it sends back a fail.  In minutes.

**force:** If we are not doing an incremental upgrade and all of the times are the same in the schedule, then force must be true.

Possible values:

* true
* false

**package:** The package to update.

Possible values:

* sovrin
* indy-node

For Didymium, this should be **sovrin**.  This will cause the other necessary packages, like indy-node, to update as a dependency of sovrin.

**schedule:** The schedule takes a list of node verkeys and start times.  Lynn suggests to use the -07:00 type of notation so that times don't have to be converted to UTC first.

A node's verkey can be found by running the command `sudo validator-info` on the node machine and looking for the `Validator DID` value in the response from the command.

### How to get information about another node

Using indy-cli, you can run `ledger get-validator-info nodes=<node_alias>` to find out information about a specific node on the ledger, including package information.  This might be useful, for example, if a node's admin isn't available during an upgrade and you want to know if their upgrade succeeded.

### How to track progress on a node

If monitoring software isn't available for your network, run `sudo validator-info` manually once every minute on the nodes to watch the current machine becoming unreachable and then becoming reachable.  When the machine is reachable again, running `sudo validator-info` on the upgraded node should show the new version of the indy-node and sovrin packages.

If a node goes through the upgrade process but doesn't show the updated package version, we'll have to debug the failure.

```
# The indy node controller manages a node's upgrades.  It also manages the node
#  to make sure it is up and running.  Use this command to see its log and
#  possible upgrade issues
sudo journalctl -u indy-node-control

# To do the same but tail the output so you watch the logging as the node upgrades
sudo journalctl -u indy-node-control -f

# To see indy-node log on a node that had upgrade issues
sudo nano /var/log/indy/bbutestnet/<node_alias>.log
```

### How to cancel the transaction

The transaction that scheduled the upgrades can be cancelled, so that nodes left on the schedule that haven't been upgraded yet won't go through the process.
To cancel, just re-run the same command that kicked off the process but change the value of the **action** parameter from **start** to **cancel**.  Leave all of the other parameters, like **schedule**, unchanged.

### How to revert

You can revert a node back to its previous version of packages and dependencies by running `sudo apt install <package name>=<version>` for each of the packages that were affected by the upgrade.  For example:

```
systemctl stop indy-node

sudo apt install indy-node=1.8.1 indy-plenum=1.8.1 libindy-crypto=0.4.5 python3-base58=1.0.0 python3-dateutil=2.6.1 python3-indy-crypto=0.4.5 python3-intervaltree=2.1.0 python3-ioflo=1.5.4 python3-jsonpickle=0.9.6 python3-libnacl=1.6.1 python3-msgpack=0.4.6-1build1 python3-orderedset=2.0 python3-portalocker=0.5.7 python3-prompt-toolkit=0.57-1 python3-psutil=5.4.3 python3-pygments=2.2.0 python3-pympler=0.5 python3-pyzmq=17.0.0 python3-rlp=0.5.1 python3-rocksdb=0.6.9 python3-semver=2.7.9 python3-sha3=0.2.1 python3-six=1.11.0 python3-sortedcontainers=1.5.7 python3-timeout-decorator=0.4.0 python3-ujson=1.33-1build1 sovrin=1.1.46 sovtoken=0.9.13 sovtokenfees=0.9.13

sudo systemctl daemon-reload

sudo systemctl start indy-node
```