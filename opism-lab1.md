<!--
Бланк звіту до лабораторної роботи «DNS».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Коментарі такого вигляду в GitHub не відображаються; видаляти їх не обов'язково.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота. DNS

| Поле | Значення |
|---|---|
| ПІБ | Білоусов Микола Вікторович |
| Група | І.П.З. - 2.0.1 |
| Ідентифікатор (`sNN`) | s02 |
| Дата виконання | 11.12.2026 |
| Середовище | GitHub Codespaces |
| Версія `dig` | DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu |

## Параметри варіанта

<!-- Переписати з картки stand/cards/sNN.md. -->

| Параметр | Значення |
|---|---|
| `$TTL`, с | 120 с |
| TTL запису SOA, с | 90 с |
| Поле `minimum` SOA, с | 60 с |
| Псевдонім (CNAME на `www`) | A |
| Другий хост і його TTL, с | 120 с |
| Пріоритет MX | пріоритет 35, `mail` |
| Токен TXT | "lab-token=2983eb1d" |
| Ім'я для завдання 5 | new-brdjj.s02.lab |

## Завдання 1. Складові URI

### 1.1. Розбір

<!-- Відсутню складову позначати «—». Порт за замовчуванням записувати з позначкою «(за замовч.)». -->

| № | scheme | userinfo | host | port | path | query | fragment |
|---|---|---|---|---|---|---|---|
| 1 | http | - | www.s02.lab | 80 | /users/orders/ | from=60&id=asc# | comments |
| 2 | http | - | wiki.s02.lab | 80 | /orders/ | from=%D0%BA%D0%B8%D1%97%D0%B2 | - |
| 3 | http | user:pass | preview.s02.lab | 80 | /users | - | results |
| 4 | https | - | s02.lab | 8443 | /users/../orders | - | - |
| 5 | malito | - | admin@s02.lab | - | - | subject=users | - |

| № | Ім'я, що запитується в DNS | Заголовок `Host` | Ціль запиту (request target) |
|---|---|---|---|
| 1 | www.s02.lab | www.s02.lab | /users/orders?from=60&id=asc#comments |
| 2 | wiki.s02.lab | wiki.s02.lab:80 | /orders/?from=%D0%BA%D0%B8%D1%97%D0%B2 |
| 3 | preview.s02.lab | preview.s02.lab | /users#results |
| 4 | www.s02.lab | www.s02.lab:8443 | /users/../orders |
| 5 | - | - | - |

Декодоване значення параметра URI 2:
?from=%D0%BA%D0%B8%D1%97%D0%B2 = «київ» в UTF-8. Застосовується до шляху, параметрів, фрагмента; не до хоста.

Чому URI 5 не має складової host, хоча містить символ `@`:
Часть host выделяется парсером только после двойного слеша //, а без него весь текст до ? считается обычным путём (path), где символ @ не играет роли разделителя.

### 1.2. Перевірка (після завдання 3)

<!-- Для URI 1–3: рядки запиту (починаються з ">") і тіло відповіді сервера. -->

```
> GET /users/orders?from=60&id=asc HTTP/1.1
> Host: www.s02.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Fri, 11 Dec 2026 12:02:42 GMT
< Content-Type: text/plain
< Content-Length: 134
< Connection: keep-alive
< 
server: web-a
Host: www.s02.lab
request URI: /users/orders?from=60&id=asc
path: /users/orders
query: from=60&id=asc
client: 10.53.1.1


> GET /orders/?from=%D0%BA%D0%B8%D1%97%D0%B2 HTTP/1.1
> Host: wiki.s02.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Fri, 11 Dec 2026 12:04:16 GMT
< Content-Type: text/plain
< Content-Length: 155
< Connection: keep-alive
< 
server: web-a
Host: wiki.s02.lab
request URI: /orders/?from=%D0%BA%D0%B8%D1%97%D0%B2
path: /orders/
query: from=%D0%BA%D0%B8%D1%97%D0%B2
client: 10.53.1.1


> GET /users HTTP/1.1
> Host: preview.s02.lab
> Authorization: Basic dXNlcjpwYXNz
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Fri, 11 Dec 2026 12:04:43 GMT
< Content-Type: text/plain
< Content-Length: 95
< Connection: keep-alive
< 
server: web-b
Host: preview.s02.lab
request URI: /users
path: /users
query: 
client: 10.53.1.1
```

Значення заголовка `Authorization` і результат декодування:

```
echo dXNlcjpwYXNz | base64 -d
user:pass
```

URI 4: етап, на якому запит не вдається (пошук імені / TCP / TLS), і рядки виводу, що це підтверджують:

```
Збій стався на етапі встановлення TCP-з'єднання (`Trying 10.53.0.80:8443...` — `Connection refused`, `curl: (7)`), оскільки сервер відхилив підключення пакетом TCP RST через відсутність сервісу на порту 8443, тож до етапу TLS справа не дійшла.
```

| Запит | `request URI`, отриманий сервером | `path`, отриманий сервером |
|---|---|---|
| звичайний | /orders | /orders |
| `--path-as-is` | /users/../orders | /orders |

