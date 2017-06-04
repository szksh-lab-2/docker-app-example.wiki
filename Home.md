* docker registry user image tag service env
  * build -t Image path:tag context dir
  * push Image path:tag
  * images Image path env
  * rmi Image path:tag
  * run -ti --rm bash Image path:tag
* docker-compose
  * up
  * stop
  * rm
  * ps
  * logs
* gulp.watch service

```
docker -f Dockerfile path
```

default tag: latest
default service: basename $PWD

## docker コマンドを実行する場所

```
scheduler/
worker/
dev/
  docker-compose.yml
  env_file
prod/
fabric/
  fabfile
```

本番

```
docker-compose.yml
env_file/
```

---

* ローカルで動かしてみる: run, stop
* テスト: tst
* ipython: dipy
* ipdb
* リリース準備: release
  * イメージのビルド・タグ付け

## release

```
$ npm run release
$ git push upstream master --follow-tags
$ build
$ push
```

## deploy

```
$ git checkout
$ cd fabric
$ fab deploy
```