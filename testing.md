=== Running NFS-Ganesha regression tests: ===


=== Running cthon04 (nfsv3/4 with root/nonroot): ===
git clone http://fedorapeople.org/gitrepos/steved/public_git/cthon04.git
cd cthon04
sudo ./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --noudp
./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --noudp
sudo ./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --noudp
./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --noudp

=== Running cthon04 with kerberos (will test krb5/krb5i/krb5p with nfsv3/4 and root/nonroot): ===
sudo ./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --onlykrb5 --noudp
./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --onlykrb5 --noudp
sudo ./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --onlykrb5 --noudp
./runcthon --server ${SERVER} --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --onlykrb5 --noudp

=== Running cthon04 with solaris: ===
git clone http://fedorapeople.org/gitrepos/steved/public_git/cthon04.git cthon04_solaris
cd cthon04_solaris
sudo ./runcthon --server $SERVER --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --noudp
./runcthon --server $SERVER --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv3 --noudp
sudo ./runcthon --server $SERVER --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --noudp
./runcthon --server $SERVER --serverdir $HOSTFS/hudson/root/$NODE_NAME --onlyv4 --noudp

=== Running pynfs: ===
git clone git://git.linux-nfs.org/projects/bfields/pynfs.git
cd pynfs
yes | python setup.py build
cd nfs4.0
sudo python testserver.py $SERVER:$HOSTFS --maketree all &> /tmp/pynfs4.0/root-results

=== Running Oracle 11g dNFS tests: ===
