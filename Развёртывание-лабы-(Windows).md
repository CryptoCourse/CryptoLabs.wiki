### 1. **Установка Git**

https://gitforwindows.org/

### 2. **Установка dotnet**

https://dotnet.microsoft.com/en-us/download/dotnet/6.0

### 3. **Копипаста с гита, cборка и установка:**
```cmd
git clone https://github.com/CryptoCourse/CryptoLabs.git
cd CryptoLabs\src\
dotnet publish --configuration Debug
cd CryptoLabsService\bin\Debug\net6.0\publish
```

### 4. **Запуск:**
```cmd
CryptoLabsService.exe
```

Будет доступен только localhost адрес. Локальный порт будет указан в консоли.
```cmd
Now listening on: http://localhost:50412
```

### 5. **Хостинг в IIS** (опционально)
Для проброски портов см настойку IIS.
https://docs.microsoft.com/ru-ru/aspnet/core/host-and-deploy/iis/?view=aspnetcore-6.0