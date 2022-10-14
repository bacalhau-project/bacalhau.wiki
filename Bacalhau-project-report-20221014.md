Amazing progress by the team this week, feels like we are really rolling!

# FIL+ ⚙️

Kai has made significant progess discussing FIL+ integration with the community and now has a concrete design in his head, which will soon be written up! This has been a non-trivial undertaking to figure out a path forwards, so great work on that Kai!

Here's a sneak peak (clearer diagram coming soon 😂)!

![image](https://user-images.githubusercontent.com/264658/195889894-cb2ab0e1-76fa-4e74-912c-3464883f6b2c.png)

Kai has also been a prolific bug-fixer this week, nailing:
* fixed [wait flags bug](https://github.com/filecoin-project/bacalhau/pull/869)
* fixed [publish on error bug](https://github.com/filecoin-project/bacalhau/pull/864)
* fixing [downloading urls in parallel with backoff/retry](https://github.com/filecoin-project/bacalhau/tree/411-parallel-flaky-url-downloads)

We also have a bit of a mad idea: if the SPs are gonna get paid extra to run Bacalhau jobs via FIL+, what if we set up profit sharing between them and the users? Imagine if we were the cloud that paid _you_ to run jobs that are good for humanity.

It would incentivise users to come up with jobs that get blessed. Which the SPs would like because it would generate more data. Users show up and do useful work on public data and get FIL magically deposited in their wallet. Let us know what you think!

# Lotus now running with Devstack 🪷

Will has landed his first major contribution to the core codebase with a change that includes Lotus in the Bacalhau devstack. This will be extremely valuable as we deepen our Filecoin integration going forwards.

# Inputs and outputs with WASM & WASI 🌅

WebAssembly System Interface (WASI) specifies a standard set of syscalls that act as a target for other programs. It is only in preview (and in fact is being rewritten) but is currently the state of the art in terms of running arbitrary code as WASM.

We now whole-heartedly support accepting WASI workloads. We now also support specifying arbitrary input and output volumes for WASM jobs as well. Files can be opened from the WASI interface and read or written as expected.

WASM jobs are therefore now capable of reading data from input volumes, writing logs via STDOUT and STDERR, returning an exit code, and writing arbitrary files to output volumes.

There is no support for listing directory contents yet - jobs have to know what files they are expecting. In a future commit, we could add support for specifying input arguments to the program to work around this. Full directory listing support will require upgrades to the wazero runtime.

With latest Bacalhau main checked out, you can now:

1. Add inputs to IPFS:
```
ipfs add -r ~/bacalhau/testdata/wasm/csv/inputs
```

2. Run WASM:
```
bacalhau wasm run ~/bacalhau/testdata/wasm/csv/main.wasm _start -v QmeVbdq3vx4P8LJMWmjPaYAzxjMg6nNNJdw9rYFrMvqqy1:inputs
```
where `QmeVbdq3vx4P8LJMWmjPaYAzxjMg6nNNJdw9rYFrMvqqy1` is the CID from step 1.

# Examples pipeline green again ✅

We had a lot of regressions on the Examples pipeline as a result of some (great!) UX changes. These are now green again thanks to a heroic effort from Phil!

He also fixed a URL downloading bug, sped up the tests, and landed [docs for Stable Diffusion](https://docs.bacalhau.org/examples/model-inference/stable-diffusion-cpu/)!

![image](https://user-images.githubusercontent.com/264658/195887425-31b683fa-423c-4cff-98a1-c2659014a28c.png)

CoD in space!! 🚀 😁 

There are also several new examples in the docs site, nice work Vedant and Phil!

# Job Pipelining 👷

We're now referring to the DAG work as job pipelining. And Enrico has made excellent progress on the [design doc](https://hackmd.io/@usN-geg4Q_iFcXZ-UCZpoQ/rkW5FE3Mj)!

What's more, we've settled on starting work to prototype Bacalhau-Airflow integration! I'm really excited about this as it will open Bacalhau up to a community of Airflow pipeline authors who -- with minimal effort -- will be able to port their existing pipelines to run on our open, distributed network!

Enrico is also hacking away at getting our OVH machines online, and has updated our [Service Provider docs](https://docs.bacalhau.org/running-node/). If you're a Service Provider, interested in becoming a Compute Provider, please give them a try and give us feedback on #bacalhau on the Filecoin Slack!!

# Reliability and scalability design docs 📖

Walid shipped these design docs:

* A design proposal to improve the network's reliability and scalability by moving most of the communication, and specially deal negotiation, from GossipSub to direct calls. I've also documented how will that look like after smart contract integration: https://www.notion.so/pl-strflt/Bacalhau-Orchestration-8cf6f483414c4457954b5abfcc4bf509
* How different service providers can structure their compute network based on the proposed changes: https://www.notion.so/pl-strflt/Bacalhau-Service-Provider-Architecture-5796060c8ac94576ba2c83e153793528

# What's next? ⏭️

Next week is our final push on UX polish and examples before the [Lisbon CoD summit](https://www.codsummit.io/) -- so it will be all hands on deck for that.

There might also be some cool new demos ready in time for that 😉 