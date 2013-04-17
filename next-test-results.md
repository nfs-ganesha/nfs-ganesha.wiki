https://github.com/nfs-ganesha/nfs-ganesha/tree/next

## Sigmund test results
clients: centos5 32 bit, centos6.4 64 bit

| FSAL        | OS Config | Pass    | Fail  | date |
| ----------- |--------:|------:| -----:| ---------------------:|
| GPFS (ibm)  | rhel63 | ?           | ?  |   |
| VFS (ibm)   |  |           |       |   |
| VFS (panas) |  |           |       |   |
| 9P (CEA)    |  |            |       |   |
| XFS (panas) |  |            |       |   |
| PNFS (panas)|  |            |       |   |
| LUSTRE (CEA)|  |            |       |   |

## Regression test results

| FSAL        | OS Config | Pass    | Fail  | Top sha1 |
| ----------- |--------:|------:| -----:| ---------------------:|
| GPFS (ibm)  | rhel63 | ?           | ?  |  16fdac9d23f3317a6 |
| VFS (ibm)   |  |           |       |  16fdac9d23f3317a6 |
| VFS (panas) |  |           |       |  16fdac9d23f3317a6 |
| 9P (CEA)    |  |            |       |  16fdac9d23f3317a6 |
| XFS (panas) |  |            |       |  16fdac9d23f3317a6 |
| PNFS (panas)|  |            |       |  16fdac9d23f3317a6 |
| LUSTRE (CEA)|  |            |       |  16fdac9d23f3317a6 |

## cthon04 NFSv3 test results

| FSAL        |OS Config | NFSv3 Pass    |NFSv3 Fail  | NFSv4 Pass  | NFSv4 Fail | Top sha1 |
| ----------- |--------:|-------------:| -----:| -----:| -------:| ---------:| ---------------------:|
| GPFS        | rhel63| b,g,s           | l   | b,g,s    | l       | 16fdac9d23f3317a6 |
| VFS         |  |            |       |       |         | 16fdac9d23f3317a6 |
| PROXY       |  |            |       |       |         | 16fdac9d23f3317a6 |
| XFS         |  |            |       |       |         | 16fdac9d23f3317a6 |
| CEPH        |   |           |       |       |         | 16fdac9d23f3317a6 |
| LUSTRE      |   |           |       |       |         | 16fdac9d23f3317a6 |

## Pynfs test results

| FSAL        | OS Config |Asked (of 643)| Pass  | Fail  | Skipped | Top sha1 |
| ----------- |--------:|-------------:| -----:| -----:| -------:| ---------------------:|
| GPFS        | rhel63 | 565           | 492   | 63    | 8       | 16fdac9d23f3317a6 |
| VFS         |  | 565           |       |       |         | 16fdac9d23f3317a6 |
| PROXY       |  | 565           |       |       |         | 16fdac9d23f3317a6 |
| XFS         |  | 565           |       |       |         | 16fdac9d23f3317a6 |
| CEPH        |  | 565           |       |       |         | 16fdac9d23f3317a6 |
| LUSTRE      |   |565           |       |       |         | 16fdac9d23f3317a6 |

## dNFS test results

| FSAL        |OS Config | Pass    | Top sha1 |
| ----------- |--------:|------:| ---------------------:|
| GPFS        |rhel63  | ?           | 16fdac9d23f3317a6 |
| VFS         |  |            | 16fdac9d23f3317a6 |
| PROXY       |  |            | 16fdac9d23f3317a6 |
| XFS         |  |            | 16fdac9d23f3317a6 |
| CEPH        |   |           | 16fdac9d23f3317a6 |
| LUSTRE      |   |           | 16fdac9d23f3317a6 |