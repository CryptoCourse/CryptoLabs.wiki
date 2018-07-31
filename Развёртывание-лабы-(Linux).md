Было решено использовать Linux Mint + self host для разворачивания стенда.

Linux Mint Cin 19. 

https://www.linuxmint.com/edition.php?id=254

### **1. Установка Git**

```sh
sudo apt install git
```

### **2. Установка .net core**
```sh
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-bionic-prod bionic main" > /etc/apt/sources.list.d/dotnetdev.list'
```

```sh
sudo apt-get install apt-transport-https
sudo apt-get update
sudo apt-get install dotnet-sdk-2.1.105
```

### **3. Копипаста с гита, cборка и установка:**
```sh
git clone https://github.com/CryptoCourse/CryptoLabs.git
cd ./CryptoLabs/src/
dotnet publish --configuration Release
cd ./CryptoLabsService/bin/Release/netcoreapp2.0/
```

### **4. Запуск:**
```sh
dotnet CryptoLabsService.dll
```

### Ссылки:

https://docs.microsoft.com/ru-ru/dotnet/core/linux-prerequisites?tabs=netcore2x

https://docs.microsoft.com/ru-ru/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-2.1&tabs=aspnetcore2x