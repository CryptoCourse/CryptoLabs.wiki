Данный документ - только информационный, конкретику - см в описании каждой лабы.

API всех лаб (как правило) представляет собой REST API со следующим инетерфейсом:

## `GET <host>/api/<controller>`

Выполняет загрузку данных для обработки и возвращает результат. 
Проврека работоспособности контроллера. Возращает `operating`.

| Парметр| Описание| 
| --- | --- 
| `<host>` | имя хоста веб службы
| `<controller>` | имя контроллера текущей лабы

## `POST <host>/api/<controller>/<userId>/<challengeId>`

Выполняет загрузку данных для обработки и возвращает результат. 

Используется системная энтропия. Результат случайный. Метод используется при сдаче лабы.

| Парметр| Описание| 
| --- | --- 
| `<host>` | имя хоста веб службы
| `<controller>` | имя контроллера текущей лабы
| `<userId>` | идентификатор студента
| `<challengeId>` | идентификатор задания

## `POST <host>/api/<controller>/<userId>/<challengeId>/noentropy`

Выполняет загрузку данных для обработки и возвращает результат. 

Энтропия не используется, результат детерминирован. Метод используется для тестирования.

| Парметр| Описание| 
| --- | --- 
| `<host>` | имя хоста веб службы
| `<controller>` | имя контроллера текущей лабы
| `<userId>` | идентификатор студента
| `<challengeId>` | идентификатор задания

## `GET <host>/api/<controller>/<userId>/<challengeId>/verify`

Возаращает правильеный ответ на на задание с указанным идентификатором при отсутсвии энтропии. 

| Парметр| Описание| 
| --- | --- 
| `<host>` | имя хоста веб службы
| `<controller>` | имя контроллера текущей лабы
| `<userId>` | идентификатор студента
| `<challengeId>` | идентификатор задания


Пример составления тестового post запроса на python

```python
import json
import requests

r = requests.post("http://192.168.130.133/api/values", data=json.dumps("HereIsSomeStringData"), headers = {'Content-Type': 'application/json'})
print(r.status_code, r.reason)
print(r.text)
```

Пример post запроса
```
POST http://192.168.130.133/api/values HTTP/1.1
Connection: Keep-Alive
Content-Type: application/json; charset=utf-8
Content-Length: 22
Host: 192.168.130.133

"HereIsSomeStringData"
```
