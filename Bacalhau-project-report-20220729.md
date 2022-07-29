# 750 nodes 🚀🚀🚀 

OK so the scaling goal for this month was 1000 nodes, we made it to 750 - which I'm pretty pleased with since this was a pretty aggressive target.

We discovered and fixed tons of bugs to get to this target:
* fixed race conditions due to not having consistent local state about our previous local actions
* loads lots and lots of panics & deadlocks under load
* we were misusing a libp2p field about the identity of the sending node (which wasn't always the original node which sent the message - especially in non-trivial topologies) was causing very hard to diagnose issues
* fixed a bug that was causing a node to bid on jobs multiple times under load
* the configuration of libp2p with gossipsub that we were using didn't have peer exchange enabled, so the nodes were forming a star network (everyone connected through the center) - this was causing gossipsub to not work reliably, and drop messages randomly - see "visualization tool" below for how we confirmed the fix for this
* missing mutexes and other bugs
* updated devstack so you can peer one devstack with another - this way you can construct huge Bacalhau networks by running large devstack deployments on multiple powerful servers and then peering them with eachother

Here's a full video report on the scaling work: https://drive.google.com/file/d/1hSD-PKqjy7zBSabkY4h_HZpsSQieaD3K/view?usp=sharing


# Visualization tool

Understanding the shape and behavior of the network is essential as we scale it and get more interesting topologies. To that end, I wrote a [simple visualization tool](https://github.com/filecoin-project/bacalhau/tree/2f99a2cb90ca7e55df86f23aae5df7ad9360a89e/viz). For example, you can understand the behavior of the `WithPeerExchange` pubsub option in libp2p clearly by looking at the output:

```
ps, err := pubsub.NewGossipSub(ctx, h)
```
<img width="429" alt="Screenshot 2022-07-28 at 17 48 11" src="https://user-images.githubusercontent.com/264658/181805780-5d259c56-ef7e-4584-95b9-89b5f8510606.png">

```
ps, err := pubsub.NewGossipSub(ctx, h, pubsub.WithPeerExchange(true))
```
<img width="459" alt="Screenshot 2022-07-28 at 17 48 39" src="https://user-images.githubusercontent.com/264658/181805832-8d0a5df1-3a12-42a7-bf2c-fb2fb482e942.png">

Another example, here is a 2nd devstack peering with one that's already running:
<img width="534" alt="Screenshot 2022-07-28 at 20 26 41 (1)" src="https://user-images.githubusercontent.com/264658/181806121-a393c64f-d0fb-4910-b6cd-f5147f103a37.png">

And a few seconds later:

<img width="574" alt="Screenshot 2022-07-28 at 20 26 44" src="https://user-images.githubusercontent.com/264658/181806144-c73b88fe-8941-48b8-b6ec-0c7a6886d7e6.png">

It's really nice to watch these systems evolve in front of your eyes.


# GPU support

Phil finished up GPU support and nearly has it deployed in production now.

Demo in the first few minutes of this standup: https://drive.google.com/file/d/1wFIL3HKUwQQPqImzM8Xwr-1djSOB_OHS/view


# HTTP(S) URL support

Enrico finished support for providing external URLs as input data for Bacalhau jobs: https://drive.google.com/file/d/1dXx7mW2lr3dbNLVCYA2-Sk08mbINjL8g/view?usp=sharing

This really helps mitigate the limitation that you can't use the network inside Bacalhau jobs. Now you no longer need to have data accessible on IPFS to get started!


# Sharding nearly finished

Kai is hard at work on a branch which knocks down globbing, sharding and data parallelism in one fell swoop. This will be ready early next week. The demo of this will be to submit one CID with lots of files in it and automatically split the work across 10 nodes :-)

# `bacalhau run --wait`

Vedant landed a great UX improvement, you can now run `bacalhau run --wait` to wait for the job to finish and then automatically print the output of the job. No more copy pasting the job id into `bacalhau get` 🔥❤️

# What's next

* Finish globing/sharding/parallelism
* Performance of large networks!
* Filecoin integration!
