**Установка Git**

https://gitforwindows.org/

**Установка dotnet**

https://dotnet.microsoft.com/en-us/download/dotnet/6.0

**Копипаста с гита, cборка и установка:**
```cmd
git clone https://github.com/CryptoCourse/CryptoLabs.git
cd CryptoLabs\src\
dotnet publish --configuration Debug
cd CryptoLabsService\bin\Debug\net6.0\publish
```

**Запуск:**
```cmd
CryptoLabsService.exe
```

Будет доступен только localhost адрес. Локальный порт будет указан в консоли.
```cmd
Now listening on: http://localhost:50412
```

Для проброски портов см настойку IIS.
https://docs.microsoft.com/ru-ru/aspnet/core/host-and-deploy/iis/?view=aspnetcore-6.0