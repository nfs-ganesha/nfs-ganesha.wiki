# Origin of stacked FSAL

A company started to develop an application using NFS Ganesha but they wanted to avoid/eliminate NFS Ganesha metadata caching. While an NFS Ganesha developer (Daniel) was exploring how this could be done, he realized that the cache_inode API was extremely similar to the FSAL API and it could be fairly easily transformed to the same API. He decided to convert NFS Ganesha cache_inode code into a stackable FSAL (MDCACHE). Then the company (or other FSAL implementors) could use or exclude the NFS Ganesha metadata cache processing (MDCACHE FSAL).

Note: The plan above is not fully implemented. Read the MDCACHE section below for additional details.

The first stacked FSALs were:

1. NULL
2. MDCACHE


# NULL FSAL
NULL does nothing by itself, hence it's name.  It just stacks over a FSAL and passes all operations directly through.  It has two purposes:
1. To provide an example of a stackable FSAL that can be used as a basis for future work
2. To provide the ability to test FSAL stacking in Ganesha.

It's configured like any other FSAL, and the only bit of config it supports (the FSAL it's stacking over) is listed in config_samples/config.txt.


# MDCACHE FSAL
MDCACHE is an entirely different beast.  Ganesha has always had an inode/metadata caching layer in it.  It was historically called cache_inode, and lived in it's own directory, with it's own APIs. Protocol layer code called cache_inode_*, which in turn called into the FSALs via the FSAL API using exports and handles.

The result is FSAL_MDCACHE, which is a stackable FSAL that provides 2 features for other FSALS:
1. The handle cache.  The SAL depends on handles living in memory with the same pointer value for the lifetime of it's refcount.  MDCACHE provides a LRU-based cache of handles, so that the pointers are stable.
2. Metadata cache.  The two parts of it are the dentry cache, speeding up lookups, and the inode metadata cache, allowing faster metadata lookups, particularly for things like owner and mode that are used multiple times per op.

At this time, there are no NFS Ganesha FSALs that are uncached. MDCACHE auto-stacks at the top of any stack of FSALs.  If a FSAL wants to be uncached, this would need to be changed, and that FSAL would need to provide it's own handle cache.

For config compatibility, MDCACHE is still configured via the CACHE_INODE section in the config file.
