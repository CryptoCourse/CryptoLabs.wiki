### 1. Узнаём ip адрес машины:
```sh
ifconfig
```

![](https://raw.githubusercontent.com/wiki/CryptoCourse/CryptoLabs/img/ifconfig.PNG)

### 2. Обнвляем репозиторий

```sh
cd ./git/CryptoLabs/
git fetch
git pull
```

### 3. Перестраиваем решение

```sh
cd ./src/
dotnet publish --configuration Release
```

### 4. Запускаем лабу

```sh
cd ./CryptoLabsService/bin/Release/netcoreapp2.0
dotnet ./CryptoLabsService.dll
```
Не забываем посмотреть на каком порту запущена лаба:

![](https://raw.githubusercontent.com/wiki/CryptoCourse/CryptoLabs/img/dotnetStart.PNG)

### 4. Провеем работу службы
curl -i -H "Accept: application/json" -H "Content-Type: application/json" http://{ip}:{port}/api/

### 5. Выполняем лабу
Стучимся на http://{ip}:{port}/api/

NB. Если стучитесь на машину из вне если не работает адресс выше попробуйте убрать явное указание порта:
http://{ip}/api/

см. докуметацию на API.