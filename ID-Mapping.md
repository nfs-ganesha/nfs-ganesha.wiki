With NFSv4, ID Mapping must be considered.

Without any special consideration, NFSv4 represents users and groups in string from (user@domain) in attributes. This includes the attributes set by SETATTR or OPEN/CREATE and those fetched by GETATTR and READDIR. Without a proper idmap config set up on the NFS client and NFS server, these attributes will not be correctly used which may result, on the client side, displaying owners and groups for files as "nobody" or "nfsnobody" or similar unhelpful names. Usually files will have the correct owner on the server if AUTHSYS is being used because OPEN/CREATE usually does not provide an owner, in which case the owner will be based on the credentials provided in the RPC request.

Using Kerberos complicates the matter because the credentials are a kerberos ticket not a uid/gid. In this case, some kind of name resolution is used to produce a uid/gid credential from the Kerberos ticket.

One problem with not using ID Mapping is if the client and server have different identity name spaces. User "fred" might be uid 1000 on the server and uid 500 on the client. This will result in confusion.

Issues related to owner and group identities are almost always a result of incorrect ID Mapping configuration.

= CONFIGURING ID MAPPING =

The best way to use NFSv4 on Ganesha is to properly configure nfsidmap. For this, see:

* man nfsidmap
* NFSV4 { IdmapConf } config variable for Ganesha
* See the DIRECTORY_SERVICES config block for Ganesha

= DISABLING ID MAPPING =

An alternate method that allows Ganesha to operate without ID Mapping for NFSv4 is:

* set NFSV4 { Only_Numeric_Owners = true; } in the Ganesha config
* leave NFSV4 { Allow_Numeric_Owners } unset or set it to true (it defaults to true)
* On each client, override sending owner attributes with "echo Y > /sys/module/nfs/parameters/nfs4_disable_idmapping"

This will make NFSv4 work much like NFSv3 used to work though if you look at a tcpdump you will see owner and group attributes using strings, but the strings will be a number (uid or gid) instead of "user@domain".

