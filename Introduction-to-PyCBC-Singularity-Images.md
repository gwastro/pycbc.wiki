# Introduction to PyCBC Singularity Images

PyCBC provides a [base EL7 docker image](https://github.com/gwastro/docker-pycbc-base-el7) that contains a PyCBC development environment and the [files to set up the singularity image.](https://github.com/gwastro/docker-pycbc-base-el7/tree/master/.singularity.d) Currently this is built and published manually to the [pycbc-base-el7](https://hub.docker.com/r/pycbc/pycbc-base-el7/) repository on DockerHub.
     2. The [PyCBC a Docker image](https://github.com/gwastro/pycbc/blob/v1.13.0/Dockerfile) inherits from the base DockerHub image and the [pycbc-el7](https://hub.docker.com/r/pycbc/pycbc-el7/) Docker container is [built by travis](https://github.com/gwastro/pycbc/blob/v1.13.0/.travis.yml#L95) and then [pushed to DockerHub.](https://github.com/gwastro/pycbc/blob/v1.13.0/.travis.yml#L124) Images are tagged as with either a release version or `latest` for the current master.
     3. The script [cvmfs-singularity-sync](https://github.com/opensciencegrid/cvmfs-singularity-sync) is run by the OSG team and automatically turns new PyCBC Docker images into singularity images that are published in `/cvmfs/singularity.opensciencegrid.org/pycbc/`. For example: 
```
[dbrown@sugwg-osg ~]$ ls /cvmfs/singularity.opensciencegrid.org/pycbc/pycbc-el7\:v1.13.0/
bin  cvmfs  dev  etc  home  lib  lib64  media  mnt  opt  proc  pycbc  root  run  sbin  singularity  srv  sys  tmp  usr  var
```
     4. These images can be run interactively with the command: ```
[dbrown@sugwg-osg ~]$ singularity shell --home  /home/dbrown:/srv --pwd /srv --bind /cvmfs --contain --ipc --pid  /cvmfs/singularity.opensciencegrid.org/pycbc/pycbc-el7\:v1.13.0/
Singularity: Invoking an interactive shell within container...

PyCBC Singularity 93f31c70608b9e35668b70f5798a532b7280e11377371c960e1446d338c877:~>
```

[Example script to run in three environments](https://github.com/duncan-brown/1-ogc/tree/master/workflow) (Duncan)
