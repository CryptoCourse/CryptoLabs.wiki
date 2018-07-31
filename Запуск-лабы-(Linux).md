### 1. Узнаём ip адрес машины:
```sh
ifconfig
```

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

### 4. Провеем работу службы
curl -i -H "Accept: application/json" -H "Content-Type: application/json" http://{ip}/api/

### 5. Выполняем лабу
Стучимся на http://{ip}/api/
см. докуметацию на API.