# Synkti Fleet

A distributed systems prototype exploring spot instance orchestration for GPU inference workloads.

Built to answer a specific question: can a Rust control plane make preemptible EC2 capacity usable for inference by handling discovery, routing, draining, and replacement automatically?

Technical answer: yes. Economic answer at small scale: no.
The prototype is shared as a systems artifact including the orchestration patterns (tag-based discovery, stateless failover, interruption-aware 
draining) are independent of the original use case. Detailed writing on the findings at bobby-math.dev/blog/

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
- vLLM worker lifecycle management across dynamic spot capacity

## Code Glimpses

### Routing requests to live workers
This is the core shape of the request path: discover healthy workers, select one, and forward an OpenAI-compatible completion request to the current worker address.

```rust
pub async fn forward_completion(
    &self,
    request: CompletionRequest,
) -> Result<CompletionResponse, RouterError> {
    let workers = self.discover_healthy_workers().await?;

    if workers.is_empty() {
        return Err(RouterError::NoWorkersAvailable);
    }

    let worker = self.selector.select_worker(&workers)?;

    let worker_url = format!(
        "http://{}:{}/v1/chat/completions",
        worker.private_ip, self.vllm_port
    );

    let response = self
        .http_client
        .post(&worker_url)
        .json(&request)
        .send()
        .await
        .map_err(|e| RouterError::WorkerUnreachable {
            worker: worker.instance_id.clone(),
            reason: e.to_string(),
        })?;

    if response.status().is_success() {
        response
            .json::<CompletionResponse>()
            .await
            .map_err(|e| RouterError::InvalidResponse {
                worker: worker.instance_id,
                reason: e.to_string(),
            })
    } else {
        Err(RouterError::WorkerError {
            worker: worker.instance_id,
            status: response.status().as_u16(),
            message: response.text().await.unwrap_or_default(),
        })
    }
}
```

Source inspiration: `crates/synkti/src/router.rs`

### Detecting spot interruption notices
Workers watched the EC2 metadata service for termination notices so the system could start draining and replacement before AWS reclaimed the node.

```rust
pub async fn check_notice(&self) -> Result<Option<SpotInterruptionNotice>> {
    let response = match self.client.get(SPOT_ACTION_ENDPOINT).await {
        Ok(data) => data,
        Err(e) => {
            let err_str = e.to_string();
            if err_str.contains("404") || err_str.contains("BadStatus") {
                return Ok(None);
            }
            return Ok(None);
        }
    };

    let action: SpotInstanceAction = serde_json::from_str(response.as_ref())?;
    let spot_action = SpotAction::from_str(action.action.as_str())
        .ok_or_else(|| OrchestratorError::Config(format!("Unknown spot action: {}", action.action)))?;

    let time = DateTime::parse_from_rfc3339(&action.time)?.with_timezone(&Utc);
    let now = Utc::now();
    let seconds_until = if time > now {
        (time - now).num_seconds().max(0) as u64
    } else {
        0
    };

    Ok(Some(SpotInterruptionNotice {
        action: spot_action,
        time,
        seconds_until_action: seconds_until,
    }))
}
```

Source inspiration: `crates/synkti/src/monitor.rs`

## Screenshots

### Observer startup and reconciliation
The observer log shows the system starting up and beginning reconciliation of the desired worker count.

![Observer startup](assets/observer-startup.png)

### Live API surface over the fleet
The backend exposed a standard OpenAI-compatible chat completions interface while the observer managed the worker fleet underneath.

![API demo](assets/api-demo.png)

## Outcome

The system worked end-to-end on AWS and successfully served inference through dynamically managed spot instances.

The main reason this did not become the long-term product direction was not technical failure. It was economics: spot availability, worker warm-up latency, and small-scale operating characteristics made the approach unattractive for the target use case.

That led to a later pivot away from cloud spot orchestration and toward local/browser-side inference.

## Repo Status

This repository is a cleaned-up public summary of an older Synkti backend direction.

It is being shared as a systems project and architecture artifact rather than as the current product direction.
