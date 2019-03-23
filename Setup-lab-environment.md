There are two ways of setting up lab environment.

## Using vmware image

The first and the easiest one is to download and install [VMware Workstation Player](https://www.vmware.com/ru/products/workstation-player/workstation-player-evaluation.html) and run [vmware image](https://drive.google.com/open?id=1KMajrxhcYQJ-GFFHMvr9WWS9-49gOC43). Admin password is 123456.

After that follow the steps below:

### 1. Get machine ip address:
```sh
ifconfig
```

![](https://raw.githubusercontent.com/wiki/CryptoCourse/CryptoLabs/img/ifconfig.PNG)

### 2. Pull repository

```sh
cd ./git/CryptoLabs/
git fetch
git pull
```

### 3. Build lab environment

```sh
cd ./src/
dotnet publish --configuration Release
```

### 4. Start lab server

```sh
cd ./CryptoLabsService/bin/Release/netcoreapp2.0
dotnet ./CryptoLabsService.dll
```

Make sure server is running on port 5000:

![](https://raw.githubusercontent.com/wiki/CryptoCourse/CryptoLabs/img/dotnetStart.PNG)

### 4. Test server
```sh
curl -i -H "Accept: application/json" -H "Content-Type: application/json" http://{ip}/api/
```

## Using self hosted service
If you have locally installed [dotnet core 2.1](https://dotnet.microsoft.com/download/dotnet-core/2.1) you can run lab environment as local self hosted server.

### 1. Download the repository:

```cmd
git clone https://github.com/CryptoCourse/CryptoLabs.git
cd CryptoLabs\src\
dotnet publish --configuration Release
cd CryptoLabsService\bin\Release\netcoreapp2.0\
```

### 2. Run self hosted service

```sh
dotnet CryptoLabsService.dll
```