(ЭТО ДЕЛАТЬ НЕ НУЖНО ДЛЯ ВЫПОЛНЕНИЯ ЛАБЫ. ТО ЧТО НУЖНО [ТУТ](https://github.com/CryptoCourse/CryptoLabs/wiki/%D0%97%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D0%BB%D0%B0%D0%B1%D1%8B-(Linux)))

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

### **3. Установка nginx для переброски портов:**
```sh
sudo -s
nginx=stable # use nginx=development for latest development version
add-apt-repository ppa:nginx/$nginx
apt-get update
apt-get install nginx

sudo service nginx start

```
В браузере должна открыться стартовая страница Nginx по умолчанию. Целевая страница доступна по адресу 
```
http://<server_IP_address>/index.nginx-debian.html
```

Чтобы настроить Nginx как обратный прокси-сервер для перенаправления запросов в наше приложение ASP.NET Core, измените файл /etc/nginx/sites-available/default. Откройте этот файл в текстовом редакторе и замените его содержимое на следующий код.

```
server {
    listen        80;
    server_name   example.com *.example.com;
    location / {
        proxy_pass         http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection keep-alive;
        proxy_set_header   Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

Установив конфигурацию Nginx, выполните команду 

```sh
sudo nginx -t 
```

чтобы проверить синтаксис файлов конфигурации. Если проверка файла конфигурации прошла успешно, заставьте Nginx принять изменения, выполнив команду 

```sh
sudo nginx -s reload
```

### **4. Копипаста с гита, cборка и установка:**
```sh
git clone https://github.com/CryptoCourse/CryptoLabs.git
cd ./CryptoLabs/src/
dotnet publish --configuration Release
cd ./CryptoLabsService/bin/Release/netcoreapp2.0/
```

### **5. Запуск:**
```sh
dotnet CryptoLabsService.dll
```

### Ссылки:

https://docs.microsoft.com/ru-ru/dotnet/core/linux-prerequisites?tabs=netcore2x

https://docs.microsoft.com/ru-ru/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-2.1&tabs=aspnetcore2x

Проброска портов в коде:

https://github.com/aspnet/KestrelHttpServer/issues/639