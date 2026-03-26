# Synkti Fleet

Rust-based distributed inference backend for AWS spot instances.

This project explored whether GPU inference could be served economically on EC2 spot capacity while keeping a stable control plane and a standard OpenAI-compatible API surface. The system worked end-to-end on AWS with real spot instances; cost conclusions came from simulation and small-scale operational validation rather than production-scale rollout.

## Why This Project Exists

Spot instances are much cheaper than on-demand instances, but they can disappear with little notice. The core question behind this project was:

Can a Rust control plane make preemptible GPU capacity usable for inference by handling discovery, routing, draining, and replacement automatically?

The answer from the prototype was:
- technically: yes
- economically at small scale: no

That made this project a valuable systems prototype even though the later product direction pivoted away from cloud spot serving.

## What It Does

Synkti Fleet combined:
- a stable observer/orchestrator EC2 node
- dynamically managed GPU spot workers running vLLM
- EC2 tag-based worker discovery
- request routing to changing worker IPs
- interruption-aware draining and replacement failover
- AWS-backed configuration and asset distribution through SSM, S3, and ECR

The goal was to make the worker fleet look like a stable inference backend even though the underlying nodes were volatile.

## System Shape

```text
Client → Cloudflare → Observer / Orchestrator (EC2) → GPU Spot Workers (vLLM)
                                           ↓
                                 EC2 tag-based discovery
                                           ↓
                            drain + replace on interruption
```

## Key Technical Ideas

### 1. Stable control plane over volatile workers
The system used an always-on observer/orchestrator node as the stable entry point. GPU workers were free to churn underneath it.

### 2. EC2 tag-based discovery instead of fixed worker addresses
Workers were discovered dynamically through EC2 tags such as cluster membership and role. This allowed the router to adapt to replacement workers with new private IPs.

### 3. Stateless failover for spot interruptions
When AWS issued a spot interruption notice, the system drained in-flight work, stopped routing new requests to the affected node, launched replacement capacity, waited for readiness, and then routed traffic to the replacement.

### 4. Simulation before hardening
A separate simulation layer was used to evaluate orchestration policy and cost/performance tradeoffs before treating any serving strategy as viable.

## What I Built

I built the control-plane and orchestration logic around:
- worker discovery and fleet reconciliation
- request routing to healthy workers
- spot interruption monitoring
- graceful drain and replacement failover
- SSM-backed infrastructure configuration
- simulation tooling for orchestration policy evaluation

## Screenshots

### Observer startup and reconciliation
The observer log shows the system starting up and beginning reconciliation of the desired worker count.

![Observer startup](assets/observer-startup.png)

### Live API surface over the fleet
The backend exposed a standard OpenAI-compatible chat completions interface while the observer managed the worker fleet underneath.

![API demo](assets/api-demo.png)

## Technical Highlights

- Rust-based control plane and orchestration logic
- EC2 spot worker lifecycle management
- vLLM-based inference workers
- dynamic discovery through EC2 tags
- interruption handling through AWS metadata service
- graceful drain and replacement failover
- SSM, S3, ECR, IAM, and Terraform integration
- simulation-driven policy and cost analysis

## Outcome

The system worked end-to-end on AWS and successfully served inference through dynamically managed spot instances.

The main reason this did not become the long-term product direction was not technical failure. It was economics: spot availability, worker warm-up latency, and small-scale operating characteristics made the approach unattractive for the target use case.

That led to a later pivot away from cloud spot orchestration and toward local/browser-side inference.

## Repo Status

This repository is a cleaned-up public summary of an older Synkti backend direction.

It is being shared as a systems project and architecture artifact rather than as the current product direction.
