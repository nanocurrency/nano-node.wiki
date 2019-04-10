## Integration testing

For those wishing to test integrations and other network activity outside of the live network, we encourage the use of the beta network. Joining the beta network is as simple as setting up a new Nano node targeting that network.

Builds and other details for getting setup can be found at: https://beta.nano.org/

## Node release testing
The beta network is also used to coordinate the testing of Nano node releases. The Nano Foundation maintains a few beta nodes on the network and various community members also setup nodes to help provide an environment more similar to the live network. Ahead of each release builds are published as Release Candidates (RC). Starting with RC1 and incrementing with each published build (RC2, RC3, etc.), these are intended for use on the beta network to help identify issues not discovered earlier in the development process.

We invite anyone interested in contributing to Nano to consider participating on the beta network. Not only is it beneficial to the ecosystem, it is also a great way to learn more about setting up and managing a node.

**BUILD NOTES**:

* Only official release builds are recommended and supported for use on the live network
* Builds created from git should be done using the available tags - building from branches is not recommended, including building off the `master` branch as that is used during development of features
* Release candidate builds are only recommended for use on the beta network
* Docker installations are recommended through existing images - beta: `docker pull nanocurrency/nano-beta` and live: `docker pull nanocurrency/nano` with `:latest`, `:latest-including-rc` or release-specific tags
* Directory names for extracting builds will be updated with RC versions for V19 and later

Builds and other details for getting setup can be found at: https://beta.nano.org/

## Current Release Candidate Testing

### Release Candidate 1 for V19 (V19RC1)
We are currently working towards release of V19RC1 on the beta network. Once available the builds will be announced through our media channels and details for recommended testing activities will be included here.