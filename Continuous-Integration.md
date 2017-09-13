There are several continuous integration platforms that do some degree of testing of nfs-ganesha.

Many of these tests are run on every gerrithub patch submission, others run under different circumstances which will be noted for each test case (otherwise assume the test is run on each patch submission).

# CEA #

Insert a general description here of the configurations and tests run

## Insert specifics of one suite that presents one comment stream and Verify vote to gerrithub ##

{please document how to re-trigger tests}

# Centos CI #

Insert a general description here of the configurations and tests run

## Insert specifics of one suite that presents one comment stream and Verify vote to gerrithub ##

{please document how to re-trigger tests}

## Insert specifics of another suite that presents one comment stream and Verify vote to gerrithub ##

{please document how to re-trigger tests}

# Ceph CI #

NFS-Ganesha is built with the Ceph and RGw FSALS on Ceph's on Ceph's CI infrastructure at https://shaman.ceph.com/builds/nfs-ganesha/. These packages are built every 12 hours and are built using the latest versions of Ceph's `master` branch and NFS-Ganesha's `next` branch. Custom packages of any version of Ceph and NFS-Ganesha can be built upon request. These packages will be consumed by teuthology running a NFS-Ganesha suite for Cephfs and RGW.

There are also stable NFS-Ganesha (starting with 2.5) packages with the RGW and Ceph FSAL's for versions of Ceph (starting with Luminous) here: http://download.ceph.com/nfs-ganesha/.

For more information on the Ceph CI reach out to Ali Maredia at amaredia@redhat.com.