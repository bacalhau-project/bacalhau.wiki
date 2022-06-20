# Service Provider focus

We have added documentation for ["running a node"](https://docs.bacalhau.org/running-node/overview) which will make it more inviting for service providers to start running Bacalhau jobs where they are hosting their data.

We've also added job selection http & exec hooks, which allow service providers to filter jobs that they accept.

We've started using the job selection for our own production nodes, which now accept jobs from any CID on IPFS, rather than just the ones that are local to the nodes. This makes the production network much more useful! 🎉


# Documentation

A comprehensive [Bacalhau Architecture](https://docs.google.com/document/d/1RFY3WdQPNqzoZF3Co9NN3McRhfOKIUgyn5Qc8GzzlkI/edit) document with diagrams was completed in time for the website refresh.


# CLI improvements

The flags `--id-filter`, `--sort-by` and `--reverse` were added to the `bacalhau` CLI in order to support more sanely running a public network where there are many jobs submitted. There is an improved test suite for these filters


# CLI design to support wasm and templates

A [proposal is up for growing the Bacalhau CLI to support multiple frontends and backends](https://docs.google.com/document/d/1PElwrngdbmlktqFI8Ukl5Qnk4kS2YF5jcy3RkGbZkL4/edit#heading=h.82zb3cssmt1m).

This will unlock the WASM implementation.


# Stress testing

We began work on a stress test cluster, extending the existing production terraform script to deploy a cluster of X nodes.
We are working on a golang script - `bacalhau-bench` which submits N jobs in C concurrent batches.
We will have Prometheus exporters in additional to the OpenTelemetry so we can measure where bottlenecks are.


# OpenTelemetry

OpenTelemetry support is in with the new REST API - and is spanning from CLI to server and back!

Here's a screenshot demonstrating it working for one of our tests:

<img width="928" alt="Screenshot 2022-06-19 at 13 53 00" src="https://user-images.githubusercontent.com/264658/174634288-4e5d031c-dbcc-4aa6-97b5-cea0f81dd0d6.png">

This will be super valuable when (a) turned on in production (soon, as soon as we have a honeycomb key enabled on our production nodes) and (b) in conjunction with the stress test, which will reveal slow areas to focus on optimizing.


# What's next

* Finish the first round of stress testing and (we expect) knock down some low hanging performance/reliability issues
* Continue work on WASM implementation (Python FaaS)
