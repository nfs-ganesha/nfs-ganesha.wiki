## QA Process
### Working group:

* **Hooshang Dadgari** hdadgari@panasas.com  from Panasas
   * FSALs responsible for testing: 
* **Philippe Deniel** philippe.deniel@cea.fr from CEA
   * FSALs responsible for testing: 
* **Jeremy Bongio** jbongio@linux.vnet.ibm.com from IBM
   * FSALs responsible for testing: GPFS, VFS

### Criteria


In order for a next release candidate to be acceptable the following tests must pass:
 1. cthon04 with nfsv3/4, udp/tcp, krb5/i/p   with the solaris client, linux knfs client, and dNFS client.
 2. pynfs nfs4.0 with less then 15 fails of 565 tests run.
 3. all Ganesha regression tests must pass on nfsv3/4.

The FSALs to be tested:
 * GPFS
 * VFS
 * LUSTRE
 * PROXY
 * CEPH
 * XFS
 * ZFS

### testing results


| Branch        | General health  | repos link | tests link |
| --------------------- | ---------:| ------:|------:|
| lieb/next        | rough       | [link](https://github.com/lieb/nfs-ganesha/tree/next) | [tests](https://github.com/nfs-ganesha/nfs-ganesha/wiki/next-test-results) |
| phdeniel/stable_1_5_x          |  good     |[link](https://github.com/phdeniel/nfs-ganesha/tree/stable_1_5_x) | [tests](https://github.com/nfs-ganesha/nfs-ganesha/wiki/stable15-test-results) |

## Ganesha configuration

[config](https://github.com/nfs-ganesha/nfs-ganesha/wiki/ganesha-config)

## Machine configuration

| name        | used by FSALs  | link to config |
| --------------------- | ---------:| ------:|
| rhel63        | GPFS,       |  [config](https://github.com/nfs-ganesha/nfs-ganesha/wiki/rhel63-config) |
| BSD        |   | [config](https://github.com/nfs-ganesha/nfs-ganesha/wiki/bsd-config)  |
| Solaris        |   | [config](https://github.com/nfs-ganesha/nfs-ganesha/wiki/solaris-config)  |
|         |   |   |

kickstart scripts, rhel6, bsd, solaris, etc.   packages and version

## How to run specific tests

### Running NFS-Ganesha regression tests
```no-highlight
# mount an export from ganesha
mount -t nfs .....
git clone git://github.com/lieb/nfs-ganesha.git
cd nfs-ganesha
git checkout -b remotes/origin/next
cd share/non_regression_tests/thomasthon
./runtests.sg <dir in mount point>
```

### Running cthon04 (nfsv3/4 with root/nonroot)

```no-highlight
git clone http://fedorapeople.org/gitrepos/steved/public_git/cthon04.git
cd cthon04
sudo ./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --noudp
./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --noudp
sudo ./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --noudp
./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --noudp
```

### Running cthon04 with kerberos (will test krb5/krb5i/krb5p with nfsv3/4 and root/nonroot)
```no-highlight
sudo ./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --onlykrb5 --noudp
./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --onlykrb5 --noudp
sudo ./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --onlykrb5 --noudp
./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --onlykrb5 --noudp
```
### Running cthon04 with solaris
```no-highlight
# TODO: update this with a new github repos with the config in place for solaris ... I just haven't pushed it to github yet.
git clone http://fedorapeople.org/gitrepos/steved/public_git/cthon04.git cthon04_solaris
cd cthon04_solaris
sudo ./runcthon --server $SERVER --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --noudp
./runcthon --server $SERVER --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --noudp
sudo ./runcthon --server $SERVER --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --noudp
./runcthon --server $SERVER --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --noudp
```

### Running pynfs
```no-highlight
git clone git://git.linux-nfs.org/projects/bfields/pynfs.git
cd pynfs
yes | python setup.py build
cd nfs4.0
sudo python testserver.py $SERVER:$HOSTFS --maketree all &> /tmp/pynfs4.0/root-results
# in the future ganesha/src/scripts/test_pynfs will have a script to run that chooses which tests to run.
```

### Running Oracle 11g dNFS tests
```no-highlight
  
```