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

убеждаемся, что запустились на 5000 порту:

![](https://raw.githubusercontent.com/wiki/CryptoCourse/CryptoLabs/img/dotnetStart.PNG)

### 4. Провеем работу службы
curl -i -H "Accept: application/json" -H "Content-Type: application/json" http://{ip}/api/

### 5. Выполняем лабу
Стучимся на http://{ip}/api/

см. [докуметацию на API](https://github.com/CryptoCourse/CryptoLabs/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-API).