Розбіжності між URI та тим, що отримав сервер, і їх пояснення:
Нормалізація шляху (/users/../orders): у звичайному запиті curl сам скоротив відносний сегмент .. ще до відправки (request URI: /orders), а з параметром --path-as-is відправив шлях без змін (request URI: /users/../orders), проте вебсервер під час обробки все одно нормалізував його до path: /orders.

Інші компоненти URI: схема (https:// / http://) та порт (:8443) не включаються до стартового рядка request URI, а ім'я хоста (www.s02.lab) виноситься клієнтом в окремий HTTP-заголовок Host. (Фрагменти #... та облікові дані user:pass@ у цьому URI відсутні).

## Завдання 2. Проходження ієрархії вручну

```
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 19333
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 8bc842990e791eb6010000006b1bd400d452bc32ff7b6f5a (good)
;; QUESTION SECTION:
;ns.s02.lab.                    IN      A

;; AUTHORITY SECTION:
lab.                    172800  IN      NS      ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab.            172800  IN      A       10.53.0.3

;; Query time: 80 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Fri Dec 11 10:44:16 UTC 2026
;; MSG SIZE  rcvd: 111


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.3 ns.s02.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 31302
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ec77e8fd992640f1010000006b1bd400ff263d0128e6529b (good)
;; QUESTION SECTION:
;ns.s02.lab.                    IN      A

;; AUTHORITY SECTION:
s02.lab.                3600    IN      NS      ns.s02.lab.

;; ADDITIONAL SECTION:
ns.s02.lab.             3600    IN      A       10.53.1.1

;; Query time: 79 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
;; WHEN: Fri Dec 11 10:44:16 UTC 2026
;; MSG SIZE  rcvd: 97


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 ns.s02.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 24767
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: f84c564a270aa4b1010000006b1bd4001a315cb6aded17f7 (good)
;; QUESTION SECTION:
;ns.s02.lab.                    IN      A

;; ANSWER SECTION:
ns.s02.lab.             120     IN      A       10.53.1.1

;; AUTHORITY SECTION:
s02.lab.                120     IN      NS      ns.s02.lab.

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Fri Dec 11 10:44:16 UTC 2026
;; MSG SIZE  rcvd: 97
```

| Сервер | status | flags | ANSWER | AUTHORITY | ADDITIONAL |
|---|---|---|---|---|---|
| 10.53.0.2 | NOERROR | qr| 0 | 1 | 2 |
| 10.53.0.3 | NOERROR | qr| 0 | 1 | 2 |
| 10.53.1.1 | NOERROR | qr aa| 1 | 1 | 1 |

Вивід `dig ns.sNN.lab A +trace`:

```
; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> ns.s02.lab A +trace
;; global options: +cmd
.                       83443   IN      NS      a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 0 ms

lab.                    172800  IN      NS      ns1.nic.lab.
;; Received 111 bytes from 10.53.0.2#53(a.root-servers.net) in 79 ms

s02.lab.                3600    IN      NS      ns.s02.lab.
;; Received 97 bytes from 10.53.0.3#53(ns1.nic.lab) in 40 ms

ns.s02.lab.             120     IN      A       10.53.1.1
s02.lab.                120     IN      NS      ns.s02.lab.
;; Received 97 bytes from 10.53.1.1#53(ns.s02.lab) in 0 ms
```

| Запит | TTL запису NS | Прапорець `aa` | Секція, у якій міститься NS |
|---|---|---|---|
| `dig @10.53.0.3 s02.lab NS +norec` | 3600 | ні | AUTHORITY |
| `dig @10.53.1.1 s02.lab NS +norec` | 120 | так | AUTHORITY |

1. Які відповіді є відсиланнями і за якими ознаками це визначено?
Відсиланнями є відповіді серверів 10.53.0.2 та 10.53.0.3, що визначається за статусом NOERROR, відсутністю прапорця aa, порожньою секцією ANSWER (0) та наявністю NS-записів у AUTHORITY

2. Для чого у відповіді TLD присутній запис у секції ADDITIONAL і що сталося б, якби його не було?
Запис у ADDITIONAL — це glue-запис з IP-адресою сервера ns.s02.lab., без якого виникла б циклічна залежність

3. Яка з двох копій запису NS є авторитативною і чому?
Авторитативною є копія із сервера 10.53.1.1, оскільки в заголовку відповіді встановлено прапорець aa, тоді як запис на 10.53.0.3 є лише делегуванням із нижчим пріоритетом.

## Завдання 3. Заповнення власної зони

Вивід `zone-reload`:

```
zone s02.lab/IN: loaded serial 2026121101
OK
zone reload up-to-date
```

<!-- Шість запитів до 10.53.1.1 з +norec, по одному на кожен рядок таблиці картки. -->

| Запис | status | Прапорець `aa` | Значення в ANSWER | TTL | Відповідає картці (так/ні) |
|---|---|---|---|---|---|
| `www` A | NOERROR | так | 1 | 120 | так |
| псевдонім CNAME | NOERROR | так | 1 | 120 | так |
| `mail` A | NOERROR | так | 1| 120 | так |
| `@` MX | NOERROR | так | 1 | 120 | так |
| `@` TXT | NOERROR | так | 1 | 120 | так |
| другий хост A | NOERROR| так | 1 | 120 | ні |

Порівняння відповідей резолвера та власного сервера:

```
root@ns-s02:/# dig wiki.s02.lab

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> wiki.s02.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 42459
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;wiki.s02.lab.                  IN      A

;; ANSWER SECTION:
wiki.s02.lab.           120     IN      CNAME   www.s02.lab.
www.s02.lab.            120     IN      A       10.53.0.80

;; Query time: 40 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Fri Dec 11 11:40:58 UTC 2026
;; MSG SIZE  rcvd: 75

root@ns-s02:/# dig @10.53.1.1 wiki.s02.lab +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 wiki.s02.lab +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 1182
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ae964bde276f74c2010000006b1be16c98dee20c25f27b92 (good)
;; QUESTION SECTION:
;wiki.s02.lab.                  IN      A

;; ANSWER SECTION:
wiki.s02.lab.           120     IN      CNAME   www.s02.lab.
www.s02.lab.            120     IN      A       10.53.0.80

;; AUTHORITY SECTION:
s02.lab.                120     IN      NS      ns.s02.lab.

;; ADDITIONAL SECTION:
ns.s02.lab.             120     IN      A       10.53.1.1

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Fri Dec 11 11:41:32 UTC 2026
;; MSG SIZE  rcvd: 136

root@ns-s02:/# dig s02.lab MX

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> s02.lab MX
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 52841
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;s02.lab.                       IN      MX

;; ANSWER SECTION:
s02.lab.                120     IN      MX      35 mail.s02.lab.

;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Fri Dec 11 11:42:51 UTC 2026
;; MSG SIZE  rcvd: 57

root@ns-s02:/# dig @10.53.1.1 s02.lab MX +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 s02.lab MX +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12756
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 81754c39101db23f010000006b1be1cfb6d8cf2199aaec89 (good)
;; QUESTION SECTION:
;s02.lab.                       IN      MX

;; ANSWER SECTION:
s02.lab.                120     IN      MX      35 mail.s02.lab.

;; AUTHORITY SECTION:
s02.lab.                120     IN      NS      ns.s02.lab.

;; ADDITIONAL SECTION:
mail.s02.lab.           120     IN      A       10.53.0.80
ns.s02.lab.             120     IN      A       10.53.1.1

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Fri Dec 11 11:43:11 UTC 2026
;; MSG SIZE  rcvd: 134
```

| Запит | flags | ANSWER (кількість, типи) | AUTHORITY (кількість, типи) | ADDITIONAL (кількість, типи) | TTL |
|---|---|---|---|---|---|
| псевдонім через resolver-a | qr rd ra | 2(CNAME, A) | 0 | 1(A) | 120 |
| псевдонім через 10.53.1.1 | qr aa | 2(CNAME, A) | 1(NS) | 2(A) | 120 |
| MX через resolver-a | qr rd ra | 1(MX) | 0 | 1 | 120 |
| MX через 10.53.1.1 | qr aa | 1(MX) | 1(NS) | 3(A) | 120 |

Пояснення відмінностей:

Повідомлення `zone-check` після тимчасового додавання `@ IN CNAME www`:

```
root@ns-s02:/# zone-check
dns_master_load: /lab/zone/s02.lab.zone:21: s02.lab: CNAME and other data
zone s02.lab/IN: loading from master file /lab/zone/s02.lab.zone failed: CNAME and other data
zone s02.lab/IN: not loaded due to errors.
```

1. Який TTL має кожен запис зони і звідки це значення взято?
Кожен запис має TTL 120 секунд, що задається директивою $TTL 120 за замовчуванням.

2. Скільки записів містить секція ANSWER у відповіді на запит псевдоніма і чому?
Секція ANSWER містить 2 записи (CNAME та A), оскільки DNS-сервер одразу розв'язує псевдонім wiki.s02.lab. у канонічне ім'я www.s02.lab. і додає його цільову IP-адресу (10.53.0.80), щоб уникнути зайвого повторного запиту від клієнта.

3. Чому запис CNAME неможливо розмістити для імені `@`?
Запис CNAME не може співіснувати з іншими записами для того самого імені, а корінь зони (@) уже обов'язково містить записи SOA та NS

## Завдання 4. TTL і видимість змін

Два запити з інтервалом 5 с:

```
root@ns-s02:/# dig www.s02.lab +noall +answer
www.s02.lab.            120     IN      A       10.53.0.80
root@ns-s02:/# dig www.s02.lab +noall +answer
www.s02.lab.            115     IN      A       10.53.0.80
```

**Прогноз** (записати до вимірювання). Формула часу появи нової адреси через залишок R, найбільша можлива затримка:t(появи) ≥ R (секунд). Рекурсивний резолвер повертатиме стару закешовану IP-адресу (10.53.0.80), доки не спливе залишковий час життя запису в кеші (115 секунд в останньому запиті). Найбільша можлива затримка (tmax): tmax = TTL = 120 с. Максимальна затримка дорівнює повному початковому значенню TTL запису (120 секунд), якщо зміну внесено одразу після кешування запису резолвером.

Перевірка, що сервер до `zone-reload` повертає стару адресу:

```
root@ns-s02:/# dig @10.53.1.1 www.s02.lab +norec +short
10.53.0.80
```

Залишок R і час (крок 4), час `zone-reload` (крок 5), перевірка на сервері (крок 6):

```
root@ns-s02:/# date +%T; dig www.s02.lab +noall +answer
12:38:38
www.s02.lab.            105     IN      A       10.53.0.80

zone s02.lab/IN: loaded serial 2026121102
OK
zone reload queued
12:41:12

root@ns-s02:/# dig @10.53.1.1 www.s02.lab +norec +short
10.53.0.81
```

Очікуваний час появи нової адреси (підставити R у формулу):T(очік) = T(фікс) + R = 12:39:51 + 115 с = 12:41:46

Вивід циклу спостереження (перші два рядки, два останні рядки зі старою адресою, рядок з новою адресою):

```
root@ns-s02:/# while true; do echo "$(date +%T) $(dig +short www.s02.lab)"; sleep 2; done
12:45:19 10.53.0.81
12:45:21 10.53.0.81
12:45:23 10.53.0.81
12:45:25 10.53.0.81
12:45:27 10.53.0.81
12:45:29 10.53.0.81
12:45:31 10.53.0.81
```

Рядок `server:` з відповіді `curl`: server: web-b

| Час зміни | Очікуваний час | Спостережений час | Виміряна затримка, с | Прогноз, с |
|---|---|---|---|---|
| 12:41:12 | 12:40:23 | 12:45:19 | 0 | 0 |

1. Чим пояснюється розбіжність між прогнозом і виміряним значенням?
Розбіжність пояснюється тим, що між фіксацією залишку кешу (R = 105 с о 12:38:38) та перезавантаженням зони (12:41:12) старий запис у кеші вже сплив (о 12:40:23), а цикл спостереження з інтервалом sleep 2 було запущено о 12:45:19, коли резолвер одразу отримав нову адресу.

2. Якою була б найбільша можлива затримка для цього запису і за яких умов?
Найбільша можлива затримка дорівнює повному значенню TTL = 120 с за умови, якщо резолвер щойно закешував старий запис зі свіжим таймером R = 120 с, і одразу в ту саму секунду на авторитативному сервері змінили IP-адресу.

3. Як слід діяти, щоб перенести сервіс на нову адресу, якщо TTL запису становить 86 400 с?
Потрібно мінімум за 24 години до міграції зменшити TTL запису до малого значення (наприклад, 60–120 с) і дочекатися спливання старого TTL (86 400 с), потім змінити IP-адресу та перезавантажити зону для швидкого перемикання клієнтів, а після стабільної роботи повернути TTL назад на 86 400 с.

## Завдання 5. Негативне кешування

**Прогноз** (записати до вимірювання). Формула за RFC 2308 і розраховане значення:T(neg) = min(90, 60) = 60 с

Перевірка, що сервер до `zone-reload` повертає `NXDOMAIN`:

```
root@ns-s02:/# dig @10.53.1.1 new-brdjj.s02.lab +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 new-brdjj.s02.lab +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 52360
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 18823c114b5f7d4f010000006b1bf4ad65baa90b19ccfbc6 (good)
;; QUESTION SECTION:
;new-brdjj.s02.lab.             IN      A

;; AUTHORITY SECTION:
s02.lab.                60      IN      SOA     ns.s02.lab. admin.s02.lab. 2026121102 3600 600 86400 60

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Fri Dec 11 13:03:41 UTC 2026
;; MSG SIZE  rcvd: 119
```

Запит через resolver-a (крок 3), час `zone-reload` (крок 4), перевірка на сервері (крок 5):

```
root@ns-s02:/# date +%T; dig new-brdjj.s02.lab
13:07:40

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> new-brdjj.s02.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 5474
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;new-brdjj.s02.lab.             IN      A

;; AUTHORITY SECTION:
s02.lab.                60      IN      SOA     ns.s02.lab. admin.s02.lab. 2026121102 3600 600 86400 60

root@ns-s02:/# zone-reload; date +%T
zone s02.lab/IN: loaded serial 2026121103
OK
zone reload queued
13:10:53

root@ns-s02:/# dig @10.53.1.1 new-brdjj.s02.lab +norec +short
10.53.0.80
```

Вивід циклу спостереження (перші два рядки, останній рядок з `NXDOMAIN`, перший рядок з `NOERROR`):

```
root@ns-s02:/# date +%T; dig new-brdjj2.s02.lab +noall +comments | grep -E "status:|SOA"
zone-reload; date +%T
while true; do echo "$(date +%T) $(dig new-brdjj2.s02.lab +noall +comments | grep -o 'status: [A-Z]*')"; sleep 2; done
19:26:42
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 23947
zone s02.lab/IN: loaded serial 2026121105
OK
zone reload queued
19:26:42
19:26:42 status: NXDOMAIN
19:26:44 status: NXDOMAIN
-------------------------
19:26:55 status: NXDOMAIN
19:26:57 status: NOERROR
```

| Негативну відповідь закешовано | Запис створено | Ім'я резолвиться через resolver-a | Виміряно, с | Прогноз, с |
|---|---|---|---|---|
| 19:25:56 | 19:26:42 | 19:26:57 | 61 | 60 |

<!-- Якщо завдання повторювалося з іншим ім'ям (new2-…), зазначити це й причину. -->
Завдання повторювалося з новим іменем new-brdjj2.s02.lab, оскільки під час першої спроби з new-brdjj.s02.lab до моменту запуску циклу спостереження вже минуло понад 60 секунд, через що негативний кеш встиг спливти, а зона після zone-reload одразу повертала NOERROR.

1. Чому тривалість негативного кешування визначається записом SOA, а не записом, який запитували?

Оскільки доменного імені або запису, який запитували, не існує (сервер повертає NXDOMAIN), у відповіді фізично відсутній сам ресурсний запис, а отже, немає і його власного TTL. Через це резолвер змушений брати час життя негативної відповіді зі службового запису SOA зони.

2. Чи збігається TTL запису SOA в секції AUTHORITY з TTL запису SOA у файлі зони? Поясніть.

У моєму випадку — ні: у файлі зони запис SOA має власний TTL 120 с (@ 120 IN SOA), проте в секції AUTHORITY відповіді NXDOMAIN сервер повернув 60 с. Це відбувається тому, що за правилами DNS у негативній відповіді сервер підставляє менше зі значень між TTL самого запису SOA та його останнім полем minimum (min(120, 60) = 60 с).

3. Скрипт розгортання перевіряє ім'я сервісу до створення запису, а потім одразу після. Що він побачить і як це виправити?

Під час початкової перевірки до створення запису рекурсивний резолвер закешує відсутність імені (NXDOMAIN) на всі 60 секунд, тому одразу після додавання запису скрипт повторно отримає NXDOMAIN із кешу. Щоб уникнути збою, слід додати в скрипт цикл повторних запитів із паузою, доки статус відповіді не зміниться на NOERROR (або опитувати авторитативний сервер напряму в обхід кешу).
## Завдання 6. Затримка пошуку імені

**Прогноз** (записати до вимірювання). До яких серверів звернеться resolver-a:

| Ім'я | Перший запит | Повторний запит |
|---|---|---|
| A: нове ім'я у власній зоні | Авторитетний сервер зони s02.lab (10.53.1.1) | Жодного (відповідь із кешу резолвера) |
| B: нове ім'я в зоні `lab.` | Сервер зони lab. | Жодного (негативний кеш NXDOMAIN резолвера) |
| C: ім'я в неіснуючому TLD | Кореневий сервер (.) | Жодного (негативний кеш NXDOMAIN резолвера) |
| D: `www.sNN.lab` після перезапуску резолвера | Кореневий (.) -> сервер зони lab. -> авторитетний сервер s02.lab (10.53.1.1) | Жодного (відповідь із кешу резолвера) |

Вивід вимірювань:

```
root@ns-s02:/# A=y$RANDOM.s02.lab; dig $A | grep 'Query time'; dig $A | grep 'Query time'
;; Query time: 1 msec
;; Query time: 0 msec
root@ns-s02:/# B=x$RANDOM.lab; dig $B | grep 'Query time'; dig $B | grep 'Query time'
;; Query time: 41 msec
;; Query time: 0 msec
root@ns-s02:/# C=x$RANDOM.zz$RANDOM; dig $C | grep 'Query time'; dig $C | grep 'Query time'
;; Query time: 80 msec
;; Query time: 0 msec
root@ns-s02:/# dig www.s02.lab | grep 'Query time'; dig www.s02.lab | grep 'Query time'
;; Query time: 0 msec
;; Query time: 1 msec
root@ns-s02:/# curl -so /dev/null -w '%{time_namelookup}\n' http://www.s02.lab/
0.001278
```

| Ім'я | Перший запит, мс | Повторний, мс | Сервери, до яких звернувся резолвер (за журналами) |
|---|---|---|---|
| A | 1 | 0 | s02 (10.53.1.1) |
| B | 41 | 0 | tld (10.53.0.3) |
| C | 80 | 0 | root (10.53.0.2) |
| D | 0 | 1 | root (10.53.0.2) -> tld (10.53.0.3) -> s02 (10.53.1.1) |

Значення `time_namelookup` з `curl` після перезапуску резолвера:0.001278

Фрагменти журналів запитів root, TLD і власного сервера для рядка D:

```
@Skytex112 ➜ /workspaces/opism-lab-DNS (master) $ docker compose -f stand/compose.yaml exec root tail /var/log/named/queries.log
11-Dec-2026 10:48:36.220 client @0x71009c06ac88 10.53.1.1#39652 (ns.sNN.lab): query: ns.sNN.lab IN A -E(0)DK (10.53.0.2)
11-Dec-2026 10:51:19.439 client @0x71009c06ac88 10.53.1.1#47262 (ns.s02.lab): query: ns.s02.lab IN A -E(0)DK (10.53.0.2)
11-Dec-2026 12:20:00.292 client @0x71009c06ac88 10.53.0.53#15405 (www.sNN.lab): query: www.sNN.lab IN A -E(0)DC (10.53.0.2)
11-Dec-2026 13:02:25.740 client @0x7100a0004488 10.53.0.53#18404 (10.53.1.1ne): query: 10.53.1.1ne IN A -E(0)DC (10.53.0.2)
11-Dec-2026 13:02:53.879 client @0x7100a0004488 10.53.0.53#48999 (10.53.1.1n): query: 10.53.1.1n IN A -E(0)DC (10.53.0.2)
12-Dec-2026 19:22:31.407 client @0x778330005ba8 10.53.0.53#32432 (.): query: . IN NS -E(0)DC (10.53.0.2)
12-Dec-2026 19:22:31.488 client @0x778330005ba8 10.53.0.53#57887 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
12-Dec-2026 19:22:31.569 client @0x778330005ba8 10.53.0.53#12068 (new-brdjj.s02.lab): query: new-brdjj.s02.lab IN A -E(0)DC (10.53.0.2)
12-Dec-2026 19:38:02.504 client @0x77833806ac88 10.53.0.53#31394 (x28631.zz18091): query: x28631.zz18091 IN A -E(0)DC (10.53.0.2)
12-Dec-2026 19:38:04.474 client @0x778330005ba8 10.53.0.53#44234 (x10843.zz17001): query: x10843.zz17001 IN A -E(0)DC (10.53.0.2)

@Skytex112 ➜ /workspaces/opism-lab-DNS (master) $ docker compose -f stand/compose.yaml exec tld tail /var/log/named/queries.log
11-Dec-2026 10:48:36.341 client @0x7a73840051f8 10.53.1.1#42885 (ns.sNN.lab): query: ns.sNN.lab IN A -E(0)DK (10.53.0.3)
11-Dec-2026 10:51:19.520 client @0x7a73840051f8 10.53.1.1#54502 (ns.s02.lab): query: ns.s02.lab IN A -E(0)DK (10.53.0.3)
11-Dec-2026 10:51:19.561 client @0x7a73840051f8 10.53.0.53#25753 (ns.s02.lab): query: ns.s02.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 11:40:57.992 client @0x7a737c06ac88 10.53.0.53#29755 (wiki.s02.lab): query: wiki.s02.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 12:20:00.373 client @0x7a73840051f8 10.53.0.53#23646 (www.sNN.lab): query: www.sNN.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 12:44:25.969 client @0x7a73840051f8 10.53.0.53#8216 (www.sNN.lab): query: www.sNN.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 12:45:19.037 client @0x7a737c06ac88 10.53.0.53#7617 (www.s02.lab): query: www.s02.lab IN A -E(0)DC (10.53.0.3)
12-Dec-2026 19:22:31.689 client @0x79577c06ac88 10.53.0.53#37633 (new-brdjj.s02.lab): query: new-brdjj.s02.lab IN A -E(0)DC (10.53.0.3)
12-Dec-2026 19:37:55.033 client @0x79577c06ac88 10.53.0.53#31882 (x10733.lab): query: x10733.lab IN A -E(0)DC (10.53.0.3)
12-Dec-2026 19:37:56.751 client @0x79577c06ac88 10.53.0.53#38536 (x31596.lab): query: x31596.lab IN A -E(0)DC (10.53.0.3)

root@ns-s02:/# querylog
12-Dec-2026 19:22:31.731 client @0x733be006ac88 10.53.0.53#48124 (new-brdjj.s02.lab): query: new-brdjj.s02.lab IN A -E(0)DC (10.53.1.1)
12-Dec-2026 19:24:46.679 client @0x733bd4008d38 10.53.0.53#17869 (new-test2.s02.lab): query: new-test2.s02.lab IN A -E(0)DC (10.53.1.1)
12-Dec-2026 19:25:07.161 client @0x733be006ac88 10.53.0.53#55592 (new-brdjj.s02.lab): query: new-brdjj.s02.lab IN A -E(0)DC (10.53.1.1)
12-Dec-2026 19:25:56.697 client @0x733be006ac88 10.53.0.53#25700 (new-brdjj2.s02.lab): query: new-brdjj2.s02.lab IN A -E(0)DC (10.53.1.1)
12-Dec-2026 19:26:57.033 client @0x733be006ac88 10.53.0.53#58139 (new-brdjj2.s02.lab): query: new-brdjj2.s02.lab IN A -E(0)DC (10.53.1.1)
12-Dec-2026 19:36:53.295 client @0x733be006ac88 10.53.0.53#62417 (y4391.s02.lab): query: y4391.s02.lab IN A -E(0)DC (10.53.1.1)
12-Dec-2026 19:36:55.973 client @0x733be006ac88 10.53.0.53#32352 (y13442.s02.lab): query: y13442.s02.lab IN A -E(0)DC (10.53.1.1)
12-Dec-2026 19:42:59.792 client @0x733bd4008d38 10.53.0.53#7494 (www.s02.lab): query: www.s02.lab IN A -E(0)DC (10.53.1.1)
12-Dec-2026 19:42:59.792 client @0x733bd400e1b8 10.53.0.53#8045 (www.s02.lab): query: www.s02.lab IN AAAA -E(0)DC (10.53.1.1)
12-Dec-2026 19:48:59.560 client @0x733bd400e1b8 10.53.0.53#26622 (www.s02.lab): query: www.s02.lab IN A -E(0)DC (10.53.1.1)
```

1. Яку затримку вносить кожен із серверів root, TLD і власний сервер? Покажіть, з яких рядків таблиці це випливає.
Власний сервер s02 вносить затримку 1 мс (рядок A), сервер TLD — 41 мс (рядок B), кореневий сервер root — 80 мс (рядок C), а в рядку D через активний кеш запит виконався за 0 мс (1.28 мс у curl), тоді як при холодному кеші сумарна затримка ланцюжка root → tld → s02 складає близько 122 мс.

2. Чому в рядку A перший запит не проходить через root і TLD, хоча ім'я нове?
Система DNS кешує не лише кінцеві A-записи хостів, а й проміжні записи делегування (NS) разом з адресами серверів імен (glue-записами), отримані під час попередніх запитів. Оскільки інформація про сервери кореневої зони (.), зони lab. та зони s02.lab. залишалася актуальною в кеші резолвера (їхній TTL ще не сплив), для нового імені третього рівня в зоні s02.lab резолвер не звертався до кореня (root) і tld, а одразу надіслав запит безпосередньо на власний авторитативний сервер (s02).

3. Вебсторінка завантажує ресурси з п'яти різних доменів. Як це впливає на час першого відкриття сторінки?
Під час першого відкриття сторінки браузер змушений виконати 5 окремих процедур розв'язання DNS-імен. Якщо ці домени ще відсутні в кеші, для кожного з них резолвер проходитиме ієрархію серверів від кореня, додаючи сумарну мережеву затримку від десятків до сотень мілісекунд (у моєму експерименті один холодний обхід становить близько 122 мс) ще до початку встановлення TCP/TLS-з'єднань. Це створює початкову затримку перед завантаженням ресурсів і збільшує загальний час відображення сторінки для користувача.

## Завдання 7. Інцидент: зупинка власного сервера

**Прогноз** (записати до вимірювання). Що поверне кожен резолвер після зупинки сервера та спливання TTL і скільки часу займе відповідь:resolver-a: після зупинки авторитативного сервера зони s02.lab та спливання TTL поверне помилку SERVFAIL, оскільки не зможе отримати відповідь від недоступного сервера; це займе приблизно 2–10 секунд через очікування тайм-аутів і повторні спроби запиту. resolver-b: завдяки механізму serve-expired поверне статус NOERROR та застарілий A-запис із власного кешу, тому відповідь займе лічені мілісекунди.

Кешування запису в обох резолверах (крок 2) і час зупинки сервера (крок 3):

```
root@ns-s02:/# dig @10.53.0.53 www.s02.lab +noall +answer; dig @10.53.0.54 www.s02.lab +noall +answer
www.s02.lab.            120     IN      A       10.53.0.81
www.s02.lab.            120     IN      A       10.53.0.81

root@ns-s02:/# named-stop; date +%T
20:17:54
```

Запити із заміром часу (крок 5):

```
root@ns-s02:/# time dig @10.53.0.53 www.s02.lab +tries=1 +timeout=30;
time dig @10.53.0.53 www.s02.lab +tries=1 +timeout=30;
time dig @10.53.0.54 www.s02.lab +tries=1 +timeout=30

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 www.s02.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 30686
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;www.s02.lab.                   IN      A

;; Query time: 40 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sat Dec 12 20:27:30 UTC 2026
;; MSG SIZE  rcvd: 40


real    0m0.065s
user    0m0.007s
sys     0m0.004s

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 www.s02.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 51283
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;www.s02.lab.                   IN      A

;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sat Dec 12 20:27:30 UTC 2026
;; MSG SIZE  rcvd: 40


real    0m0.023s
user    0m0.005s
sys     0m0.007s

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.54 www.s02.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 38251
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;www.s02.lab.                   IN      A

;; ANSWER SECTION:
www.s02.lab.            30      IN      A       10.53.0.81

;; Query time: 1799 msec
;; SERVER: 10.53.0.54#53(10.53.0.54) (UDP)
;; WHEN: Sat Dec 12 20:27:32 UTC 2026
;; MSG SIZE  rcvd: 56


real    0m1.823s
user    0m0.007s
sys     0m0.005s
```

| Запит | status або тайм-аут | ANSWER, TTL | `real` |
|---|---|---|---|
| resolver-a, перший | SERVFAIL | - | 0m0.065s |
| resolver-a, другий | SERVFAIL | - | 0m0.023s |
| resolver-b | NOERROR | www.s02.lab. 30 IN A 10.53.0.81 (TTL = 30) | 0m1.823s |

Час `named-start` і вивід циклу спостереження до першої успішної відповіді (крок 6):

```
root@ns-s02:/# named-start && date +%T && while true; do echo "$(date +%T) $(dig @10.53.0.53 www.s02.lab +short +tries=1 +timeout=3)"; sleep 2; done
13:24:52
13:24:52 10.53.0.81
```

Перевірка після завдання (`dig @10.53.1.1 sNN.lab SOA +norec +short`):

```
root@ns-s02:/# dig @10.53.1.1 s02.lab SOA +norec +short
ns.s02.lab. admin.s02.lab. 2026121105 3600 600 86400 60
```

### Постмортем

1. Що сталося:Відбулася повна зупинка єдиного авторитетного DNS-сервера зони s02.lab (10.53.1.1).
2. Вплив на клієнтів resolver-a і resolver-b:Після спливання TTL клієнти resolver-a припинили роботу та почали отримувати помилку SERVFAIL, тоді як клієнти resolver-b продовжували отримувати актуальну відповідь із кешу без перебоїв у роботі.
3. Хронологія з виміряним часом:Закешовано запис (TTL = 120 с) → зупинено сервер (named-stop) → витримано паузу 130 с (спливання TTL) → зафіксовано помилку SERVFAIL на resolver-a (0.065 с, 20:27:30) → повторний SERVFAIL на resolver-a (0.023 с, 20:27:30) → отримано відповідь NOERROR від resolver-b з TTL = 30 с (1.823 с, 20:27:32) → запущено сервер (named-start, 13:24:52) → відновлено успішну відповідь через resolver-a (13:24:52).
4. Чому кеш допоміг або не допоміг:На resolver-a стандартний кеш не допоміг після завершення 120-секундного TTL, оскільки запис було видалено, а резолвер закешував негативну відповідь SERVFAIL. На resolver-b кеш врятував сервіс завдяки механізму serve-expired, повернувши застарілий запис із кешу.
5. Що слід змінити:Необхідно розгорнути щонайменше два незалежні авторитетні NS-сервери для зони, збільшити значення TTL для стабільних записів та увімкнути функцію serve-expired на рекурсивних резолверах.

1. Який TTL мав запис у відповіді resolver-b і навіщо такий TTL?
Мав запис 30. Задля нетривалого збереження застарілої інформації в клієнтських програмах, щоб клієнт швидко повторно звернувся до резолвера за актуальними даними після відновлення роботи сервера.

2. Порівняйте результат і тривалість двох запитів до resolver-a. Якщо вони різняться, сформулюйте гіпотезу щодо причини; якщо ні, поясніть, що робить резолвер протягом цього часу.
Обидва запити повернули однаковий статус SERVFAIL із порожньою секцією ANSWER, але різняться за тривалістю: перший запит тривав 0.065 с (Query time 40 мс), а другий — 0.023 с (Query time 0 мс). Під час першого запиту резолвер намагався звернутися до вимкненого авторитетного сервера 10.53.1.1, отримав помилку мережевої недоступності й закешував негативний результат SERVFAIL, тому на другий запит віддав відповідь миттєво з власного кешу помилок за 0 мс.

3. Чому після `named-start` ім'я через resolver-a зарезолвилося не одразу?
Зазвичай після невдалих запитів резолвер кешує недоступність авторитетного сервера (servfail cache на 1–30 с) і ще кілька секунд віддає помилку SERVFAIL без звернення до сервера. В моєму експерименті пауза між попередніми помилками (20:27:30 UTC) і запуском named-start (13:24:52) значно перевищила час дії цього кешу, тому resolver-a одразу звернувся до 10.53.1.1 і миттєво повернув 10.53.0.81 о 13:24:52.

4. У якій ситуації serve-stale шкодить, а не допомагає? Пов'яжіть відповідь із завданням 4.
serve-stale шкодить під час міграції сервісу на нову IP-адресу, де www.s02.lab переводили зі старої адреси (10.53.0.80) на нову (10.53.0.81). Якщо під час перемикання авторитетний сервер тимчасово стане недоступним, резолвер із увімкненим serve-stale продовжить віддавати клієнтам застарілу адресу 10.53.0.80 замість нової 10.53.0.81, спрямовуючи користувачів на вже вимкнений сервер.

## Фінальний файл зони

<!-- Повний вміст stand/students/sNN/zone/sNN.lab.zone після завершення роботи. -->

```
; Zone s02.lab — starting version.
; After every change: increase the serial, then run  zone-reload
$TTL 120
@     90 IN SOA ns.s02.lab. admin.s02.lab. (
            2026121105 ; serial
            3600       ; refresh
            600        ; retry
            86400      ; expire
            60         ; minimum
        )
@     IN NS ns.s02.lab.
ns    IN A  10.53.1.1

; ---- add records from your variant card below this line ----
www	IN A	10.53.0.81
wiki	IN CNAME	www
mail	IN A	10.53.0.80
@	IN MX	35 mail
@	IN TXT	"lab-token=2983eb1d"
preview	IN A	10.53.0.81
new-brdjj IN A 10.53.0.80
new-brdjj2       IN      A       10.53.0.80
```

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:Несподіваним виявилося те, що цикл спостереження while true не завершувався автоматично після успішного розв'язання імені, а продовжував нескінченно виконувати запити та виводити однакові рядки, доки його не зупинили вручну через Ctrl+C.

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено (RFC, документація, додатковий експеримент на стенді) і що з'ясувати не вдалося:Без відповіді залишилося питання, чому під час тестування негативного кешування запис new-brdjj із самого початку повертав статус NOERROR замість очікуваного NXDOMAIN, через що для коректної перевірки довелося створювати інше тестове ім'я new-brdjj2.

## Декларація використання ШІ

Використовувалися інструменти ШІ: <так>

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | Gemini | Вивід циклу спостереження (перші два рядки, останній рядок з `NXDOMAIN`, перший рядок з `NOERROR`):root@ns-s02:/# while true; do echo "$(date +%T) $(dig new-brdjj.s02.lab +noall +comments  grep -o 'status: [A-Z]*')"; sleep 2; done 13:14:28 status: NOERROR | Було використано ШІ для розуміння чому саме спочатку виводилось NOERROR а не NXDOMAIN|
