One of the major features of NFSv4.0 is its ability to delegate file operations to the accessing client. The
intent of this document is to describe the extensions necessary to the Ganesha community code base to
support READ and WRITE delegations. This will allow compliant NFSv4.0 clients the ability to cache data
and metadata modifications without having to constantly contact the server. 
The Delegation feature is described in full by [RFC3530bis](http://tools.ietf.org/html/draft-ietf-nfsv4-rfc3530bis-31)

As detailed in [RFC3530bis](http://tools.ietf.org/html/draft-ietf-nfsv4-rfc3530bis-31), file delegations are an optional feature of the protocol. An NFS server can
choose to implement the feature or not; however, doing so, will allow compliant NFSv4.0 clients to
leverage delegations for aggressive caching of file data and/or metadata.
There are two flavors of file delegations: READ and WRITE:

1. For READ delegations, the server gives the client the assurance that no other client will have the
ability to write to the file for the duration of the delegation.
2. For WRITE delegations, the server gives the client the assurance that no other client has read or
write access to the file.

Delegations can be recalled by the server upon detection of conflicting access to the delegated file by
another client or due to other restrictions, such as lack of server resources. In order for the server to be
able to grant delegations, a callback path MUST exist between the server and client, such that the server
can have a method of recalling a delegated file. If this callback path cannot be established,
delegations cannot be granted. The specification suggests that a callback path be established and
tested with a CB_NULL operation, so it can be known early on whether delegations will be enabled or not.
Therefore, upon the receipt of a CB_RECALL, a client MUST either give up the (READ) delegation or start
pushing the cached content of a (WRITE) delegation, as soon as possible. The client is expected to
finalize the recalled delegation transaction by issuing a DELEGRETURN.

Delegations can also be revoked if the server has CB_RECALL'ed a delegated file, but the client either
fails to push its cached data in a timely fashion, a network partition between the client and server exists,
or the client simply ignores the CB_RECALL from the server. For READ delegations, this may not pose a
major issue, as the only guarantee the client had was that no other client would have the ability to write to
a READ delegated file. However, revocation of a WRITE delegated file can result in some or all of the
client cached data to be invalidated. Therefore, the client MUST start pushing any cached or modified
data/metadata quickly to the server, upon receipt of a CB_RECALL; failure to do so, risks the client cached
content to be invalidated and the delegation revoked. The server should also be more lenient as to how
much time (in lease periods) it may grant a client that is seen to be diligently pushing cached data back to
the server, before a revocation is performed.

Delegation of file operations to the client is expected to yield a performance improvement as the client
doesn't have to go over-the-wire (otw) for each operation it performs on the file. However, it should be
noted that these expected performance improvements are closely tied to the type of workloads being
exercised. Workloads that allow a client to exclusively access or modify a delegated file for extended
periods of time are likely to benefit the most by delegations. In contrast, workloads that allow multiple
clients to simultaneously access the same file will more than likely experience a degradation in
performance by the delegation overhead cycle (ie. File opened, delegation granted, conflicting access
detected, delegation recalled, etc).

In summary...
* File delegations will only be granted if the callback channel is operational. That is, the Ganesha
server will NOT grant any delegations if it has no reliable way to recall said delegation; this is
especially crucial when a WRITE delegation has been granted to a client that may have substantial
data cached locally, that needs to be pushed to the server's stable storage.

* As per [RFC3530bis](http://tools.ietf.org/html/draft-ietf-nfsv4-rfc3530bis-31), any client that does not respond to a CB_RECALL w/in the lease period, risks
the delegation for the file being revoked by the server. However, if in response to the CB_RECALL,
the client starts flushing cached data (assuming large amounts of data), the server can be more
lenient as to much time (measured in lease periods) it may grant the client and to be able to finish
and issue DELEGRETURN.

