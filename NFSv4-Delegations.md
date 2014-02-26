One of the major features of NFSv4.0 is its ability to delegate file operations to the accessing client. The
intent of this document is to describe the extensions necessary to the Ganesha community code base to
support READ and WRITE delegations. This will allow compliant NFSv4.0 clients the ability to cache data
and metadata modifications without having to constantly contact the server. 
The Delegation feature is described in full by [RFC3530bis](http://tools.ietf.org/html/draft-ietf-nfsv4-rfc3530bis-31)