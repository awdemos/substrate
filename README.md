# Agent Substrate

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Agent Substrate runs a large set of mostly idle agent workloads on a smaller pool of Kubernetes-backed workers. It suspends and resumes workloads, assigns them to workers on demand, and routes incoming traffic to whichever worker is running them.

NOTE: This is not an officially supported Google product. This project is not
eligible for the [Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security).

## What it does

The control plane manages the lifecycle of agent sandboxes: create and destroy, suspend and resume, assign an actor to a worker, and route traffic to it. The point of the design is that agent-like applications spend most of their time idle, so many actors can share a small pool of workers.

Sandbox technologies include gVisor (a userspace kernel that isolates containers) and microVMs (virtual machines started with a minimal hypervisor). Lifecycle operations are the same across both.

Agent Substrate uses Kubernetes for infrastructure provisioning and worker lifecycle. Workers are Kubernetes Pods, and the system builds on Pods and Pod autoscaling while adding its own scheduling and routing to reduce activation latency.

It is not an SDK for writing agents. It is a system for running containerized workloads, and it does not care what is inside the container.

### Core nouns

* **Actor**: a running instance of an application, such as an agent.
* **Atespace**: a namespace for actors, created before you can create actors in it.
* **ActorTemplate**: the container image and configuration used to start actors.
* **WorkerPool**: a pool of workers that actors are assigned to.
* **Worker**: a Kubernetes Pod that runs actors.

`docs/glossary.md` covers these terms and the component names in more detail. Many command names and resources use an `ate` prefix.

## Status and compatibility

Agent Substrate is in early development. It is not ready for production use, the APIs are expected to change, and there are no backward compatibility guarantees at this stage.

### Supported Kubernetes releases

