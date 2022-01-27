The following things are separate but related in the following way:

* **The [IPFS _codebase_](https://github.com/ipfs/go-ipfs)**
* **The Filecoin _codebase_** e.g. [Lotus](https://lotus.filecoin.io/docs/set-up/install/) <- assumes a Filecoin-configured IPFS node is running locally ([code](https://github.com/filecoin-project/lotus/blob/d7076778e2666e88f2855bd83569142768120185/node/modules/ipfs.go) / [“all Filecoin nodes are IPFS nodes under the hood”](https://docs.filecoin.io/about-filecoin/ipfs-and-filecoin/))
  * That code seems to be where lotus interacts with ipfs, which it does. It adapts between its blockstore accessor and ipfs assuming there’s a local ipfs node running. I guess that local ipfs node will be configured to connect to the Filecoin-IPFS DHT and not the public IPFS DHT
* **The IPFS _network_** <- a standalone network for storage but with no incentive structure for persistence (you just make data you’ve got locally available on IPFS by publishing it, others can download it, but if you go offline, that data isn’t accessible any more)
  * This network is specified/seeded by a [bootstrap list](https://docs.ipfs.io/how-to/modify-bootstrap-list/)
* **The Filecoin _network_** <- separate networks ([“Filecoin nodes don’t join or participate in the public IPFS DHT”](https://docs.filecoin.io/about-filecoin/ipfs-and-filecoin/), [“Filecoin is the missing incentive layer for IPFS and verifies that your data is being stored, while maintaining the efficiency, authenticity and resiliency provided by IPFS”](https://filecoin.io/build/#tools-and-more))
  * In fact it looks like the filecoin network is an IPFS network (separate to the public IPFS DHT, let's call this the Filecoin-IPFS network) _and_ separately a Filecoin blockchain network?

**OPEN QUESTION** - does Lotus run IPFS in-process? [The Lotus install docs](https://lotus.filecoin.io/docs/set-up/install/) don't specify needing to separately install an IPFS node, but the code looks like it's assuming an IPFS server is (can be) running locally.

**OPEN QUESTION** - is the filecoin network two layered networks (IPFS + blockchain on top) or is it all one libp2p mesh?

**OPEN QUESTION** - when specifying, say, a list of CIDs for a Bacalhau job to run on, would we expect to be able to specify CIDs in the IPFS network, or the Filecoin network? In the latter case, they would be sealed, and need to be unsealed. Assuming we specify the CIDs as IPLD addresses, can IPLD reference files in the Filecoin network?

**OPEN QUESTION** - out of curiosity, how do the Filecoin and IPFS networks avoid interfering with eachother, by, say, a node that connects to both at the same time by accident?

--

* [How to set up a dev filecoin network](https://lotus.filecoin.io/docs/developers/developer-network/)
