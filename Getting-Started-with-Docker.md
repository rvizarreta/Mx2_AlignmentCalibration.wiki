Docker is a platform that uses container technology to package applications and their dependencies into portable, self-sufficient units. These containers can run consistently across different environments, streamlining the development and deployment process. Docker provides tools for creating and managing containers, with key components like Docker images (templates for containers), Docker Hub (a registry for sharing images), and Docker Compose (for defining multi-container applications). Docker promotes portability, isolation, and collaboration, making it easier for developers and DevOps teams to build, share, and run applications efficiently.

To install docker on the GPVM, we follow a similar process than for [Grafana](https://github.com/rvizarreta/2x2_SlowControlsDisplay/wiki/Getting-Started-with-Grafana) or [InfluxDB](https://github.com/rvizarreta/2x2_SlowControlsDisplay/wiki/Influx-DB). However, you might be in the situation where the Docker version is not up to date or it is old enough to not being usable or secure. To avoid this, let's do a fresh installation.

First, let's uninstall all docker instances present on the GPVM, notice that you must be a root user. If you have root authorization, then just do `ksu` to get root privileges. Uninstall any such older versions before attempting to install a new version, along with associated dependencies:

```bash
yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
```

To install Docker we will use an .rpm package. You need to download a new file each time you want to upgrade Docker Engine.

* First, download the desire docker-ce version following this link: https://download.docker.com/linux/centos/7/x86_64/stable/Packages/
* Now, place that file on the GPVM. If you don't know how to do it just follow this [link](https://github.com/rvizarreta/Mx2_AlignmentCalibration/wiki/Terminal-Pro-Tips).

Now that we have the .rpm in place, install Docker Engine by:

```bash
sudo yum install /path/to/package.rpm
```
Now Docker is installed but not started. To start just run:

```bash
systemctl start docker
```

You can also verify that Docker is running by:
```bash
docker run hello-world
```
You have now successfully installed and started Docker Engine.
