# NFS GANESHA PROMETHEUS METRICS


> ## Table of Contents
> - [Description](#description)
> - [Enabling Prometheus Exporter](#enabling-prometheus-exporter)
> - [Counter](#counter)
> - [Gauge](#gauge)
> - [Histogram](#histogram)


### Description
===========

NFS-Ganesha provides Prometheus-compatible metrics to allow system administrators and monitoring platforms to observe real-time operational data about NFS server performance, health, and resource usage. Prometheus captures this data as "metrics," which are numerical values collected over time that help measure system behavior. These metrics fall into several core categories, each serving a unique purpose in monitoring:

1. **Counter:** A cumulative metric that only increases. It is typically used to count events like the number of requests or errors.
2. **Gauge:** Represents a value that can go up or down, such as current memory usage or active connections.
3. **Histogram:** Captures the distribution of values, such as request durations or payload sizes, by grouping observations into buckets and providing counts per bucket as well as aggregated statistics like sum and count.

Each metric can have labels attached, which are key-value pairs that provide additional dimensions of context. Labels allow the same metric to be broken down by attributes such as protocol type (NFSv3, NFSv4), operation type (READ, WRITE), or mountpoint, enabling highly granular queries and tailored visualizations. This labeling system makes metrics flexible and powerful by allowing multi-dimensional filtering and aggregation.

---

### Histogram Metric Components

| Component           | Description                                                                                   |
|---------------------|-----------------------------------------------------------------------------------------------|
| `_count`            | Represents the total number of observations recorded. For example, for request sizes, it means how many requests were observed.  |
| `_sum`              | The sum of all observed values. For request sizes, it is the total number of bytes across all observed requests. It allows calculating average values by dividing _sum by _count. |
| `_bucket{le="X"}`   | Buckets segment the whole range of observed values into predefined intervals. `le` stands for "less than or equal to" and defines the upper inclusive bound of that bucket. The value represents how many observations are less than or equal to that bucket boundary. Buckets are cumulative, so counts in higher buckets include all counts of lower buckets. |

How it works:

- Observations like request sizes or durations are recorded and counted in the appropriate buckets based on their value.
- You get a distribution of your metric values across ranges.
- It's possible to compute percentiles (e.g., median, 90th percentile) using functions like `histogram_quantile()` by analyzing the bucket counts.

This setup enables precise monitoring of latency distributions and provides detailed insights into request performance in the NFS-Ganesha environment.

---

This document outlines the available Prometheus metrics exposed by NFS-Ganesha and how they can be used for observability and alerting.

### Enabling Prometheus Exporter

To enable Prometheus metrics in NFS-Ganesha:

### 0. Build-time options (monitoring submodule)

When building NFS-Ganesha from source, two CMake options control monitoring:

| CMake option | Default | Effect |
|--------------|---------|--------|
| `-DUSE_MONITORING=ON/OFF` | ON | **ON**: compile and link the Prometheus monitoring stack. **OFF**: monitoring is not built into the binary. |
| `-DLEGACY_METRICS=ON/OFF` | ON | Controls the **metric names** exposed on the HTTP `/metrics` endpoint (only applies when `USE_MONITORING=ON`). |

**`LEGACY_METRICS` naming behavior:**

- **`ON` (default, legacy/internal names):** metrics use the names registered in code, e.g. `rpcs_received_total`, `mdcache_cache_hits_total`, `clients__confirmed_count`, `nfsv4__op_count`.
- **`OFF` (new/public names):** names are transformed at scrape time:
  - `nfs_` prefix is added
  - double underscores (`__`) become single (`_`)
  - `mdcache_cache` → `mdcache`
  - `nfsv4` → `v4`

  Example: `mdcache_cache_hits_total` → `nfs_mdcache_hits_total`; `rpcs_received_total` → `nfs_rpcs_received_total`.

**Important:** The metric names documented below use the **new nomenclature**. To see those names at `http://<ganesha-host>:9587`, build with:

                                

### 1. Ensure the `NFS_CORE_PARAM` block in the Ganesha config includes the following configurations:

```
NFS_CORE_PARAM {
enable_metrics = true;
enable_dynamic_metrics = true;
monitoring_port = 9587;
enable_FULLV4STATS = true;
}
```


### 2. Check the firewall settings for port 9587 by running the following commands:

```
sudo firewall-cmd --zone=public --add-port=9587/tcp --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 3. Restart Ganesha to expose metrics at:  
`http://<ganesha-host>:9587`

---

Below are the metrics we come across in the HTML page.


# Counters

## 1) nfs_mdcache_hits_total

The metric `nfs_mdcache_hits_total` in NFS-Ganesha Prometheus monitoring typically represents the total number of cache hits in the metadata cache (mdcache).

**Meaning:**  
This metric counts how many times the NFS server was able to serve metadata requests directly from the metadata cache without needing to query the underlying storage system.  
A cache hit means that the required metadata (such as file attributes, directory entries, or inode information) was found in the cache, which avoids more expensive operations like disk or network calls.

**When it is updated:**  
The value of `nfs_mdcache_hits_total` is incremented each time a metadata request (like `getattr`, `lookup`, or `readdir`) successfully finds the required information in the metadata cache.  
It is updated at runtime whenever NFS-Ganesha services a client request and metadata is served from the cache rather than fetching fresh data from the backing filesystem or object store.

This metric is useful for assessing the effectiveness of metadata caching and overall server performance related to metadata operations. A higher count of cache hits generally indicates better cache utilization and faster response times for clients.

**Labels:**  
`operation`

---

## 2) nfs_mdcache_misses_total

The metric `nfs_mdcache_misses_total` represents the total number of metadata cache misses in the NFS-Ganesha metadata cache (mdcache).

**Meaning:**  
A cache miss occurs when a metadata request (such as a `lookup` or `getattr`) cannot be fulfilled from the metadata cache because the required entry is either not present or has expired.  
When a miss happens, NFS-Ganesha must fetch the metadata from the underlying storage backend (such as a Ceph filesystem or other POSIX filesystem) rather than serving it instantly from the cache.  
This metric counts all such cache misses cumulatively over time.

**When it is updated:**  
The value increments each time the NFS server attempts to retrieve metadata for a client request but does not find it in the metadata cache.  
The miss triggers a backend fetch to obtain the freshest data, which is then typically inserted into the cache for future requests.

This metric is important to monitor because a high number of cache misses can indicate suboptimal cache performance, leading to higher latency and increased load on the backend storage. Conversely, a lower miss count combined with a high hit count suggests efficient use of the mdcache, improving responsiveness and reducing backend load.

**Labels:**  
`operation`

---

## 3) nfs_mdcache_hits_by_export_total

This metric shares the same purpose as `nfs_mdcache_hits_total`, but with an extra label of `export_id`, which gives values with per-export hits.

**Labels:**  
`export_id`, `operation`

---

## 4) nfs_mdcache_misses_by_export_total

This metric shares the same purpose as `nfs_mdcache_misses_total`, but with an extra label of `export_id`, which gives values per NFS export misses.

**Labels:**  
`export_id`, `operation`

---

## 5) nfs_rpcs_received_total

The metric `nfs_rpcs_received_total` represents the total number of NFS RPC (Remote Procedure Call) requests received by the NFS-Ganesha server.

**Meaning:**  
It counts every incoming NFS client request that the server has received, regardless of the request type.  
This metric provides a cumulative count of all RPCs processed by the server over time.

**When it is updated:**  
The value increments each time an NFS RPC request arrives at the server for processing.  
It helps monitor the overall request load and throughput handled by NFS-Ganesha.  
This metric is a counter tracking cumulative events, giving operators a clear picture of request volume and server usage.

**Labels:**  
None

---

## 6) nfs_rpcs_completed_total

The metric `nfs_rpcs_completed_total` represents the total number of NFS RPC (Remote Procedure Call) requests that the NFS-Ganesha server has successfully completed processing.

**Meaning:**  
It counts every NFS client request that the server has fully processed and sent a response for, regardless of request type or result.  
This metric helps track how many requests have been handled by the server over time.

**When it is updated:**  
The value increments each time the server completes handling an NFS RPC request and sends the corresponding response back to the client.  
Monitoring this metric alongside `nfs_rpcs_received_total` helps measure throughput, server responsiveness, and identify any processing backlogs.  
This is a cumulative counter that reflects the total count of completed operations, giving insight into server workload and capacity.

**Labels:**  
None

---

## 7) nfs_errors_total

The metric `nfs_errors_total` counts the total number of errors that have occurred in the NFS-Ganesha server during operation.

**Meaning:**  
It tracks all types of errors encountered while processing NFS requests, including operational failures.  
This is a cumulative counter that helps administrators identify overall error trends and assess the health and reliability of the NFS service.

**When it is updated:**  
The counter increments each time an error event occurs in the server during execution of any operation.  
Monitoring this metric is important for troubleshooting and maintaining a stable NFS service, as a rising error count could indicate configuration issues, storage problems, or network faults.  
In summary, `nfs_errors_total` provides a consolidated overview of error events encountered by NFS-Ganesha, aiding proactive monitoring and incident response.

**Labels:**  
`version`, `operation`, `status`

---

## 8) nfs_client_requests_total

The metric `nfs_client_requests_total` is a counter that measures the total number of NFS requests made by a specific client to the NFS-Ganesha server.

**Meaning:**  
The metric counts every request initiated by each client, grouped by:  
- `client_id`: Identifies the specific NFS client making the requests (this could be an IP address, hostname, or unique client identifier used by Ganesha).  
- `operation`: Specifies the type of NFS operation performed, such as READ, WRITE, LOOKUP, REMOVE, etc.

Each time an NFS client takes an action requiring server involvement, it generates one or more operations that are counted by this metric.

**When it is updated:**  
The counter increments every time the server receives a request from a client for a particular operation.  
For example, if a client reads a file (`operation=READ`), the counter for that client and operation is increased by one.

**Why it matters:**  
This metric helps track NFS workload per client and per operation.  
It is useful for monitoring client activity, spotting heavy users, diagnosing performance issues, or auditing operation types performed on exports.

In summary, `nfs_client_requests_total` measures, per client and per operation, how often each client interacts with the NFS server—critical for usage, auditing, and troubleshooting.

**Labels:**  
`client_id`, `operation`

---

## 9) nfs_client_bytes_received_total

The metric `nfs_client_bytes_received_total` is a counter that tracks the total number of bytes received by an NFS client from the server.

**Meaning:**  
This metric measures the volume of data sent from the NFS server to a specific client.  
- `client_id`: Identifies the specific client receiving the bytes.  
- `operation`: The NFS operation under which the bytes were received (e.g., READ, GETATTR, LOOKUP).

**When it is updated:**  
The metric increments whenever the server sends data bytes to the client as part of processing an NFS operation.  
For example, during a READ operation, when the server sends file data to the client, this metric counts the bytes successfully received by the client.

**Why it matters:**  
This metric helps monitor how much data each client receives from the server, useful for understanding network traffic and client workload patterns.  
It can aid in diagnosing network bottlenecks or usage anomalies.  
In summary, `nfs_client_bytes_received_total` counts the total data bytes the NFS clients receive from the server during different NFS operations, helping track client-side data flow.

**Labels:**  
`client_id`, `operation`

---

## 10) nfs_client_bytes_sent_total

The metric `nfs_client_bytes_sent_total` is a counter that tracks the total number of bytes sent by an NFS client to the NFS server.

**Meaning:**  
This metric measures the amount of data transmitted from the client to the server during NFS operations.  
- `client_id`: Identifies the specific NFS client sending the bytes.  
- `operation`: Specifies the type of NFS operation during which the bytes were sent (e.g., WRITE, CREATE, REMOVE).

**When it is updated:**  
The counter increments every time the client sends bytes as part of performing an NFS operation.  
For example, during a WRITE operation, when the client uploads data to the server, the metric counts those sent bytes.

**Why it matters:**  
This metric helps track how much data each client is uploading to the server, useful for monitoring client workload and network usage.  
It assists in diagnosing upload or write performance bottlenecks and understanding client activity distribution.  
In summary, `nfs_client_bytes_sent_total` counts the total bytes clients send to the NFS server broken down by client and operation type, aiding in detailed performance and usage analysis.

**Labels:**  
`client_id`, `operation`

---

## 11) nfs_requests_total

The metric `nfs_requests_total` represents the total number of NFS requests received by the NFS server.

**Meaning:**  
This metric counts all incoming NFS operation requests processed by the server.  
- `operation`: The specific NFS operation type, such as READ, WRITE, LOOKUP, GETATTR, SETATTR, etc.  
Each time the server receives and processes an NFS request of a particular operation, this counter increments.

**When it is updated:**  
The counter increases whenever the server handles an NFS request for the corresponding operation type.  
It aggregates the total volume of requests over time since the server started.

**Why it matters:**  
This metric provides insight into the demand and workload on the NFS server per operation.  
It helps in monitoring server activity, spotting unusual spikes or drops in operation counts, and troubleshooting performance or load balancing issues.  
In summary, `nfs_requests_total` tracks the total count of NFS requests received by the server, grouped by operation type, offering detailed visibility into client-server interaction patterns.

**Labels:**  
`operation`

---

## 12) nfs_bytes_received_total

The metric `nfs_bytes_received_total` represents the total number of bytes received by the NFS server from clients.

**Meaning:**  
This metric counts all data bytes sent by clients to the server as part of processing NFS requests.  
- `operation`: Specifies the type of NFS operation during which the bytes were received (e.g., WRITE, CREATE).  
This indicates the data volume coming inbound to the server over the network via NFS.

**When it is updated:**  
The counter increments every time the server receives bytes of data from clients, such as during WRITE operations or other data-sending requests.

**Why it matters:**  
It reflects the inbound data load on the NFS server and is important for understanding write throughput and network utilization.  
Useful in performance monitoring, capacity planning, and troubleshooting write-heavy workloads.  
In summary, `nfs_bytes_received_total` counts the total inbound data bytes from clients during various NFS operations, offering insight into server data ingestion.

**Labels:**  
`operation`

---

## 13) nfs_bytes_sent_total

The metric `nfs_bytes_sent_total` represents the total number of bytes sent by the NFS server to clients.

**Meaning:**  
This metric counts the volume of data transferred from the server to clients across all NFS operations.  
- `operation`: Specifies the NFS operation type during which the bytes were sent (e.g., READ, GETATTR).

**When it is updated:**  
The counter increments whenever the server sends bytes as part of processing client requests.  
For instance, during a READ operation, when file data is sent from the server to the client, the metric increases by the number of bytes transmitted.

**Why it matters:**  
This metric helps monitor outbound data flow from the server, useful for understanding read workload, network utilization, and client data consumption.  
It assists in diagnosing performance, capacity, and network-related issues.  
In summary, `nfs_bytes_sent_total` tracks the total data bytes sent by the NFS server to clients, broken down by operation type, enabling detailed traffic and performance analysis.

**Labels:**  
`operation`

---

## 14) nfs_requests_by_export_total

The metric `nfs_requests_by_export_total` represents the total number of NFS requests the NFS-Ganesha server receives, categorized by both the export and operation type.

**Meaning:**  
This metric counts the number of client requests received per exported filesystem (export).  
- `export_id`: Identifies the specific export path or share on the server receiving the requests.  
- `operation`: The type of NFS operation being requested (e.g., READ, WRITE, LOOKUP, GETATTR).

**When it is updated:**  
The counter increments every time an NFS request of a particular operation is received for a specific export.  
This helps track how many operations are performed on which exports over time.

**Why it matters:**  
It provides detailed monitoring of workload distribution across various exports hosted on the server.  
Useful for identifying busy or potentially overloaded exports and understanding usage patterns per export.  
Helps in resource allocation and troubleshooting export-specific performance issues.  
In summary, `nfs_requests_by_export_total` gives a breakdown of the count of NFS requests by export and operation type, helping administrators gain precise insights into export-level NFS activity.

**Labels:**  
`export_id`, `operation`

---

## 15) nfs_bytes_received_by_export_total

The metric `nfs_bytes_received_by_export_total` measures the total number of bytes received by the NFS-Ganesha client from server, categorized by export and operation.

**Meaning:**  
It counts the volume of data sent to the NFS-Ganesha client from server.  
- `export_id`: Identifies the specific NFS export (share or path) on the server receiving the data.  
- `operation`: The type of NFS operation during which the bytes were received, such as READ or other data-downloading operations.

**When it is updated:**  
The counter increments each time the client receives bytes from server for a given operation on a particular export.  
For example, during a READ operation for Export A, the server accumulates the number of bytes sent per this metric.

**Why it matters:**  
This metric reveals the outbound data traffic to the server broken down per export and operation.  
Useful for understanding which exports handle more download or read traffic.  
Assists in workload distribution analysis, performance tuning, and capacity planning.  
In summary, `nfs_bytes_received_by_export_total` monitors server-to-client data volume received per export and operation, providing detailed insights into server data ingestion patterns.

**Labels:**  
`export_id`, `operation`

---

## 16) nfs_bytes_sent_by_export_total

The metric `nfs_bytes_sent_by_export_total` represents the total number of bytes sent by the NFS-Ganesha client for each export.

**Meaning:**  
It counts the volume of data the NFS-Ganesha client sends to servers for each export (NFS share).  
- `export_id`: Identifies the specific export the client is accessing.  
- `operation`: The type of NFS operation during which the bytes were sent, such as WRITE.

**When it is updated:**  
The counter increments each time the client sends bytes to the server related to a particular export and operation.  
For example, during a WRITE operation, bytes written to Export A will be counted here.

**Why it matters:**  
This metric helps track outbound data from the client per export and operation.  
Useful for performance analysis, identifying heavy data-sending exports, and bandwidth usage monitoring.  
In summary, `nfs_bytes_sent_by_export_total` tracks the amount of data clients send for each export and operation, providing insights into client-to-server data flows for exports.

**Labels:**  
`export_id`, `operation`

---

## 17) nfs_xprt_per_custom_data_status_count

The metric `xprt__per_custom_data_status_count` represents the total number of transport endpoints (xprts) in the NFS-Ganesha server, grouped by their custom data status.

**Meaning:**  
In NFS-Ganesha, an "xprt" (transport) corresponds to a communication endpoint used to handle NFS requests over network protocols such as TCP or UDP.  
The "custom data status" is a label that indicates the current state or association of custom data linked to each transport endpoint. For example, a status like "ASSOCIATED_TO_XPRT" means that the transport endpoint currently has custom data attached or associated with it.

**When it is updated:**  
The counter increments based on the number of transport endpoints with a particular custom data status. Changes in transport status or the attachment/detachment of custom data will update this count.

This metric is useful for monitoring the number and state of active transport handles in the server, particularly focusing on how many transports have custom data associations, which can be important for advanced connection or session tracking in NFS-Ganesha environments.

**Labels:**  
`status`

### More info about xprt and custom data

**What is an xprt (transport) in NFS-Ganesha?**  
An xprt is a transport endpoint that represents a network connection interface over which NFS requests and responses are exchanged between clients and the NFS-Ganesha server.  
It is responsible for receiving NFS requests from clients and sending responses back, typically using transport protocols such as TCP or UDP.  
In more simple terms, xprt is like a communication channel or socket that handles the network traffic for NFS operations.

**What is custom data in NFS-Ganesha?**  
Custom data refers to additional information or metadata that can be attached to various internal objects, including transport endpoints.  
This data allows NFS-Ganesha to associate extra context, state, or configuration data with a particular transport connection.  
For example, custom data might track session details, authentication state, or usage metrics specific to that transport connection.

**When are xprt and custom data used?**  
Xprts are created and managed dynamically when clients connect to the NFS-Ganesha server to perform file system operations.  
Custom data gets associated with xprts to store and manage connection-specific state or attributes needed for advanced server behaviors or optimizations.  
The metric `xprt__per_custom_data_status_count` tracks how many transport endpoints currently have such custom data associated, useful for monitoring active session state or resource usage.

In summary, xprts are network connections handling client NFS traffic, and custom data are pieces of metadata attached to these connections to track additional state or information during their lifecycle. Monitoring these helps manage and optimize NFS-Ganesha’s client connections and resource handling.

---

## 18) nfs_clients_per_state_protection_count

The metric `nfs_clients_per_state_protection_count` tracks the number of NFS clients in various states related to "protection" within the NFS-Ganesha server.

**Meaning:**  
This metric breaks down the count of connected NFS clients based on their protection state, which typically refers to the state of client lease or lock protection status (e.g., stateful client sessions, lease validity, or lock reservations managed by the server).  
It allows monitoring how many clients are in each protection state, helping gauge client session health and consistency enforcement.

**When it is updated:**  
The value updates dynamically as client sessions change state, for example when new clients connect, leases are granted or expire, or locks are acquired or released.

This metric is important for understanding client session management and state protection behavior, which affects consistency, locking, and fault tolerance in the NFS server environment.

**Labels:**  
`sp_how`

### More about sp_how values

In the context of the NFSv4.1 protocol, the "sp_how" values like `SP4_NONE`, `SP4_MACH_CRED`, and `SP4_SSV` relate to the types of state protection offered to clients when they create a client ID via the EXCHANGE_ID operation.

- `SP4_NONE`: The client waives state protection. No additional security is applied to authenticate client ID and session maintenance operations.
- `SP4_MACH_CRED`: Uses an RPCSEC_GSS-based credential related to the machine (client) credential for authenticating client ID and session operations. This protects against attackers associating rogue connections or sessions with legitimate clients.
- `SP4_SSV`: Refers to "Secret State Verifier" protection. This uses a specialized GSS mechanism (SSV) for state protection defined in NFSv4.1. It involves using secret keys internal to NFSv4.1 for authenticating and protecting the client ID and session state, with operations like SET_SSV that modify credentials in a secure way (XOR based). This method foils several types of attacks by ensuring that session state is cryptographically protected.

These mechanisms ensure that client ID and session maintenance operations in NFSv4.1 are secured using RPCSEC_GSS authentication, preventing unauthorized or malicious session hijacking or alteration.

This explanation is based on RFC 5661 (the NFSv4.1 standard), which describes these state protection methods during client ID creation.

**Note:**  
This metric counts the total number of client sessions or client states managed by the server, not necessarily the count of unique physical clients connected at any given moment.  
A single physical client machine can have multiple client sessions or multiple state handles with the server, especially if clients open multiple mounts, connections, or create separate session contexts.  
Additionally, some clients might be connected with different state protection types—`SP4_NONE` indicates clients or sessions without NFSv4 state protection. So, if some clients have multiple sessions or if there are lingering client states from previously connected sessions that have not been cleaned up yet, the count can be higher.  
The metric reflects all tracked client states by the state manager, which includes not only active connections but also some persistent or semi-active states the server maintains for consistency or recovery.

---

## 19) nfs_clients_lease_expire_count

The metric `fs_clients_lease_expire_count` tracks the number of client leases that have expired on the NFS-Ganesha server.

**What is an NFS lease:**  
In NFSv4, leases are time-limited permissions granted to clients for holding state on the server, such as open files, locks, or delegations.  
Leases require clients to periodically renew them by communicating with the server, ensuring that the server knows the client is still active and holding those states.

**What does lease expiration mean:**  
A lease expires if a client fails to renew it within the lease timeout period.  
When a lease expires, the server considers the client no longer active for that state and will release locks, close files, and revoke delegations held by the client.

**What does the metric mean:**  
`nfs_clients_lease_expire_count` is a cumulative counter of how many times leases have expired.  
This helps track client session health and server state management effectiveness.

**Why is it important:**  
Frequent lease expirations might indicate network issues, client connectivity problems, or server load problems.  
Lease expiration affects data integrity and consistency, as it forces cleanup of client state that might be needed for concurrent access coordination.

In summary, this metric shows how many client leases have timed out, which is a key factor in understanding client-server state consistency in NFS-Ganesha.

**Labels:**  
None

---

## 20) nfs_session_denied_xprt_associations_count

The metric `nfs_session_denied_xprt_associations_count` tracks the total number of times associations between NFS sessions and transport endpoints (xprts) were denied by the NFS-Ganesha server.

**Explanation:**  
In NFSv4.1 and later, sessions are used to manage client-server communication with improved reliability and ordering.  
An xprt (transport) is the network connection endpoint over which clients communicate with the NFS server.  
Associating an xprt with a session means linking the network connection to a particular client session for request processing.  
Sometimes, the server may deny such an association due to reasons like session exhaustion, resource limits, or protocol violations.

**Meaning:**  
The counter increments every time the server rejects or denies a client’s attempt to associate a session with a transport.  
This can indicate network, configuration, or scalability issues impacting client session establishment.

**Why it matters:**  
Frequent denials could lead to client connection problems or degraded performance.  
Monitoring this metric helps identify session management bottlenecks or resource constraints.  
In short, `nfs_session_denied_xprt_associations_count` shows how often the server refuses to link client sessions to transports, which is critical for maintaining client connections in NFSv4.1 environments.

**Labels:**  
None

---

## 21) nfs_v4_op_count

The metric `nfs_v4_op_count` is a counter that tracks the total number of operations performed by NFS version 4.

**Meaning:**  
This metric counts how many times each specific NFSv4 operation has been invoked on the server.  
It has two labels:  
- `operation`: The type of NFSv4 operation (e.g., READ, WRITE, LOOKUP, GETATTR, SETATTR).  
- `status`: The result or status of the operation (e.g., OK for success, or error codes for failure).

**When it is updated:**  
The count increments every time the server processes an NFSv4 operation request.  
It provides insight into the usage patterns and health of the NFSv4 server by operation type and success/failure tracking.

**Why it matters:**  
Monitoring `nfs_v4_op_count` helps identify which operations are most common and how often they succeed or fail.  
This can be useful for performance tuning, troubleshooting errors, and understanding client workload composition.

**Labels:**  
`operation`, `status`

---

## 22) nfs_v4_dropped_gss_requests_count

The metric `nfs_v4_dropped_gss_requests_count` tracks the number of NFSv4 requests that were dropped because of issues related to GSS (Generic Security Services) authentication or security.

**Explanation:**  
GSS (Generic Security Services) is a security framework used in NFSv4 for secure authentication and data integrity via mechanisms like Kerberos.  
Dropped GSS Requests are those requests that fail GSS authentication checks, cannot be verified, or cause security-related problems in processing the request securely.

**Meaning:**  
This is a cumulative count of how many NFSv4 requests were dropped due to GSS security failures or verification issues, rather than being processed normally.

**Why it matters:**  
Dropped GSS requests can indicate authentication problems, misconfiguration of security, or attacks.  
Monitoring this metric helps identify client or server-side security issues that may impact NFSv4 operation.  
A rising count signals potential access or communication problems between clients and server under secure configurations.

In summary, `nfs_v4_dropped_gss_requests_count` shows how many NFSv4 requests have been discarded due to GSS security validation failures, important for troubleshooting and securing NFSv4 deployments.

**Labels:**  
None

---

## 23) nfs_idmapping_cache_uses_total

The metric `nfs_idmapping_cache_uses_total` tracks the total number of times the NFS-Ganesha server has successfully used the ID mapping cache for mapping user or group IDs during NFS operations.

**Meaning:**  
It records every instance where the server finds an existing mapping in its cache and uses it, instead of having to query an external identity source for UID/GID translation.  
High cache usage reflects efficient reuse and faster NFS operations, reducing latency from external lookups.

**When it is updated:**  
The metric increments each time NFS-Ganesha needs to map a UID or GID and successfully finds the required translation already stored in the cache.  
Typical triggers include file access, ownership checks, or permission verification during NFS requests where ID mapping is necessary.

**Why it matters:**  
Effective cache usage leads to better performance and responsiveness under heavy NFS workloads.  
Low cache utilization could indicate misconfigured caching or excessive external ID lookups, impacting server efficiency.

**Labels:**  
`cache`, `hit`

### More info about idmapping cache uses

idmapping__cache_uses_total{cache="uid_to_user",hit="success"} 4
idmapping__cache_uses_total{cache="gid_to_group",hit="success"} 4


These are counters from the NFS-Ganesha ID mapping cache subsystem.  
- `cache="uid_to_user"`: Counts the number of successful cache hits while mapping numeric user IDs (UIDs) to user names.  
- `cache="gid_to_group"`: Counts the number of successful cache hits while mapping numeric group IDs (GIDs) to group names.  
- `hit="success"`: Indicates these counts are for successful resolutions (cache hits).

**What uid_to_user Cache Does:**  
When NFS-Ganesha receives a request with UID 1001, it needs to find out "who is UID 1001?"  
Instead of querying external sources (like /etc/passwd, LDAP, or Active Directory) every time, it caches the mapping: UID 1001 → "john"  
The `uid_to_user` cache stores these UID-to-username translations.

**Real-world Example:**  
Client: "I want to read file.txt as UID 1001"  
Server: "Let me check who UID 1001 is..."  
Cache Hit: "UID 1001 = john" (cached result)  
Server: "OK, john can access this file"

---

## 23) nfs_idmapping_failures_total

The metric `nfs_idmapping_failures_total` counts the total number of failures encountered during ID mapping operations in NFS-Ganesha.

**Meaning:**  
ID mapping in NFS refers to the process of converting between numeric user IDs (UIDs) or group IDs (GIDs) and their corresponding usernames or group names.  
Failures occur when the server is unable to resolve a mapping—meaning it can't translate a UID/GID to a username/group name or vice versa.

**Reasons for failure may include:**  
- The requested ID does not exist on the server or in directory services (like LDAP or NIS)  
- The mapping source is unreachable or misconfigured  
- There is a domain mismatch between client and server (e.g., different nfsmapid_domain settings)  
- Communication or configuration errors in the mapping process  

**When it is updated:**  
The counter increments every time NFS-Ganesha attempts a mapping (during file access, permission checks, or ownership resolution) and does not find a valid result, returning an error or unknown mapping.

**Why it matters:**  
This metric is important for diagnosing access issues, permission errors, or unexpected “unknown” user/group entries in file metadata.  
Persistent or increasing failures can indicate configuration problems or incomplete identity information between NFS clients and servers.

In summary, `nfs_idmapping_failures_total` tracks how often ID mapping fails in NFS, helping administrators monitor and troubleshoot identity-related issues in distributed file system environments.

**Labels:**  None

---

# Gauge

## 1) nfs_rpcs_in_flight

The metric `nfs_rpcs_in_flight` is a gauge that represents the number of NFS requests currently being processed (or "in flight") by the server at any given moment.

**Meaning:**  
This gauge measures how many NFS Remote Procedure Calls (RPCs) are actively being handled by the server.  
It reflects the current level of concurrency or ongoing workload on the server.  
Unlike counters, which only go up, a gauge can go up or down as requests start and finish.

**When it is updated:**  
The metric increases when a new NFS request begins processing.  
It decreases when an NFS request is completed and no longer being processed.  
The value at any point in time shows the current number of simultaneous active NFS requests.

**Why it matters:**  
This metric helps monitor server load and concurrency, revealing how busy the server is.  
High values may indicate saturation or potential bottlenecks.  
Low values might indicate underutilization or low client activity.  
In summary, `nfs_rpcs_in_flight` gives a real-time snapshot of active NFS requests on the server, useful for performance monitoring and capacity planning.

**Labels:**  
None

---

## 2) nfs_last_client_update

The metric `nfs_last_client_update` is a gauge that represents the timestamp of the last update made by a specific NFS client.

**Meaning:**  
This metric records the time when the NFS server last received an update or request from the given client.  
The only label, `client_id`, identifies the unique client the timestamp corresponds to.  
The value is expressed in nanoseconds (nsec) since the Unix epoch (typically), allowing precise time tracking.

**When it is updated:**  
The gauge is updated whenever the server receives any valid request or communication from the client.  
Each fresh interaction or operation from the client resets this timestamp to the current time.

**Why it matters:**  
This metric helps monitor client activity and detect inactive or stale clients by checking how recently they communicated.  
Useful for timeout management, performance tuning, and auditing client behavior.  
In summary, `nfs_last_client_update` provides a precise timestamp of the most recent interaction from each client to the NFS server, assisting with client activity tracking and management.

**Labels:**  
`client_id`

---

## 3) nfs_clients_confirmed_count

The metric `nfs_clients_confirmed_count` represents the total number of clients that the NFS server has confirmed as active and valid.

**Meaning:**  
This count tracks how many clients have successfully established and maintained valid sessions or state with the NFS server.  
"Confirmed" clients are those who have passed necessary protocol handshakes, authentication, or lease validations and are recognized as legitimate active clients.  
This metric provides an indication of how many clients the server currently recognizes as connected and properly interacting.

**When it is updated:**  
The count increases when a new client completes its initial handshake, authentication, or state creation with the server.  
It decreases when clients disconnect, time out, or are otherwise no longer recognized as active.  
It reflects the dynamic number of valid client sessions maintained in real time.

**Why it matters:**   
It is useful to monitor the number of active clients to understand server load and resource allocation.  
Tracking confirmed clients helps in tuning server performance, managing concurrent connections, and detecting anomalies such as unauthorized access or client churn.  
In summary, `nfs_clients_confirmed_count` shows how many clients are currently confirmed and actively interacting with the NFS server, helping administrators monitor client activity and server health.

**Labels:**  
None

---

## 4) connection_manager__clients

This gauge metric reports the number of clients currently managed by the connection manager in various connection states.

**Labels:**  
`state`: Represents the state of the clients' connections. Possible states include:  
- `ACTIVE`: Clients with active, established connections.  
- `ACTIVATING`: Clients in the process of establishing connections.  
- `DRAINING`: Clients undergoing graceful disconnection or resource cleanup.  
- `DRAINED`: Clients whose connections have been fully closed but are still tracked for cleanup or bookkeeping.

**Meaning:**  
This metric reflects the number of client connections the server is managing at each stage of the connection lifecycle. It helps visualize connection load and how many clients are connected, connecting, disconnecting, or have been disconnected recently but not fully cleaned up.

**When it updates:**  
Incremented when new clients connect or move to a particular state. Decremented or moved when clients disconnect, finish draining, or complete their connection lifecycle. This metric constantly changes as clients connect, interact, and disconnect.

**Why it matters:**  
Monitoring connection states helps administrators understand server client load, connection dynamics, and resource usage. It aids in troubleshooting connection-related issues such as lingering clients in draining states or underutilized server connections. Helps ensure server scalability, efficient resource utilization, and proper connection cleanup.  
In essence, `connection_manager__clients` gives a clear snapshot of how many clients the connection manager is dealing with at each connection stage, supporting overall server monitoring and management.

**Labels:**  
`state`

---

## 5) nfs_locks_count

The metric `nfs_locks_count` is a gauge that represents the total number of locks in different categories currently held or waiting in the NFS-Ganesha server.

**Labels:**  
- `lock_type="waiters"`: Number of clients or processes currently waiting for locks (lock waiters).  
- `lock_type="holders"`: Number of clients or processes currently holding locks (lock holders).

**Meaning:**  
`lock_type="holders"` counts the active locks currently held by clients on files or resources.  
`lock_type="waiters"` counts locks that are requested but not yet granted, so clients are waiting for the lock owners to release them.  
These locks correspond to file locks or byte-range locks used for synchronization and consistency control in NFS.

**When it is updated:**  
The count of holders increments when a lock is acquired and decremented when a lock is released.  
The count of waiters increments when clients attempt to acquire locks that are currently held by others, and decremented when locks are granted or requests canceled.

**Why it matters:**  
Monitoring lock counts helps identify contention or blocking issues in an NFS environment.  
A high number of waiters can indicate lock contention or NFS performance issues due to blocking.  
The number of holders indicates current lock utilization and concurrent access patterns.  
In summary, `nfs_locks_count` provides insight into the locking behavior on the NFS server by tracking how many locks are actively held versus how many clients are waiting for locks, which is vital for understanding file access concurrency and potential bottlenecks.

**Labels:**  
`lock_type`

---

## 6) idmapping__cache_entries

The metric `idmapping__cache_entries_total` is a gauge that counts the number of entries currently stored in the ID mapping cache of NFS-Ganesha, broken down by cache entity types.

**Explanation of labels and values:**  
`cache_entity`: Describes the type of ID mapping cache entry.  
- `USER`: Cache entries mapping numeric user IDs (UIDs) to usernames.  
- `GROUP`: Cache entries mapping numeric group IDs (GIDs) to group names.  
- `USER_GROUPS`: Cache entries for groups associated with users.  
- `NEGATIVE_USER`: Negative cache entries for user lookups that failed (user does not exist or resolution failed).  
- `NEGATIVE_GROUP`: Negative cache entries for group lookups that failed.  
- `NEGATIVE_UID`: Negative cache entries for UID lookups that failed.

**Meaning:**  
The count under each label shows how many of that entry type are currently cached.  
Positive entries like USER and GROUP mean successful ID mappings cached.  
Negative entries mean failed lookups cached to avoid repeating expensive failed queries.

**When it updates:**  
This gauge updates dynamically as ID mappings are added or removed in the cache during NFS operations.  
Entries get added when a new mapping is resolved and cached.  
Negative entries get cached when the server fails to resolve a user or group, to avoid repeated retries.

**Why it matters:**  
Maintaining this cache improves performance by reducing external identity lookups during file access.  
Tracking the number of positive and negative cache entries helps in tuning cache size and diagnosing ID mapping problems.  
Large negative caches may suggest configuration or identity source issues.  
Helps ensure efficient UID/GID translation essential for correct file ownership and permissions in NFS.  
In short, `idmapping__cache_entries_total` gives a detailed view of how many and what type of ID mappings (including failed lookups) are cached in NFS-Ganesha, supporting performance and diagnostics for identity management.

---

## 7) Threads_currently_scheduled

The metric `nfs_threads_currently_scheduled` refers to the number of NFS-Ganesha server worker threads that are currently scheduled to run or are actively running.

**Meaning:**  
NFS-Ganesha is a multi-threaded user-space NFS server. It uses worker threads to handle client requests concurrently.  
`nfs_threads_currently_scheduled` represents how many of these worker threads are currently scheduled by the operating system to execute.  
It reflects the server's concurrency level and workload handled at the threading level.

**When it updates:**  
This metric updates dynamically as the server schedules or deschedules worker threads.  
Increases with newly assigned threads ready to process requests.  
Decreases when threads go idle, block, or complete their current work.

**Why it matters:**  
Helps monitor server load and concurrency.  
High values can indicate good utilization or potential thread saturation.  
Low values can indicate idle threads or underutilization.  
Important for performance tuning to ensure adequate threading for expected client load.  
In summary, `Threads_currently_scheduled` in NFS-Ganesha shows the number of internal worker threads currently active in processing or awaiting processing of NFS requests, providing insight into the server's multi-threading concurrency and workload handling.

---

## 8) threads_schedulable

The metric `nfs_threads_schedulable` in NFS-Ganesha reflects the maximum number of threads that the NFS-Ganesha server can schedule or use concurrently.

**Meaning:**  
This is the upper limit or capacity of worker threads configured and available to the NFS-Ganesha server for processing NFS requests concurrently.

**When it updates:**  
This metric typically corresponds to the configured maximum number of worker threads. It might be updated if the configuration changes dynamically or when threads are created/destroyed.

**Why it matters:**  
It determines the maximum concurrency the server can handle. More threads can allow higher parallelism and throughput but also consume more memory and CPU. Setting this too low can bottleneck request processing; too high can exhaust system resources.

**Example scenario:**  
If `nfs_threads_schedulable` is 256, the server can schedule up to 256 threads concurrently to handle client requests.

---

## 9) ganesha_build_info

The metric `ganesha_build_info` is a gauge that provides informational details about the current build of the NFS-Ganesha server instance.

This metric exposes key metadata about the NFS-Ganesha build for the running server instance.  
- `BUILT_TIME`: The timestamp when the NFS-Ganesha binary was built (e.g., "Sep 25 2025 03:38:35").  
- `GANESHA_VERSION`: The version identifier or commit hash of the NFS-Ganesha build (e.g., "V6-dev.13-424-g99aa2f7db").  
- `SERVER_SCOPE`: The scope or name of the Ganesha server instance, typically clusterid (e.g., "rhs-srv-09-CentOS9-sreedhar-vm1_NFS-Ganesha").  

Its value represents that this is the current active build info of the running server.

**Why it matters:**  
Helps correlate observed server behavior or performance with specific versions.  
Facilitates troubleshooting by knowing the code base running in production.

**Labels:**  
`BUILT_TIME`, `GANESHA_VERSION`, `CLUSTERID`# 1) nfs_request_size_bytes

The `nfs_request_size_bytes` metric is a histogram representing the distribution of NFS request sizes in bytes, categorized by the NFS operation type (e.g., "write").

**Components of the histogram metric:**  
- `_count`: The total number of observations recorded for this metric. For example:  
  `nfs_request_size_bytes_count{operation="write"} 662` means 662 write requests have been measured.  
- `_sum`: The sum of the sizes of all observed requests. For example:  
  `nfs_request_size_bytes_sum{operation="write"} 691533760` means the total bytes across all 662 write requests sum to 691,533,760 bytes.  
- `_bucket{le=""}`: Buckets represent cumulative counts of requests whose size is less than or equal to (≤) the given value in bytes (le stands for "less or equal").  
  For example:   
  `nfs_request_size_bytes_bucket{operation="write",le="524288"} 3` means 3 write requests were of size 524,288 bytes or less.  
  `nfs_request_size_bytes_bucket{operation="write",le="1048576"} 662` means all 662 write requests were of size 1,048,576 bytes or less.

**Labels:**  
`operation`

---

# Histogram

# 1) nfs_request_size_bytes

The `nfs_request_size_bytes` metric is a histogram representing the distribution of NFS request sizes in bytes, categorized by the NFS operation type (e.g., "write").

**Components of the histogram metric:**  
- `_count`: The total number of observations recorded for this metric. For example:  
  `nfs_request_size_bytes_count{operation="write"} 662` means 662 write requests have been measured.  
- `_sum`: The sum of the sizes of all observed requests. For example:  
  `nfs_request_size_bytes_sum{operation="write"} 691533760` means the total bytes across all 662 write requests sum to 691,533,760 bytes.  
- `_bucket{le=""}`: Buckets represent cumulative counts of requests whose size is less than or equal to (≤) the given value in bytes (le stands for "less or equal").  
  For example:   
  `nfs_request_size_bytes_bucket{operation="write",le="524288"} 3` means 3 write requests were of size 524,288 bytes or less.  
  `nfs_request_size_bytes_bucket{operation="write",le="1048576"} 662` means all 662 write requests were of size 1,048,576 bytes or less.

**Labels:**  
`operation`

---

# 2) nfs_response_size_bytes

The `nfs_response_size_bytes` metric is a histogram that captures the distribution of sizes (in bytes) of NFS responses.

**Example Metrics:**  

```
#HELP nfs_response_size_bytes Response size in bytes.
#TYPE nfs_response_size_bytes histogram
nfs_response_size_bytes_count{operation="read"} 500
nfs_response_size_bytes_sum{operation="read"} 524288000
nfs_response_size_bytes_bucket{operation="read",le="1024"} 20
nfs_response_size_bytes_bucket{operation="read",le="8192"} 100
nfs_response_size_bytes_bucket{operation="read",le="65536"} 400
nfs_response_size_bytes_bucket{operation="read",le="+Inf"} 500
```


**Explanation:**  
- `_count`:  
  `nfs_response_size_bytes_count{operation="read"} 500` means 500 read responses were observed in total.  
- `_sum`:  
  `nfs_response_size_bytes_sum{operation="read"} 524288000` means the total bytes sent as read responses sum to 524,288,000 bytes (~500 MB).  
- `_bucket{le="X"}`:  
  Buckets mark the count of responses with sizes less than or equal to X bytes. For example:  
  `nfs_response_size_bytes_bucket{operation="read",le="1024"} 20` means 20 read responses were ≤ 1024 bytes.  
  `...le="8192"} 100` means 100 read responses were ≤ 8 KB.  
  `...le="65536"} 400` means 400 read responses were ≤ 64 KB.  
  `...le="+Inf"} 500` means all 500 read responses were counted (bucket with infinity upper bound).  

This detailed distribution helps understand the typical response sizes and identify abnormal or unexpected payload sizes in NFS communication.

**Labels:**  
`operation`

---
## 3) nfs_latency_ms

The `nfs_latency_ms` metric is a histogram that records the distribution of NFS request latencies measured in milliseconds, categorized by operation type.

**Example Metrics:**  

```
HELP nfs_latency_ms Request latency in ms.
TYPE nfs_latency_ms histogram
nfs_latency_ms_count{operation="commit"} 10
nfs_latency_ms_sum{operation="commit"} 6852
nfs_latency_ms_bucket{operation="commit",le="0.1"} 0
nfs_latency_ms_bucket{operation="commit",le="0.15"} 0
```


**Explanation:**  
- `_count`:  
  `nfs_latency_ms_count{operation="commit"} 10` means 10 commit requests have been observed.  
- `_sum`:  
  `nfs_latency_ms_sum{operation="commit"} 6852` means the total latency summed over all 10 commit requests is 6852 milliseconds.  
- `_bucket{le="X"}`:  
  Buckets are cumulative counts of requests with latency less than or equal to the given value X (in milliseconds).  
  For example, `nfs_latency_ms_bucket{operation="commit",le="0.1"} 0` means no commits had latency ≤ 0.1ms.  
  Similarly for 0.15ms bucket — also 0 in this example.

**How it works:**  
Every observed request latency is classified into the appropriate latency bucket.  
Buckets have increasing limits (le = less or equal to), allowing to see latency distribution.  
Total count and sum provide the number of requests and aggregate latency.  
Using this histogram, percentiles (like 50th or 99th percentile latency) can be computed.

**Labels:**  
`operation`

---

## 4) nfs_request_size_by_export_bytes

The `nfs_request_size_by_export_bytes` metric is a histogram collecting the distribution of NFS request sizes in bytes, categorized by two labels: operation (e.g., write, read) and export_id (identifying the specific export/share).

**Generalized explanation for this two-label histogram:**  
- `_count`: Total number of requests observed for a specific operation on a given export.  
  Example: `nfs_request_size_by_export_bytes_count{operation="write", export_id="123"}` might be 1000, meaning 1000 write requests observed on export 123.  
- `_sum`: The sum of bytes for all those requests.  
  Example: `nfs_request_size_by_export_bytes_sum{operation="write", export_id="123"}` might be 1073741824 (1 GB), meaning total bytes written in those 1000 requests.  
- `_bucket{le="X"}`: Buckets count the number of requests with sizes less than or equal to X bytes cumulatively. The le label means "less or equal to" bucket boundary.  
  Example: `nfs_request_size_by_export_bytes_bucket{operation="write", export_id="123", le="1024"}` 20 means 20 requests on that export were ≤ 1KB in size.  
  `nfs_request_size_by_export_bytes_bucket{operation="write", export_id="123", le="1048576"}` 1000 means all 1000 requests were ≤ 1MB.

**What it helps with:**  
Understand size distribution of requests per export and operation.  
Identify load patterns and optimize export performance.  
Calculate percentiles per export (e.g., median request size for export 123).  
Troubleshoot performance issues highlighted by unusual request size patterns on specific exports.

**Labels:**  
`export_id`, `operation`

---

## 5) nfs_response_size_by_export_bytes

The `nfs_response_size_by_export_bytes` metric is a histogram that captures the distribution of NFS response sizes in bytes, categorized by two labels: operation (such as read, write, etc.) and export_id (identifying the specific export or share on the server).

**Explanation of the metric:**  
- `_count`: The total number of responses observed for a specific operation and export.  
  For example, `nfs_response_size_by_export_bytes_count{operation="read", export_id="123"}` shows how many read responses were sent for export 123.  
- `_sum`: The sum of the sizes (in bytes) of all responses for that operation and export.  
  For example, `nfs_response_size_by_export_bytes_sum{operation="read", export_id="123"}` indicates the total bytes sent in those read responses.  
- `_bucket{le="X"}`: Represents the cumulative count of responses where the size is less than or equal to X bytes, filtered by operation and export. The le label means "less than or equal to".  
  For example, `nfs_response_size_by_export_bytes_bucket{operation="read", export_id="123", le="65536"}` means the count of all read responses that were ≤ 64 KB in size for export 123.

**How it works:**  
Each observed NFS response size is placed into a bucket based on its size.  
Buckets are cumulative, so counts in progressively larger buckets include all smaller buckets.  
This distribution allows measuring response size percentiles and understanding the typical and extreme response sizes per export and operation.

**Why it matters:**  
It helps monitor the distribution of response sizes for specific exports, which can indicate workload characteristics or potential issues.  
Useful to confirm if certain exports consistently serve smaller or larger responses, which may impact performance or tuning decisions.  
Supports performance tuning, capacity planning, and anomaly detection on a per-export basis.

**Labels:**  
`export_id`, `operation`

---

## 6) nfs_latency_ms_by_export

The `nfs_latency_ms_by_export` metric is a histogram that measures the distribution of NFS request latencies (in milliseconds), categorized by export, operation, and optionally path.

**Understanding the example metrics:**  
```
HELP nfs_latency_ms_by_export Request latency by export in ms.
TYPE nfs_latency_ms_by_export histogram
nfs_latency_ms_by_export_count{export="export_id=12345",operation="setattr",path="/exp1"} 2
nfs_latency_ms_by_export_sum{export="export_id=12345",operation="setattr",path="/exp1"} 9
nfs_latency_ms_by_export_bucket{export="export_id=12345",operation="setattr",path="/exp1",le="0.1"} 0
nfs_latency_ms_by_export_bucket{export="export_id=12345",operation="setattr",path="/exp1",le="0.15"} 0

```


**Components:**  
- `_count`: This indicates the total number of requests observed for the given operation on the specified export and path. In this example, 2 setattr requests were observed.  
- `_sum`: The total latency (in milliseconds) accumulated for all those requests. Here, the sum is 9 ms total latency across 2 requests.  
- `_bucket{le="X"}`: These are cumulative counts of requests with latency less than or equal to X milliseconds. For example, `le="0.1"` means the count of requests completing within 0.1 ms. In the example, 0 requests completed within 0.1 ms, 0 within 0.15 ms, and so on.

**How it works:**  
Each request latency falls into one latency bucket based on its duration.  
Bucket counts accumulate for increasing latency bounds (le values).  
You can analyze latency distributions and calculate percentiles using functions like `histogram_quantile()`.

**Why it matters:**  
Helps understand the latency profile of operations per export and path.  
Identify slow operations or exports with higher latency.  
Useful for performance tuning and detecting regression or bottlenecks.

**Labels:**  
`export_id`, `operation`, `path`

---

## 7) nfs_xprt_sessions_count

The metric `nfs_xprt_sessions_count` is a histogram that shows the distribution of the number of sessions associated with each network transport (xprt) in NFS-Ganesha.

**Explanation of the example metrics:**  

```
HELP xprt__sessions_count Distribution of number of sessions associated with each xprt
TYPE xprt__sessions_count histogram
xprt__sessions_count_count 3
xprt__sessions_count_sum 2
xprt__sessions_count_bucket{le="1"} 3
xprt__sessions_count_bucket{le="2"} 3
xprt__sessions_count_bucket{le="4"} 3
```


**Components:**  
- `_count`: The total number of observations, here indicating the number of xprt instances observed.  
  For example, `xprt__sessions_count_count 3` means 3 different transport instances (e.g., TCP sockets) were measured.  
- `_sum`: The sum of the number of sessions across all those transports.  
  For example, `xprt__sessions_count_sum 2` means combined total of 2 sessions were associated across these transports.  
- `_bucket{le="X"}`: Buckets count how many xprt instances have a number of sessions less than or equal to X.  
  For example, `xprt__sessions_count_bucket{le="1"} 3` means all 3 xprt instances have 1 or fewer sessions. Similarly for le="2" and le="4".

**Understanding the numbers:**  
Seeing the counts equal across buckets means all three transports have session counts ≤1.  
The sum being 2 implies not every transport has exactly 1 session (some might have zero).

**What it tells you:**  
Distribution of session load across transports.  
How evenly sessions are spread or concentrated on specific transports.

**Labels:**  
None

---

## 8) nfs_session_connections_count

The metric `nfs_session_connections_count` is a histogram that shows the distribution of the number of session-connections across all NFS sessions.

**Example metrics details:**  

```
HELP session__connections_count Distribution of number of session-connections across sessions
TYPE session__connections_count histogram
session__connections_count_count 2
session__connections_count_sum 2
session__connections_count_bucket{le="1"} 2
session__connections_count_bucket{le="2"} 2
session__connections_count_bucket{le="4"} 2
session__connections_count_bucket{le="6"} 2
session__connections_count_bucket{le="8"} 2
```


**Explanation of components:**  
- `_count`: Number of session connections observed. In this example, the _count is 2, meaning two separate session connections were measured.  
- `_sum`: Sum of the counts of session connections across all measurements. Here, _sum is 2, indicating the total number of session-connections summed is 2.  
- `_bucket{le="X"}`: Represents cumulative counts of session connections with values less than or equal to X. In this case, all session connections (2) fall under all buckets with thresholds 1, 2, 4, 6, and 8.

**How to interpret:**  
The histogram indicates that there are 2 session connections in total.  
Both session connections have a count less than or equal to 1 (since count for bucket `le="1"` is 2).  
This shows that the current observed sessions have between 1 and 2 connections, but in this case, both are ≤1.

**Why it matters:**  
This metric helps monitor how many connections are associated per NFS session.  
Useful for understanding session load, verifying connection multiplexing, or detecting abnormal connection counts.  
Important for troubleshooting connection-related performance or scaling issues.

**Labels:**  
None

---

## 9) nfs_v4_op_latency

The metric `nfsv4__op_latency` is a histogram measuring the latency of NFSv4 operations in milliseconds, broken down by operation type and status.

**Explanation of the example:**  

```
HELP nfsv4__op_latency NFSv4 Operations Latency [ms]
TYPE nfsv4__op_latency histogram
nfsv4__op_latency_count{op="RECLAIM_COMPLETE",status="NFS4_OK"} 2
nfsv4__op_latency_sum{op="RECLAIM_COMPLETE",status="NFS4_OK"} 0
nfsv4__op_latency_bucket{op="RECLAIM_COMPLETE",status="NFS4_OK",le="1"} 2
nfsv4__op_latency_bucket{op="RECLAIM_COMPLETE",status="NFS4_OK",le="2"} 2
nfsv4__op_latency_bucket{op="RECLAIM_COMPLETE",status="NFS4_OK",le="4"} 2
```


**Components:**  
- `_count`: Counts the number of observed completions of the specified operation with the given status. Here, 2 observations of the operation RECLAIM_COMPLETE with status NFS4_OK.  
- `_sum`: Total latency in milliseconds summed over these observations. Here, total latency is 0 ms indicating the operations were extremely fast or latency measured under precision threshold.  
- `_bucket{le="X"}`: Buckets denote cumulative counts of operations whose latency is less than or equal to X milliseconds. For example, 2 operations finished in ≤ 1 ms, ≤ 2 ms, and ≤ 4 ms — since buckets are cumulative.

**Description of some key NFSv4 operations:**  
- `RECLAIM_COMPLETE`: Client completes reclaiming lock/state during recovery.  
- `DESTROY_CLIENTID`: ClientID destruction, typically during shutdown.  
- `SEQUENCE`: Core operation for session sequencing in NFSv4.1+.  
- `SECINFO_NO_NAME`: Security information query without name.  
- `EXCHANGE_ID`: Initial exchange operation for session setup.  
- `PUTFH`: Set current filehandle.  
- `ACCESS`: Check access permissions.  
- `GETATTR`: Get attributes of a file.  
- `GETFH`: Get current filehandle.  
- `PUTROOTFH`: Set current filehandle to root.  
- `LOOKUP`: Look up name in directory.  
- `DESTROY_SESSION`: Close/terminate a session.  
- `CREATE_SESSION`: Create a new sessioning the end of reclaiming stale state.

**Why this metric matters:**  
Measuring latency for critical NFSv4 operations like RECLAIM_COMPLETE helps monitor server responsiveness during recovery phases.  
Low latencies imply a smooth recovery without performance issues, while higher latencies could signal delays or contention.

**Labels:**  
`operation`, `status of the operation`

---

## 10) nfs_v4_compound_ops_count

The metric `compound__ops_count` is a histogram that measures the number of operations contained within each NFS compound procedure received by the server.

**Explanation of given metrics:**  

```
HELP compound__ops_count Number of Operations in a Compound
TYPE compound__ops_count histogram
compound__ops_count_count 45
compound__ops_count_sum 127
compound__ops_count_bucket{le="1"} 9
compound__ops_count_bucket{le="2"} 11
compound__ops_count_bucket{le="4"} 41
compound__ops_count_bucket{le="8"} 45
compound__ops_count_bucket{le="16"} 45
compound__ops_count_bucket{le="32"} 45
compound__ops_count_bucket{le="64"} 45
compound__ops_count_bucket{le="128"} 45
compound__ops_count_bucket{le="256"} 45
compound__ops_count_bucket{le="512"} 45
```


**Components:**  
- `_count`: Number of compound requests observed. Here, 45 compound requests (each containing multiple operations) were counted.  
- `_sum`: Sum of the number of operations across all compound requests. The total of 127 operations were performed across these 45 compound requests.  
- `_bucket{le="X"}`: Cumulative count of compound requests that contain less than or equal to X operations. For example, 9 compounds had ≤1 operation, 11 had ≤2 operations, 41 had ≤4, and all 45 had ≤8 or more.

**How to interpret:**  
Compound RPCs allow batching multiple NFS operations in a single request to reduce network overhead.  
Most compound requests have between 1 to 8 operations in this dataset.  
Larger compounds with many operations are comparatively less frequent or absent beyond 8.

**Why it matters:**  
Shows how clients batch operations to optimize NFS performance.  
Helps monitor compound request sizes for tuning server concurrency and throughput.  
Monitors if compounds are small (few ops) or large (many ops), affecting latency and load.

**Summary:**  
`compound__ops_count` tracks the number of individual operations inside each NFS compound RPC, offering insight into request batching efficiency and NFS protocol usage patterns.

**Labels:**  
None

---

## 11) nfs_compound_latency

The metric `compound__latency` is a histogram that measures the latency of NFS compound procedures in milliseconds, categorized by status (such as "NFS4_OK").

**Explanation of the example metric:**  

```
HELP compound__latency Compound Latency Histogram [ms]
TYPE compound__latency histogram
compound__latency_count{status="NFS4_OK"} 45
compound__latency_sum{status="NFS4_OK"} 1
compound__latency_bucket{status="NFS4_OK",le="1"} 45
compound__latency_bucket{status="NFS4_OK",le="2"} 45
compound__latency_bucket{status="NFS4_OK",le="4"} 45
compound__latency_bucket{status="NFS4_OK",le="8"} 45
compound__latency_bucket{status="NFS4_OK",le="16"} 45
```

**Components:**  
- `_count`: Number of compound requests measured with the given status. Here, 45 compound requests with "NFS4_OK" status were observed.  
- `_sum`: Total time in milliseconds summed across all these compound requests. Here, the sum is 1 ms, indicating very low total latency.  
- `_bucket{le="X"}`: Cumulative count of compound requests with latency less than or equal to X milliseconds. For example, all 45 observed compounds completed in ≤ 1 ms, ≤ 2 ms, ≤ 4 ms, and so on.

**Meaning:**  
Compound requests batch multiple NFS operations, so this metric measures the overall latency experienced per compound.  
Low latency values combined with all counts showing less than small ms values indicate efficient processing.  
Useful for performance monitoring to catch latency spikes or slowdowns in compound requests.

**Labels:**  
`status`

---

## 12) nfs_connection_manager_connection_started_latencies

The metric `connection_manager__connection_started_latencies` is a histogram that measures the latencies (in milliseconds) taken to start connections as managed by the Connection Manager in NFS-Ganesha, grouped by the result of the connection attempt (e.g., "ALLOW").

**Explanation with provided metric details:**  

```
HELP connection_manager__connection_started_latencies Connection Manager Connection Started Latencies per Result [ms]
TYPE connection_manager__connection_started_latencies histogram
connection_manager__connection_started_latencies_count{result="ALLOW"} 2
connection_manager__connection_started_latencies_sum{result="ALLOW"} 0
connection_manager__connection_started_latencies_bucket{result="ALLOW",le="1"} 2
connection_manager__connection_started_latencies_bucket{result="ALLOW",le="2"} 2
connection_manager__connection_started_latencies_bucket{result="ALLOW",le="4"} 2
connection_manager__connection_started_latencies_bucket{result="ALLOW",le="8"} 2
connection_manager__connection_started_latencies_bucket{result="ALLOW",le="16"} 2
```


**Components:**  
- `_count`: Represents the total number of connection start attempts with the specified result label. Here, 2 connection start attempts resulted in "ALLOW."  
- `_sum`: The total latency in milliseconds summed over all measured connection starts with that result. Here, the sum is 0 ms, indicating extremely fast connection startups or latency values below the measurement precision.  
- `_bucket{le="X"}`: Buckets represent the cumulative count of connection starts that took less than or equal to X milliseconds. For instance, both connection starts completed in ≤ 1 ms, ≤ 2 ms, ≤ 4 ms, and so on.

**Meaning:**  
This histogram tracks how long it takes the Connection Manager in NFS-Ganesha to initiate new client connections.  
Grouping by the result (such as "ALLOW") can help differentiate successful vs. blocked/denied connections and their respective latencies.

**Why it matters:**  
Understanding connection start latencies helps identify startup delays that could impact client responsiveness.  
Helps detect performance bottlenecks or policy-enforced delays in connection handling.  
Useful for monitoring and optimizing connection management efficiency in the server.

**Labels:**  
`result`

---

## 13) nfs_connection_manager_drain_local_client_latencies

The metric `nfs_connection_manager_drain_local_client_latencies` is a histogram that measures the latency (in milliseconds) taken to drain local clients by the Connection Manager in NFS-Ganesha, categorized by the result of the drain attempt (such as "STUCK").

**Explanation of the example metric:**  

```
HELP connection_manager__drain_local_client_latencies Connection Manager Drain Local Client Latencies per Result [ms]
TYPE connection_manager__drain_local_client_latencies histogram
connection_manager__drain_local_client_latencies_count{result="STUCK"} 3
connection_manager__drain_local_client_latencies_sum{result="STUCK"} 100
connection_manager__drain_local_client_latencies_bucket{result="STUCK",le="10"} 1
connection_manager__drain_local_client_latencies_bucket{result="STUCK",le="50"} 2
connection_manager__drain_local_client_latencies_bucket{result="STUCK",le="100"} 3
```


**Explanation:**  
- `_count = 3`: There were 3 drain attempts that ended with the "STUCK" result.  
- `_sum = 100 ms`: The total cumulative latency spent draining local clients and getting stuck was 100 milliseconds.  

**Buckets:**  
- `le="10"`: 1 client drain took 10 ms or less.  
- `le="50"`: 2 clients drained in 50 ms or less (includes the 1 from previous bucket).  
- `le="100"`: All 3 drains took 100 ms or less.

**Interpretation:**  
One draining client was stuck but resolved quickly (≤ 10 ms).  
Another client took a longer time but still finished within 50 ms.  
All stuck drain attempts completed within 100 ms total.

**Why it matters:**  
It helps in identifying client drain operations that are stuck or delayed.  
Valuable for diagnosing connection release issues or resource leaks impacting server performance.  
Highlighting latencies by result helps isolate problematic connection management cases.

**Labels:**  
`result`

---

## 14) nfs_idmapping_user_groups_total

The metric `idmapping__user_groups_total` is a histogram that measures the total number of groups associated with each user as cached or mapped in NFS-Ganesha.

**Explanation with example values:**  

```HELP idmapping__user_groups_total Total groups per user
TYPE idmapping__user_groups_total histogram
idmapping__user_groups_total_count 10
idmapping__user_groups_total_sum 25
idmapping__user_groups_total_bucket{le="0"} 1
idmapping__user_groups_total_bucket{le="1"} 3
idmapping__user_groups_total_bucket{le="2"} 7
idmapping__user_groups_total_bucket{le="5"} 9
idmapping__user_groups_total_bucket{le="10"} 10
```


**Components:**  
- `_count (10)`: Number of user group mappings observed — meaning 10 users’ group memberships were measured.  
- `_sum (25)`: Total number of group memberships summed over these 10 users. For example, 25 groups in total are mapped across all users.  
- `_bucket{le="X"}`: Cumulative count of how many users have ≤ X groups. For example:  
  - `le="0"` = 1 means 1 user has no groups.  
  - `le="1"` = 3 means 3 users have 1 or fewer groups (includes the 1 with zero).  
  - `le="2"` = 7 means 7 users have 2 or fewer groups.  
  - `le="5"` = 9 means 9 users have 5 or fewer groups.  
  - `le="10"` = 10 means all 10 users have 10 or fewer groups.

**Interpretation:** Most users belong to 1-5 groups, with some having none.  
Total group associations (25) suggest that on average, each user belongs to about 2.5 groups (sum/count).  
Helps understand group membership distribution for identity mapping and access control.

**Why it matters:**  
Group membership is critical for permission enforcement and policy decisions.  
Monitoring this metric helps detect unusual group assignments or identity mapping issues.  
Supports tuning and troubleshooting identity cache for performance.

**Labels:**  
None

---

## 15) nfs_idmapping_external_request_latency

The metric `idmapping__external_request_latency` is a histogram showing the latency (in milliseconds) of external requests performed by the NFS-Ganesha ID mapping module when resolving identity information—such as converting user IDs to user names—through external utilities like nfsidmap.

Example metrics: 

```
idmapping__external_request_latency_count{op="uid_to_uname",status="success",utility="nfsidmap"} 2
idmapping__external_request_latency_sum{op="uid_to_uname",status="success",utility="nfsidmap"} 0
idmapping__external_request_latency_bucket{op="uid_to_uname",status="success",utility="nfsidmap",le="10"} 2
idmapping__external_request_latency_bucket{op="uid_to_uname",status="success",utility="nfsidmap",le="20"} 2
idmapping__external_request_latency_bucket{op="uid_to_uname",status="success",utility="nfsidmap",le="40"} 2
idmapping__external_request_latency_bucket{op="uid_to_uname",status="success",utility="nfsidmap",le="80"} 2
``` 


Components:  
- `_count`: Number of external idmapping requests observed for this operation, status, and utility combination. Here, 2 requests to convert UID to username (op="uid_to_uname") using the nfsidmap utility succeeded.  
- `_sum`: Total latency (ms) for all these requests. Here, the sum is 0 ms, so both requests were extremely fast or rounded down to zero.  
- `_bucket{le="X"}`: Cumulative count of requests that completed in ≤X milliseconds.  
  For `le="10"`, value is 2—both requests completed in 10 ms or less.  
  The values for all larger buckets remain 2 because there were no slower requests.

Meaning:  
- This metric reflects how quickly the NFS-Ganesha server can resolve identity information using external services.  
- The labels allow analysis for specific operations (like UID-to-username lookups), by result (success/failure), and utility (e.g., nfsidmap).

Why it matters:  
- Slow or unreliable external lookups delay NFS operations dependent on identity resolution.  
- Monitoring latencies helps diagnose access issues, tune directory integrations, and optimize identity mapping.  
- This histogram is crucial for admins to detect slowdowns or bottlenecks in identity resolution.

Labels: `operation`, `status`, `utility`

---

## 16) nfs_idmapping_evicted_entries_cached_duration

This histogram tracks how long evicted identity cache entries (including negative lookups) were stored before eviction, measured in minutes.

- The `cache_entity` label shows the type of cache entry evicted, e.g., "NEGATIVE_USER" for failed user lookups cached.

Example metrics:  

```
idmapping__evicted_entries_cached_duration_count{cache_entity="NEGATIVE_USER"} 5
idmapping__evicted_entries_cached_duration_sum{cache_entity="NEGATIVE_USER"} 210
idmapping__evicted_entries_cached_duration_bucket{cache_entity="NEGATIVE_USER",le="10"} 1
idmapping__evicted_entries_cached_duration_bucket{cache_entity="NEGATIVE_USER",le="20"} 2
idmapping__evicted_entries_cached_duration_bucket{cache_entity="NEGATIVE_USER",le="40"} 3
idmapping__evicted_entries_cached_duration_bucket{cache_entity="NEGATIVE_USER",le="80"} 4
idmapping__evicted_entries_cached_duration_bucket{cache_entity="NEGATIVE_USER",le="160"} 5
idmapping__evicted_entries_cached_duration_bucket{cache_entity="NEGATIVE_USER",le="320"} 5
idmapping__evicted_entries_cached_duration_bucket{cache_entity="NEGATIVE_USER",le="640"} 5
```

Components:  
- `_count (5)`: 5 cache entries of type NEGATIVE_USER evicted.  
- `_sum (210)`: Total time those entries spent cached is 210 minutes (average ~42 mins).  
- `_bucket{le="X"}`: Count of evicted entries cached ≤ X minutes.

Interpretation:  
- Most entries evicted within 80 minutes, some last longer.  
- Reveals cache efficiency, eviction policy effectiveness, and tuning needs.

Why it matters:  
- Long-lived negative cache entries can block access if outdated, causing permission issues.  
- Monitoring guides eviction policy tuning and garbage collection.  
- Prevents oversized caches impacting memory and scalability.  
- Helps troubleshoot access anomalies and ensures timely removal of stale mappings.

Labels: `cache_entity`

