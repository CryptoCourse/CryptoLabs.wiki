Сборка образа

```
docker build -t crypto_labs_image -f Dockerfile .
```

Создание контейнера
```
docker create -p 8080:8080 --name crypto_labs --interactive crypto_labs_image
```

Запуск контейнера
```
docker start crypto_labs 
```

Получение адреса контейнера
```
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' crypto_labs
```

=======================

bash в контейнер (для отладки)
```
docker exec -it crypto_labs /bin/bash 
```

Логи контейнера (для отладки)
```
docker logs crypto_labs
```