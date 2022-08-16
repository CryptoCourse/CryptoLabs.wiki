

```ps
docker build -t crypto_labs_image -f Dockerfile .
```


```
docker create --name crypto_labs --interactive crypto_labs_image
```

```
docker start crypto_labs 
```




=======================
```
docker exec -it <container name> /bin/bash 
```