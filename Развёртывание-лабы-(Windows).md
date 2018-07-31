**Установка Git**

https://gitforwindows.org/

**Установка dotnet**

https://www.microsoft.com/net/download/thank-you/dotnet-sdk-2.1.302-windows-x64-installer

**Копипаста с гита, cборка и установка:**
```cmd
git clone https://github.com/CryptoCourse/CryptoLabs.git
cd CryptoLabs\src\
dotnet publish --configuration Release
cd CryptoLabsService\bin\Release\netcoreapp2.0\
```

**Запуск:**
```sh
dotnet CryptoLabsService.dll
```

Будет доступен только localhost адрес, для проброски портов см настойку IIS.
https://docs.microsoft.com/ru-ru/aspnet/core/host-and-deploy/iis/?view=aspnetcore-2.1&tabs=aspnetcore2x