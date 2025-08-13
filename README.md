# system_design

## serverless vs serverful

### Serverless
Serverless means you don’t manage the underlying servers yourself — the cloud provider handles provisioning, scaling, and maintenance. You focus only on the application logic.

> ⚠️ **Misleading name:** There are still servers — you just don’t see or manage them.

Examples:
- AWS Lambda
- Google Cloud Functions
- Azure Functions
- AWS API Gateway + DynamoDB combo

**Characteristics**: 
- **On-demand execution** — code runs only when triggered by an event (HTTP request, message in a queue, DB update, etc.).
- **Auto-scaling** — scales up/down automatically based on load.
- **Pay-per-use** — billed per request and execution time, not for idle time.
- **Stateless by default** — each execution is independent; state must be stored in external services (DB, cache, etc.).
- **Short-lived** — functions have time limits (e.g., AWS Lambda max 15 minutes).

**When to use:**
- Event-driven applications (APIs, file processing, background jobs).
- Unpredictable workloads.
- Prototyping or small-to-medium apps without heavy, persistent compute needs.

**Pros:**
- ✅ No server management
- ✅ Auto-scaling built-in
- ✅ Pay only when code runs
- ✅ Faster time-to-market

**Cons:**
- ❌ Cold start latency for rarely used functions
- ❌ Limited execution time & resources
- ❌ Stateless — extra work for persistent state
- ❌ Vendor lock-in risk

### Serverful

Serverful means you manage persistent servers (physical, virtual, or containerized) that run 24/7, even if idle.

**Examples:**
- AWS EC2 instances
- Kubernetes clusters
- On-premise physical servers
- AWS ECS Fargate (sort of middle ground if persistent tasks run)


**Characteristics:**
- **Always-on** — you provision and pay for capacity regardless of usage.
- **Manual or semi-automatic scaling** — you decide scaling rules.
- **Full control** — OS, networking, runtime, libraries, and hardware can be configured.
- **Can be stateful** — since servers run persistently, you can store session/state in memory.
- **Long-running processes allowed** — no time limits.

**When to use:**
- Applications with constant traffic.
- Workloads needing long-running background processes.
- Systems requiring custom OS-level configurations.
- Legacy applications that can’t be easily refactored for serverless.


**Pros:**
- ✅ Full control over infrastructure
- ✅ Can keep state in memory
- ✅ No cold start problem
- ✅ Suitable for long-running or resource-heavy workloads
**Cons:**
- ❌ You manage scaling, patching, monitoring
- ❌ Pay even when idle

### horizontal scaling vs vertical scaling

