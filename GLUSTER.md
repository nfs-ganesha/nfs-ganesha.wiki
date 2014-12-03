== Exporting GlusterFs volumes via Ganesha ==

The FSAL_GLUSTER allows you to export GlusterFS volumes with NFS-Ganesha. Its relies on libgfapi user-space library to request data stored in GlusterFS volume. This library is distributed along with both NFS-Ganesha & Gluster. 
Before using this feature make sure that GlusterFS volumes are created and ready to be exported. Refer to the below document to setup and create glusterfs volumes.
http://www.gluster.org/community/documentation/index.php/QuickStart

=== Compiling NFS-GANESHA with the FSAL_GLUSTER ===
If using cmake,
<pre>
 mkdir build
 cmake ../path/to/nfs-ganesha/src -DUSE_FSAL_GLUSTER=ON
 make
 make install
</pre>

=== Configuring the specific stuff for FSAL_GLUSTER ===
To configure NFS-Ganesha to export GlusterFS volume, below are the minimal set of options required to be set in the configuration file.

