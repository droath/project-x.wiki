Are you encountering odd behavior? Here are some Docker specific commands to help diagnose the problem.

* `docker-ps` : list all running containers.
   * If you see something you don't expect you can remove it with `docker rm name-of-container -f`
* `docker ps -a`: list all containers (both running and halted)
   * If you see something you don't expect you can remove it with `docker rm name-of-container`
* `docker volume ls`: list all volumes on your localhost (where mysql data is stored)
   * If you see something you don't expect you can remove it with `docker volume rm name-of-container`