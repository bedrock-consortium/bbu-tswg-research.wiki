# Onboard a new node checklist

## Pre-onboarding

#### Education and Node provisioning

The prospective Steward should read and understand, at a minimum, the authoritative reference [Sovrin Validator Preparation Guide v3](https://docs.google.com/document/d/18MNB7nEKerlcyZKof5AvGMy0GP9T82c4SWaxZkPzya4/edit#) and
[Notes from a real onbodarding](https://github.com/bedrock-consortium/bbu-tswg-research/wiki/Ubuntu-16.04-Install-Guide-for-Node-and-CLI).  The node machine should be provisioned as documented in the Sovrin Validator Preparation Guide, stopping at section 3.5.  All questions and concerns should be discussed and addressed prior to the onboarding meeting.

#### Gather information

Information is required from the new node provider.  IP addresses and ports for both node and client interfaces, DID and verkey for new Steward, keys from init_indy_node, etc.

#### Verify legal documents

Once required, the Trustee should ensure any documents required to be signed by new Stewards, per Bedrock governance, are in place.

#### Schedule the onboarding meeting

This is when the onboarding will happen.
* A Trustee should be identified to lead the meeting.
* All Trustees and Stewards, at a minimum, should be notified when the meeting will take place.
* They, in turn, should notify those that may have particular need for network stability for a very specific period of time.  For example, people demoing at a conference.  We should eventually come up with a Slack channel that is publicly accessible where we can broadcast maintenance and update notices.

No maintenance should be done on any node on the ledger for at least 48 hours prior to the onboarding and for at least 24 hours after the onboarding in an effort to have a stable network during the onboarding.  This will also minimize undesirable noise in the logs should problem determination need to take place as a result of the onboarding.

## Onboarding meeting

#### Command line access, sharing

The new Steward should be able to access their node via SSH or other means so that a Bedrock Trustee can visually verify the environment that the node will be running in.  This can be accomplished in person or via an online meeting platform such as Webex, Zoom, etc.  The new Steward will need to be able to share their screen in this platform.  The goal here is to avoid as many common configuration mistakes as possible so as to not destabilize the network when the new node joins.  A meeting platform should be agreed upon by the new Steward and the Trustee prior to the onboarding meeting.

#### Check connectivity

From another node on the network make sure that the new node is reachable:

* On new node: `nc -l <node_ip_local_address> <node_port>`. node\_ip\_local\_address should match the value used in init\_indy\_node parameters.
* On existing node: `nc -vz <node_public_ip_address> <node_port>`
* Should return `Connection to <node_ip_address> <node_port> port [tcp/*] succeeded!` on success.

From new node machine, make sure all other nodes on network are reachable.  This is done to try ensure all nodes that need to modify firewall rules have done so.

* On new node: `nc -vz <node_public_ip_address> <node_port>`
* Should return `Connection to <node_public ip_address> <node_port> port [tcp/*] succeeded!` on success.

#### Check timezone on new node

The clock on the new node should be UTC.  If not, run: `sudo timedatectl set-timezone UTC` 

#### Check reachable, consensus

Make sure all nodes are reachable and that the nodes are in consensus.  From the Trustee's node:

```
sudo validator-info
sudo validator-info -v | grep consensus
```

#### Add Steward to ledger

From indy-cli running as Trustee:

```
ledger nym did=<new_steward_did> verkey=~<new_steward_verkey> role=STEWARD
```

#### Check reachability from Trustee node

1. From another node on the network make sure that the new node is still reachable:
	* On new node: `nc -l <node_ip_local_address> <node_port>`. node_ip_local_address should match the value used in init_indy_node parameters.
	* On existing node: `nc -vz <node_public_ip_address> <node_port>`
	* Should return `Connection to <node_ip_address> <node_port> port [tcp/*] succeeded!` on success.
2. The above step should be used to check both node ip and port and also client ip and port.  The client ip and port should be public and addressable from any machine on the internet.

#### Verify setup on new node machine

From the new node machine:

3. Verify package version numbers of Indy node dependencies match those on existing nodes on the network

	```
	dpkg -l | grep indy
	dpkg -l | grep sovrin
	```

4. `ip a`
	* note IP address(es).  Should include the local ip address(es) used when `init_indy_node` was run.
	* the goal here is to verify that the ip addresses used in subsequent steps actually match the ip address for this machine.
4. `cat /etc/indy/indy.env`
	* verify addresses are those local addresses used in the `init_indy_node` command and returned from `ip a` above.
	* double and triple check the NODE_NAME value, make sure that is what is used as the alias value on the ledger node command to follow later
3. `cat /etc/indy/indy_config.py`
	* Make sure the network name is `bbutestnet`.
4. Make sure /var/lib/indy/bbutestnet exists.
4. Check permissions for /var/lib/indy/bbutestnet and below
	* Everything should be `indy:indy`
	* Verify `keys` directory is in /var/lib/indy/bbutestnet to make sure init indy node ran correctly
5. Check contents of pool genesis file
	* Make sure that it is the pool genesis file for bbutestnet by at least making sure that aliases are correct.
6. Check contents of domain genesis file
	* Make sure that it is the domain genesis file for bbutestnet by at least making sure that the aliases are correct


#### Check reachable, consensus

Make sure all nodes on the ledger are reachable and that the nodes are in consensus.  From Trustee node:

```
sudo validator-info
sudo validator-info -v | grep consensus
```

#### Verify indy-cli environment for new Steward

1. Check that the new steward is connected to the correct pool
2. Check that the new steward is using steward did
	* `did list` will show current DID
3. Walk new steward through building the ledger node command on their indy-cli.
	* The command is: `ledger node target=<node_identifier> node_ip=<validator_node_ip_address> node_port=<node_port> client_ip=<validator_client_ip_address> client_port=<client_port> alias=<validator_alias> services=VALIDATOR blskey=<validator_bls_key> blskey_pop=<validator_bls_key_pop>`
		* from Steward Validator Preparation Guide v3: ****Many providers, such as AWS, use local, non-routable IP addresses on their nodes and then use NAT to translate these to public, routable IP addresses. If you are on such a system, use the routable public addresses for the ledger node command****
	* Check all values, front and end characters for key values
	* Double check alias value matches the NODE_NAME value from `/etc/indy/indy.env` on their node machine
	* **target** value should be the node Verification key that was returned from the previous `init_indy_node` call

#### New steward starts their node

```
sudo systemctl start indy-node
```

Verify the start:

```
sudo systemctl status indy-node.service
```

Enable the service so that it will auto-restart when your node reboots:

```
sudo systemctl enable indy-node.service
```

Start 15 minute timer.  Periodically throught the next 15 minutes the Trustee and new Steward should check to make sure all nodes are still reachable and that the network still has consensus by running:

```
sudo valdiator-info
sudo validator-info -v | grep consensus
```

After about the first minute or so, `sudo validator-info` run on the new steward's node machine should show matching values to those of the Trustee's node machine.

* same primary node
* same secondary node
* same number of audit transactions
* same number of ledger transactions

**Note:** If the primary and secondary nodes keep changing as `validator-info` is periodically checked, that could be an indication that something troubling is happening.

While waiting for the 15 minutes to pass, the Trustee should discuss with the new Steward the practical expectations that all stewards have of each other:

* firewall should be implemented on new Steward's node
	* node\_ip should only be reachable from other nodes on the network
	* client\_ip should be reachable by everyone on the internet
* response times
	* if a steward's node starts to misbehave the steward will be contacted.  If not fixed without a certain time frame (1 hour on a otherwise health network?) then a Trustee will take their node off the network
* explain primary node and secondary node


## Troubleshooting

### Logs

Logs are kept on each node machine.  They live in `/var/log/indy/bbutestnet/<node_alias>.log`

### Remove misbehaving node

To remove a misbehaving node from ledger, a Trustee running `indy-cli` should execute:

```
ledger node target=MyyAr1A3GvJS8XDvUjbdhdXxf1zR6DQyXLYUhJ2vp1v alias=lynntest services=
```

To take down their node and to make sure it isn't interfering with other nodes, a steward can run from their node machine:

```
sudo systemctl stop indy-node
```