We aim to support the [latest stable release](https://kubernetes.io/releases/) of Kubernetes and the previous minor release.

## Prerequisites

* Go 1.26.3 or later (the version declared in `go.mod`).
* `kubectl` and `docker` on your machine.
* For the GKE path: the `gcloud` CLI, a GCP project, and credentials for it.

Image builds go through [ko](https://github.com/ko-build/ko), invoked via `hack/run-tool.sh`, so the `make` targets that build images need a working container setup.

## Quickstart (local kind cluster)

`kind` (Kubernetes IN Docker) and the other dependencies are managed for you.

```shell
# create cluster and local registry
hack/create-kind-cluster.sh

# install the Agent Substrate system
hack/install-ate-kind.sh --deploy-ate-system

# install the counter demo
hack/install-ate-kind.sh --deploy-demo-counter

# install kubectl-ate
go install ./cmd/kubectl-ate

# create an atespace (required before creating actors), then a counter actor in it
kubectl ate create atespace demo
kubectl ate create actor my-counter-1 -a demo --template=ate-demo-counter/counter

# port-forward the network router to local port 8000
kubectl port-forward -n ate-system svc/atenet-router 8000:80
```

In a separate terminal, send an HTTP request to increment the counter:

```shell
curl -X POST -H "Host: my-counter-1.demo.actors.resources.substrate.ate.dev" -i http://localhost:8000/
```

To remove the local cluster and its registry:

```shell
hack/delete-kind-cluster.sh
```

## Quickstart (GKE)

1. Create and fill in an environment file, then source it:

   ```bash
   cp hack/ate-dev-env.sh.example .ate-dev-env.sh
   # edit .ate-dev-env.sh for your project, then:
   source .ate-dev-env.sh
   ```

2. Set up application-default credentials:

   ```bash
   gcloud auth application-default login --project=${PROJECT_ID}
   ```

3. Provision the GCP resources the system needs (GKE cluster, Redis, Cloud Storage bucket, and IAM bindings):

   ```bash
   go run ./tools/setup-gcp bootstrap
   ```

4. Deploy the system:

   ```bash
   ./hack/install-ate.sh --deploy-ate-system
   ```

5. Deploy a sample application:

   ```bash
   ./hack/install-ate.sh --deploy-demo-counter
   ```

### Individual setup and deployment steps

`go run ./tools/setup-gcp --help` lists the provisioning options. For example:

```bash
go run ./tools/setup-gcp create cluster
go run ./tools/setup-gcp create bucket
```

`./hack/install-ate.sh --help` lists the deployment options. For example:

```bash
# re-deploy only the API server component
./hack/install-ate.sh --deploy-ate-apiserver

# delete the core system and all demos
./hack/install-ate.sh --delete-all
```

To delete the GCP resources created above, in reverse order of creation:

```bash
./hack/teardown.sh --all
```

## Demos

Sample applications under `demos/`:

1. **[Counter Demo](demos/counter/README.md)**: a stateful Go HTTP server showing state preserved across suspend and resume, and routing based on custom resource definitions.
2. **Egress demo** (`demos/egress`): built by `make build-demos`.
3. **[Sandbox Demo](demos/sandbox/README.md)**: a sandboxed Alpine Linux environment for arbitrary shell commands, with filesystem state kept across sessions.
4. **[Claude Code Multiplex](demos/claude-code-multiplex/README.md)**: several Claude Code agents sharing a limited pool of workers.
5. **[Multi-Template](demos/multi-template/README.md)**: two `ActorTemplate`s running different binaries on one `WorkerPool` across three namespaces.
6. **[Request Parking](demos/parking/README.md)**: the router holds inbound requests until a worker is free instead of returning `503`.
7. **[Autoscaled WorkerPool](demos/autoscaled-workerpool/README.md)**: scales a `WorkerPool` on assigned-worker count using a Horizontal Pod Autoscaler fed by prometheus-adapter.

## Documentation

* [Architecture](docs/architecture.md): how the control plane, node supervisor, and networking stack fit together.
* [API Configuration Guide](docs/api-guide.md): configuring WorkerPools, ActorTemplates, Secrets, and Volumes.
* [kubectl-ate CLI](cmd/kubectl-ate/README.md): installation and usage.
* [Glossary](docs/glossary.md): core terms and how they relate.
* [Observability Guide](docs/observability.md): actor logging, metrics, and distributed tracing.
* [Request Parking](docs/request-parking.md): how the router handles temporary worker-pool saturation.
* [Threat Model](docs/threat-model.md): trust boundaries, assumptions, and known risks.
* [Roadmap](docs/roadmap.md): current limitations and planned work.
* [Benchmarking Guide](benchmarking/README.md): load tests, monitoring stack, and the benchmark harness.

## Code layout

* `cmd/ateapi`: control plane API server that manages actor and worker lifecycles.
* `cmd/atelet`: node-level DaemonSet that supervises worker Pods, coordinates snapshotting, and moves state.
* `cmd/atecontroller`: Kubernetes controller that reconciles WorkerPool and ActorTemplate custom resources.
* `cmd/atenet`: networking controller providing DNS, Envoy routing, and proxy sidecars.
* `cmd/ateom-gvisor`: helper running inside sandboxed worker pods that executes `runsc` checkpoint and restore commands.
* `cmd/ateom-microvm`: the microVM peer of `ateom-gvisor`, running actors as cloud-hypervisor VMs.
* `cmd/podcertcontroller`: provides Pod certificate signers that are expected to ship in upstream Kubernetes under different names.
* `cmd/kubectl-ate`: `kubectl` plugin for managing Agent Substrate resources. See its [README](cmd/kubectl-ate/README.md).
* `cmd/benchmarking`: synthetic workloads used by the load tests, including `glutton`, which consumes RAM, disk, and file descriptors on demand.
* `tools/setup-gcp`: provisions the GCP resources used by the GKE path.
* `manifests/`: Kubernetes manifests.
* `demos/`: the sample applications listed above.
* `benchmarking/`: load tests and the benchmark harness.
* `internal/`, `pkg/`: library code.

The `Makefile` provides these targets: `make build` (images plus `kubectl-ate`), `make build-demos`, `make test` (tests with the race detector), `make e2e`, `make fmt`, `make lint`, `make verify`, and `make clean`.

## What you can run on it

Because it manages standard OCI (Open Container Initiative) images, Agent Substrate can host agents built on any stack. Examples of the kind of workload it targets:

* Agents built with the Agent Development Kit (ADK) or LangChain.
* Coding agents such as Claude Code or CodeX, where terminal and filesystem state is kept between sessions.
* Model Context Protocol (MCP) servers, exposed as actors so tools can be reached from any LLM client.

This describes the shape of the workloads, not a compatibility guarantee. See the Status section above.

## Ecosystem

* **[Agent Executor](https://github.com/google/ax)**: a distributed agent runtime built on Agent Substrate. See the [announcement blog](https://cloud.google.com/blog/products/ai-machine-learning/agent-executor-googles-distributed-agent-runtime) and its [integration guide](https://github.com/google/ax/blob/main/manifests/README.md).

## Demo video

[![Agent Substrate Demo](https://img.youtube.com/vi/ZEzkCFJkzjY/hq1.jpg)](https://www.youtube.com/watch?v=ZEzkCFJkzjY)

*Watch the Agent Substrate cluster multiplex ~250 stateful actors across just 8 physical pods.*

The demo highlights three things:

1. **Instant actor teleport**: suspend and resume actors onto any available worker in the pool, with sub-second activation.
2. **State persistence**: working memory (volatile RAM) and filesystem state are preserved across hibernation cycles via full-state snapshots.
3. **Agent swarm multiplexing**: 30x+ oversubscription, juggling a large registry of stateful actors onto a small pool of shared Pods.

To reproduce it in your own cluster, follow the [Counter Demo](demos/counter/README.md). More videos are on the [agent-substrate channel](https://www.youtube.com/channel/UCN9PPqlTtVxlcpbQ-NWpfZQ).

## Community

* **[ate-dev](https://groups.google.com/g/ate-dev)** Google Group for announcements and technical discussion.
* CNCF Slack: [request an invite](https://slack.cncf.io/) if you do not have one.
  * [#substrate-users](https://cloud-native.slack.com/archives/C0B6RCAJULW) for using Agent Substrate.
  * [#substrate-dev](https://cloud-native.slack.com/archives/C0B6M3E2J3D) for developing it.

We host a weekly community meeting every Thursday from 10:00am - 11:00am PST.

* Video call link: https://meet.google.com/uhq-cxvn-dhy
* Or dial: (US) +1 253-289-6971 PIN: 787 664 574 59#
* More phone numbers: https://tel.meet/uhq-cxvn-dhy?pin=9044088223662

## Developing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines, [GOVERNANCE.md](GOVERNANCE.md) for how decisions are made, and [code-of-conduct.md](code-of-conduct.md). The project is young and our immediate focus is the core system and the demos, so contributions outside those areas may not get reviewed in the near term.
