## Integration testing

For those wishing to test integrations and other network activity outside of the live network, we encourage the use of the beta network. Joining the beta network is as simple as setting up a new Nano node targeting that network.

Builds and other details for getting setup can be found at: https://beta.nano.org/

## Node release testing
The beta network is also used to coordinate the testing of Nano node releases. The Nano Foundation maintains a few beta nodes on the network and various community members also setup nodes to help provide an environment more similar to the live network. Ahead of each release builds are published as Release Candidates (RC). Starting with RC1 and incrementing with each published build (RC2, RC3, etc.), these are intended for use on the beta network to help identify issues not discovered earlier in the development process.

Issues found with current RC builds can be discussed on [Discord](https://chat.nano.org) and/or [submitted here in GitHub](https://github.com/nanocurrency/nano-node/issues/new).

We invite anyone interested in contributing to Nano to consider participating on the beta network. Not only is it beneficial to the ecosystem, it is also a great way to learn more about setting up and managing a node.

**BUILD NOTES**:

* Only official release builds are recommended and supported for use on the live network
* Builds created from git should be done using the available tags - building from branches is not recommended, including building off the `master` branch as that is used during development of features
* Release candidate builds are only recommended for use on the beta network
* Docker installations are recommended through existing images - beta: `docker pull nanocurrency/nano-beta` and live: `docker pull nanocurrency/nano` with `:latest`, `:latest-including-rc` or release-specific tags
* Directory names for extracting builds will be updated with RC versions for V19 and later

Builds and other details for getting setup can be found at: https://beta.nano.org/

## Current Release Candidate Testing

### Release Candidate 1 for V19 (V19 RC1)
We are currently working towards release of V19 RC1 on the beta network. Once available the builds and details will be announced through our media channels. In addition to any general or integration specific testing, some of the helpful testing activities during the release candidate period have been included below for early reference:

**Upgrade from pre-V18**

Anyone attempting to upgrade to V19 from versions earlier than V18 will see a long period where the node will not participate on the network and RPC will not be responsive. This is because the sideband upgrade has been changed from a background process to being on the main thread this version.  It is recommended that older nodes are upgraded to V18 before attempting the upgrade to V19 to avoid the service interruption.

**Confirmation Height**

Items to test:
- [X] CHT1: Verifying RPC commands responsive during upgrade period (confirmation height setting of initial long chains occurs in background so shouldn't interrupt RPC, will take a while so confirmation height values may not show up for a while)
  - **Status 5/12: Confirmation height updates ongoing and completed for various nodes with no reported cases of impacts to RPC responsiveness**
- [ ] CHT2: Requests to RPC block_confirm with already confirmed blocks will still include that block in confirmation_history and through the callback
  - **Status 5/12: At least one successful validation of this case has been done, additional tests are welcome**
- [ ] CHT3: Requests to block_info and blocks_info should return confirmed true for recently confirmed blocks even during confirmation height upgrade process. Blocks underneath these recent ones may show unconfirmed status during upgrade.
  - **Status 5/12: Still pending testing on beta network**
- [ ] CHT4: Attempt triggering fork resolution on an already confirmed block and monitor elections to ensure they aren't started for that block (ideally an older one that someone without confirmation height enabled wouldn't be trying to trigger an election for)
  - **Status 5/12: At least one successful validation of this case has been done, additional tests are welcome**

Helpful metrics to capture:
- [ ] CHM1: Start upgrade and note start time, immediately publish a new block on a new account and poll account_info for it repeatedly until you see confirmation_height value appear - this is roughly the confirmation height upgrade time. CLI command `nano_node --debug_cemented_block_count` can also be used to see how far along the confirmed block count is vs. total block count
  - **Status 5/12: Various upgrades have been done, waiting on reported times for upgrade completion**

**Dynamic PoW and Prioritization**

Items to test:
- [ ] DPT1: Spam the network and attempt to saturate it
  - **Status 5/12: Saturation has been achieved with ~50+ TPS multi-account spam, additional tests still desired**
- [ ] DPT2: For low-powered nodes, try publishing some blocks and watch for work values increasing during saturation
  - **Status 5/12: Tests have indicated active difficulty does increase, potential changes to the algorithm controlling this are being reviewed, may be included in RC 3 if approved**
- [ ] DPT3: Create conditions that would cause blocks to fail confirmation in less than 5 seconds, trigger some sends (noting work values) and then watch for node to do rework and republish the block with new work value after ~ 5s
  - Conditions to slow confirmations could be created with saturating the network with spam or possibly setting a high online_weight_quorum value in config.json
  - **Status 5/12: Rework has been inconsistently seen and needs additional validation. Changes to the handling of rework may also be included in RC 3, TBD**

Helpful metrics to capture:
- [ ] DPM1: Capture average work values using the active_difficulty RPC
  - **Status 5/12: Average work values have been captured and monitored, but behavior may be changed with RC 3 and if so, would make more tests desirable**

**Websocket support**

Items to test:
- [X] WST1: Configure node to use the websocket callbacks and spam network with a known set of pre-calculated blocks
  - **Status 5/12: Multiple cases of websocket setups completed and functioning**

Helpful metrics to capture:
- [ ] WSM1: Collect all callbacks from websocket to compare against known spam blocks sent out for any potential gaps
  - **Status 5/12: Comparison of websocket to callback for validating full block capture has been attempted but so far is inconclusive, additional testing desired**


**Nano_ prefix**

Items to test:
- [ ] NPT1: Any services integrating should verify they can properly handle nano_ prefix addresses
  - **Status 5/12: All services continue to be encouraged to setup a beta node and test with their systems**

**New RPC process**

Items to test:
- [X] RPT1: Verify RPC is responsive and doesn't spawn new process with default configuration  - verify RPC is responsive to calls, including heavy usage
  - **Status 5/12: In process RPC observed behaving as expected with RC 2 build**
- [ ] RPT2: Update RPC configuration for child process setups per https://github.com/nanocurrency/nano-node/pull/1874 - verify RPC is responsive to calls, including heavy usage
  - **Status 5/12: Child process RPC being used in some testing, still collecting validation of expected behavior**
- [ ] RPT3: Update RPC configuration for out of node process setups per https://github.com/nanocurrency/nano-node/pull/1874 - verify RPC is responsive to calls, including heavy usage
  - **Status 5/12: Out of node process RPC being used in some testing, still collecting validation of expected behavior**

**Confirmation times**
- [ ] RPM1: Keep tracking confirmation times as the vote_generator delay was removed, likely helping reduce confirmation times during lower TPS situations
  - **Status 5/12: Confirmation times continually tracked on beta network. Under low network volume confirmation times under 0.2s, rising higher under saturation. Continued monitoring is desirable.**

**Fast bootstrap**
- [ ] FBT1: Attempt bootstrapping from scratch using `--fast_bootstrap` option and report times and final ledger file size (NOTE: using this option doesn't clear unchecked)
  - **Status 5/12: Additional data for fast bootstrap times and resulting ledger file sizes is desired**

**Other notes**
* TCP is not currently enabled with V19 RC1 as the channels for certain message types are still be established - testing for TCP will be a focus for V19 RC2+
* RC2 testing items:
  - With UDP and TCP being supported, testing for configurations that have port forwarding and NATs without upnp enabled are desirable for both these protocols
  - New RPC: Test that `--network` and `data_path` command line arguments are transferred correctly to `nano_rpc` when used as child/out of process RPC. Use an incorrect `rpc_path` in `config.json` and confirm that an appropriate error message is displayed. Spam many RPC requests (don't wait to response) with low numbers of `io_threads`, confirm node is still responsive after.