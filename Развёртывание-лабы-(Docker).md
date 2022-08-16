

```ps
docker build -t crypto_labs_image -f Dockerfile .
```


```
docker create --name crypto_labs --interactive crypto_labs_image
```

```
docker start crypto_labs 
```

Get ip for container
```
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' crypto_labs
```




=======================
```
docker exec -it <container name> /bin/bash 
```