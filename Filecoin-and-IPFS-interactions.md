The following things are separate but related in the following way:

* The [IPFS codebase](https://github.com/ipfs/go-ipfs)
* The Filecoin codebase <- assumes a Filecoin-configured IPFS node is running locally ([code](https://github.com/filecoin-project/lotus/blob/d7076778e2666e88f2855bd83569142768120185/node/modules/ipfs.go) / [“all Filecoin nodes are IPFS nodes under the hood”](https://docs.filecoin.io/about-filecoin/ipfs-and-filecoin/))
  * That code seems to be where lotus interacts with ipfs, which it does. It adapts between its blockstore accessor and ipfs assuming there’s a local ipfs node running. I guess that local ipfs node will be configured to connect to the Filecoin-IPFS DHT and not the public IPFS DHT
* The IPFS network <- a standalone network for storage but with no incentive structure for persistence (you just make data you’ve got locally available on IPFS by publishing it, others can download it, but if you go offline, that data isn’t accessible any more)
* The Filecoin network <- separate networks ([“Filecoin nodes don’t join or participate in the public IPFS DHT”](https://docs.filecoin.io/about-filecoin/ipfs-and-filecoin/), [“Filecoin is the missing incentive layer for IPFS and verifies that your data is being stored, while maintaining the efficiency, authenticity and resiliency provided by IPFS”](https://filecoin.io/build/#tools-and-more))
  * In fact it looks like the filecoin network is an IPFS network (separate to the public IPFS DHT) _and_ separately a blockchain network


