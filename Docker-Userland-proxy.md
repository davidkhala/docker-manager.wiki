[Docker Userland proxy is not any good](https://github.com/moby/moby/issues/14856)
    - [heavy CPU resource waste](https://franckpachot.medium.com/high-cpu-usage-in-docker-proxy-with-chatty-database-application-disable-userland-proxy-415ffa064955)
    - Use case1: When a container connected to another Docker network tries to reach the service (Docker is blocking direct communication between Docker networks);
    - Use case2： When a local process tries to reach the service through loopback interface.
