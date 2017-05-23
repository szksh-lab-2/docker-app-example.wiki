* docker <registry> <user> <image> <tag> <service> <env>
  * build -t <Image path>:<tag> <context dir>
  * push <Image path>:<tag>
  * images <Image path> <env>
  * rmi <Image path>:<tag>
  * run -ti --rm bash <Image path>:<tag>
* docker-compose
  * up
  * stop
  * rm
  * ps
  * logs
* gulp.watch <service>

```
docker -f <Dockerfile path>
```

default tag: latest
default service: basename $PWD