build container

```
./rebuild-server.sh
docker tag mlrmbo-webservice-testserver:$USER s876cnsm:5000/mlrmbo-webservice-testserver:$USER
docker push s876cnsm:5000/mlrmbo-webservice-testserver:$USER
```

run in foreground

```
docker run -it -p 5000:5000 --label user=$USER -c 2 --memory=8g --name=$USER-mlrmbo-webservice-testserver mlrmbo-webservice-testserver:$USER
```

run in background

```
docker run -d -p 5000:5000 --label user=$USER -c 1 --memory=8g --name=$USER-mlrmbo-webservice-testserver mlrmbo-webservice-testserver:$USER
```

find ip

```
docker inspect --format='{{range $p, $conf := .NetworkSettings.Ports}}{{$ipport := (index $conf 0)}}{{$ipport.HostIp}}:{{$ipport.HostPort}} {{end}}' $(docker ps --filter label=user=$USER --filter name=$USER-mlrmbo-webservice-testserver -q)
```

ssh config `~/.ssh/config`

```
Host sfbclust
        HostName gwkilab.cs.tu-dortmund.de
        User [[USERNAME]]
```

ssh tunnel (note: runs in foreground)

```
ssh -L 8746:129.217.31.62:8746 sfbclust
```

ssh tunnel in background

```
ssh -M -S mlrmbo-socket -fnNT -L 8746:129.217.31.62:8746 sfbclust 
ssh -S mlrmbo-socket -O check sfbclust
ssh -S mlrmbo-socket -O exit sfbclust
```
