# Практична робота № 2

**Дисципліна:** Основи побудови інформаційних систем та мереж (ОК-13)

**Тема:** Структура повідомлень прикладного протоколу HTTP. Формування запиту вручну

| Поле | Значення |
|---|---|
| Студент (прізвище, ім'я, по батькові) | Білоусов Микола Вікторович|
| Група | F2 2.0.1|
| Номер варіанта | 2 |
| Індивідуальний домен | tnpu.edu.ua |
| «Чужий» домен для завдання A.3.1 (варіант ± 20) | 22 |
| Середовище виконання | Windows 11 |
| Дата виконання | 01.12.2026 |

> Бланк заповнюють, не змінюючи структури розділів. Порожні заготовки блоків коду замінюють власними виводами. Позначки-підказки в кутових дужках вилучають.

---

## Частина A. Збір експериментальних даних

### Завдання A.1. Формування запиту вручну

**Команда:**

```
$d = "tnpu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET / HTTP/1.1`r`nHost: $d`r`nConnection: close`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
```

**Набраний запит:**

```
ET / HTTP/1.1
Host: tnpu.edu.ua
Connection: close
```

**Відповідь:**

```
HTTP/1.1 301 Moved Permanently
Date: Mon, 07 Dec 2026 12:06:37 GMT
Server: Apache/2.4.6 (CentOS) OpenSSL/1.0.2k-fips PHP/5.6.40
Location: https://tnpu.edu.ua/
Content-Length: 228
Connection: close
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>301 Moved Permanently</title>
</head><body>
<h1>Moved Permanently</h1>
<p>The document has moved <a href="https://tnpu.edu.ua/">here</a>.</p>
</body></html>
```

---

### Завдання A.2. Запит без поля `Host` у версії 1.1

**Команда:**

```
$d = "tnpu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET / HTTP/1.1`r`nConnection: close`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
```

**Вивід:**

```
HTTP/1.1 400 Bad Request
Date: Mon, 07 Dec 2026 12:10:03 GMT
Server: Apache/2.4.6 (CentOS) OpenSSL/1.0.2k-fips PHP/5.6.40
Content-Length: 226
Connection: close
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>400 Bad Request</title>
</head><body>
<h1>Bad Request</h1>
<p>Your browser sent a request that this server could not understand.<br />
</p>
</body></html>
```

---

### Завдання A.3. Вплив поля `Host` на відповідь сервера

#### A.3.1. Чуже доменне ім'я в полі `Host`

**Команда:**

```
$d = "tnpu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET / HTTP/1.1`r`nHost:knu.ua`r`nConnection: close`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
($r -split "`r`n`r`n")[0]          # лише статусний рядок і заголовки
"Довжина тіла: " + ($r.Length - ($r -split "`r`n`r`n")[0].Length)
$r | Out-File -Encoding utf8 a32_full.txt   # повний дамп, якщо знадобиться
```

**Вивід:**

```
PS C:\Users\Lenovo> ($r -split "`r`n`r`n")[0]          # лише статусний рядок і заголовки
HTTP/1.1 200 OK
Date: Mon, 07 Dec 2026 12:35:46 GMT
Server: Apache/2.4.6 (CentOS) OpenSSL/1.0.2k-fips PHP/5.6.40
X-Powered-By: PHP/5.6.40
Set-Cookie: af884bed55163766165b85ff521b3f8e=385iba21oar04e39813o35ppc6; path=/; HttpOnly
P3P: CP="NOI ADM DEV PSAi COM NAV OUR OTRo STP IND DEM"
Expires: Wed, 17 Aug 2005 00:00:00 GMT
Last-Modified: Mon, 07 Dec 2026 12:35:46 GMT
Cache-Control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Pragma: no-cache
Connection: close
Content-Type: text/html; charset=utf-8
PS C:\Users\Lenovo> "Довжина тіла: " + ($r.Length - ($r -split "`r`n`r`n")[0].Length)
Довжина тіла: 1334184
```

#### A.3.2. Неіснуюче ім'я в полі `Host`

**Команда:**

```
$d = "tnpu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET / HTTP/1.1`r`nHost: opism-pr02.invalid`r`nConnection: close`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
($r -split "`r`n`r`n")[0]          # лише статусний рядок і заголовки
"Довжина тіла: " + ($r.Length - ($r -split "`r`n`r`n")[0].Length)
$r | Out-File -Encoding utf8 a32_full.txt   # повний дамп, якщо знадобиться
```

**Вивід:**

```
PS C:\Users\Lenovo> ($r -split "`r`n`r`n")[0]          # лише статусний рядок і заголовки
HTTP/1.1 200 OK
Date: Mon, 07 Dec 2026 12:35:46 GMT
Server: Apache/2.4.6 (CentOS) OpenSSL/1.0.2k-fips PHP/5.6.40
X-Powered-By: PHP/5.6.40
Set-Cookie: af884bed55163766165b85ff521b3f8e=385iba21oar04e39813o35ppc6; path=/; HttpOnly
P3P: CP="NOI ADM DEV PSAi COM NAV OUR OTRo STP IND DEM"
Expires: Wed, 17 Aug 2005 00:00:00 GMT
Last-Modified: Mon, 07 Dec 2026 12:35:46 GMT
Cache-Control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Pragma: no-cache
Connection: close
Content-Type: text/html; charset=utf-8
PS C:\Users\Lenovo> "Довжина тіла: " + ($r.Length - ($r -split "`r`n`r`n")[0].Length)
Довжина тіла: 1334184
```

#### A.3.3. Запит без поля `Host` у версії 1.0

**Команда:**

```
$d = "tnpu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET / HTTP/1.0`r`n`r`n")
$w.Flush()
$r = (New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
($r -split "`r`n`r`n")[0]          # лише статусний рядок і заголовки
"Довжина тіла: " + ($r.Length - ($r -split "`r`n`r`n")[0].Length)
$r | Out-File -Encoding utf8 a32_full.txt   # повний дамп, якщо знадобиться
```

**Вивід:**

```
HTTP/1.1 200 OK
Date: Mon, 07 Dec 2026 12:35:46 GMT
Server: Apache/2.4.6 (CentOS) OpenSSL/1.0.2k-fips PHP/5.6.40
X-Powered-By: PHP/5.6.40
Set-Cookie: af884bed55163766165b85ff521b3f8e=385iba21oar04e39813o35ppc6; path=/; HttpOnly
P3P: CP="NOI ADM DEV PSAi COM NAV OUR OTRo STP IND DEM"
Expires: Wed, 17 Aug 2005 00:00:00 GMT
Last-Modified: Mon, 07 Dec 2026 12:35:46 GMT
Cache-Control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Pragma: no-cache
Connection: close
Content-Type: text/html; charset=utf-8
PS C:\Users\Lenovo> "Довжина тіла: " + ($r.Length - ($r -split "`r`n`r`n")[0].Length)
Довжина тіла: 1334184
```

Зведення результатів наведено в **Додатку Д**.

---

### Завдання A.4. Два запити в одному з'єднанні

**Команда:**

```
$d = "tnpu.edu.ua"
$c = New-Object System.Net.Sockets.TcpClient($d, 80)
$s = $c.GetStream()
$w = New-Object System.IO.StreamWriter($s)
$w.Write("GET /opism-pr02-12345 HTTP/1.1`r`nHost: $d`r`n`r`nGET / HTTP/1.1`r`nHost: $d`r`nConnection: close`r`n`r`n")
$w.Flush()
(New-Object System.IO.StreamReader($s)).ReadToEnd()
$c.Close()
```

**Вивід:**

```
HTTP/1.1 301 Moved Permanently
Date: Mon, 07 Dec 2026 12:31:16 GMT
Server: Apache/2.4.6 (CentOS) OpenSSL/1.0.2k-fips PHP/5.6.40
Location: https://tnpu.edu.ua/opism-pr02-12345
Content-Length: 244
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>301 Moved Permanently</title>
</head><body>
<h1>Moved Permanently</h1>
<p>The document has moved <a href="https://tnpu.edu.ua/opism-pr02-12345">here</a>.</p>
</body></html>
HTTP/1.1 301 Moved Permanently
Date: Mon, 07 Dec 2026 12:31:16 GMT
Server: Apache/2.4.6 (CentOS) OpenSSL/1.0.2k-fips PHP/5.6.40
Location: https://tnpu.edu.ua/
Content-Length: 228
Connection: close
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>301 Moved Permanently</title>
</head><body>
<h1>Moved Permanently</h1>
<p>The document has moved <a href="https://tnpu.edu.ua/">here</a>.</p>
</body></html>
```

**Кількість отриманих відповідей: 2**

**Коди стану отриманих відповідей: 301**

---

### Завдання A.5. Запит за допомогою клієнтської програми

**Команда:**

```
curl -v --http1.1 http://tnpu.edu.ua/ -o /dev/null
```

**Вивід:**

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Host tnpu.edu.ua:80 was resolved.
* IPv6: (none)
* IPv4: 65.108.239.154
*   Trying 65.108.239.154:80...
* Connected to tnpu.edu.ua (65.108.239.154) port 80
> GET / HTTP/1.1
> Host: tnpu.edu.ua
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 301 Moved Permanently
< Date: Mon, 07 Dec 2026 12:44:26 GMT
< Server: Apache/2.4.6 (CentOS) OpenSSL/1.0.2k-fips PHP/5.6.40
< Location: https://tnpu.edu.ua/
< Content-Length: 228
< Content-Type: text/html; charset=iso-8859-1
< 
{ [228 bytes data]
100   228  100   228    0     0   1715      0 --:--:-- --:--:-- --:--:--  1727
* Connection #0 to host tnpu.edu.ua left intact
```

---

### Завдання A.6. Запит через захищене з'єднання

**Ресурс, на якому виконано завдання:** <tnpu.edu.ua / `iana.org`>

**Підстава для використання резервного ресурсу (заповнюють за потреби):**

**Команда:**

```
openssl s_client -connect iana.org:443 -servername iana.org -crlf -quiet 
```

**Набраний запит:**

```
GET / HTTP/1.1
Host: iana.org
Connection: close
```

**Вивід:**

```
HTTP/1.1 301 Moved Permanently
Date: Mon, 07 Dec 2026 14:54:23 GMT
Server: Apache
Location: https://www.iana.org/
Cache-Control: max-age=345600
Expires: Fri, 11 Dec 2026 14:54:23 GMT
Content-Length: 229
Connection: close
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>301 Moved Permanently</title>
</head><body>
<h1>Moved Permanently</h1>
<p>The document has moved <a href="https://www.iana.org/">here</a>.</p>
</body></html>
4047007AED7C0000:error:0A000126:SSL routines:ssl3_read_n:unexpected eof while reading:../ssl/record/rec_layer_s3.c:316:
```

---

## Частина B. Розбір полів заголовка

Розбирається відповідь, отримана в завданні A.1.

**Загальна кількість полів заголовка у відповіді: 6**

| № | Поле заголовка | Значення | Призначення (власне формулювання) | Походження: сервер / проміжний вузол / не визначено | Обґрунтування |
|---|---|---|---|---|---|
| 1 | `Date` | `Mon, 07 Dec 2026 12:06:37 GMT` | Вказує час, коли було сформовано відповідь. | не визначино | Такий час може додати сервер або проміжний вузол; у виводі немає ознак, які дозволили б надійно встановити джерело. |
| 2 | `Server` | `Apache/2.4.6 (CentOS) OpenSSL/1.0.2k-fips PHP/5.6.40` | Повідомляє програмне забезпечення, що обслуговує запит. | сервер | Значення прямо називає серверне ПЗ Apache та його компоненти. |
| 3 | `Location` | `https://tnpu.edu.ua/` | Вказує адресу, на яку клієнту слід перейти після перенаправлення. | сервер | Значення узгоджується зі статусом `301 Moved Permanently` і перенаправляє HTTP-запит на HTTPS. |
| 4 | `Content-Length` | `228` | Вказує довжину тіла відповіді в байтах. | сервер | Сервер надіслав тіло HTML із повідомленням про перенаправлення; довжину вказано у відповіді. |
| 5 | `Connection` | `close` | Повідомляє, що з'єднання буде закрито після цієї відповіді. | сервер | Поле присутнє у відповіді та задає закриття з'єднання після передавання даних. |
| 6 | `Content-Type` | `text/html; charset=iso-8859-1` | Вказує, що тіло є HTML-документом і задає його кодування. | сервер | Відповідає HTML-вмісту, наведеному після порожнього рядка. |

> Рядок наводять на кожне поле, яке реально надійшло. Зайві рядки вилучають, за потреби додають нові. Поле, походження якого встановити не вдалося, зазначають із позначкою «не визначено» та поясненням утруднення.

---

## Частина D. Висновки

Обсяг — 150–300 слів. Висновки спираються на власні спостереження.

**D.1.** Що з поведінки сервера виявилося неочевидним або несподіваним. Конкретно, з посиланням на рядок виводу.

Напевно більш всього було неочевидно в технічному плані. Деякі команди декілько разів не працювали, через що доводилося стрибати між PowerShell та Ubuntu, можливо я щось неправильно робив або розумів.

**D.2.** Яке з полів заголовка викликало найбільше утруднення при визначенні походження (частина B) та з якої причини.

Найбільше труднощів викликало визначення походження поля `Date`. Воно містить дату й час відповіді, але за самим рядком неможливо встановити, чи його додав сервер, чи проміжний вузол. Тому я зазначив його походження як (не визначено).

**D.3.** Яке питання залишилося без відповіді після виконання роботи.

Чому рядок виводу був такий довгий без цих команд
($r -split "`r`n`r`n")[0]          # лише статусний рядок і заголовки
"Довжина тіла: " + ($r.Length - ($r -split "`r`n`r`n")[0].Length)
$r | Out-File -Encoding utf8 a32_full.txt   # повний дамп, якщо знадобиться

---

## Контрольні питання

**1.** У завданні A.1 сервер не надсилав відповіді, доки не було введено порожній рядок. Чим це зумовлено?

Це зумовлено тим, що порожній рядок позначає кінець HTTP-запиту. Поки сервер не отримує його, він очікує продовження запиту і не надсилає відповідь.

**2.** Порівняйте результати завдань A.1, A.2 та A.3.1–A.3.3 (таблиця Додатка Д). За яких значень поля `Host` і за якої версії протоколу сервер обслуговує запит, а за яких — ні? Яку задачу розв'язує поле `Host`? Відповідь має посилатися на конкретні рядки ваших виводів.

У A.1 запит із `Host: tnpu.edu.ua` отримав відповідь `301 Moved Permanently`. У A.2 запит HTTP/1.1 без `Host` отримав `400 Bad Request`. Натомість у A.3.1 сервер відповів `200 OK` на `Host: knu.ua`, у A.3.2 — `200 OK` на `Host: opism-pr02.invalid`, а в A.3.3 — `200 OK` на запит HTTP/1.0 без `Host`.

**3.** Скільки відповідей надійшло у завданні A.4 і з якими кодами стану? Чи залежить відповідь сервера на порту 80 від запитаного шляху — і що це говорить про роль цього сервера? Якщо надійшла одна відповідь, знайдіть у ній поле заголовка, яке це пояснює, або зазначте, що такого поля немає. Якщо надійшло дві — що це означає для клієнтської програми, яка завантажує сторінку з великою кількістю вкладених ресурсів?

У A.4 надійшли дві відповіді, обидві з кодом `301 Moved Permanently`. Перша перенаправляє шлях `/opism-pr02-12345` на `https://tnpu.edu.ua/opism-pr02-12345`, а друга — шлях `/` на `https://tnpu.edu.ua/`. Отже, сервер на порту 80 перенаправляє на HTTPS незалежно від запитаного шляху, зберігаючи шлях у новій адресі. Клієнт може надіслати кілька запитів через одне HTTP/1.1-з'єднання й отримати окрему відповідь на кожен для сторінки з вкладеними ресурсами це дає змогу повторно використовувати з'єднання, а не встановлювати нове для кожного запиту.

**4.** Які поля заголовка програма `curl` додала самостійно (завдання A.5)? Ці поля не є обов'язковими — сервер відповів і без них у завданні A.1. З якою метою їх додано?

У виводі `curl` надіслав поля `User-Agent: curl/8.5.0` і `Accept: */*`, яких не було в ручному запиті A.1. `User-Agent` повідомляє серверу, якою клієнтською програмою надіслано запит, а `Accept` вказує, які типи вмісту клієнт готовий прийняти.

**5.** За якими ознаками у вашому виводі виявляється присутність проміжного вузла? Якщо таких ознак не виявлено, поясніть, що з цього випливає.

У моїх виводах не виявлено явних ознак присутності проміжного вузла. Заголовки містять інформацію про сервер, але за ними неможливо встановити, чи проходила відповідь через посередника. Тому за результатами цієї роботи підтвердити наявність або відсутність проміжного вузла не можна.

**6.** Три рядки, про які не йшлося на лекції, наведено в **Додатку В**.

---

## Додаток В. Відповіді на питання 6

| № | Рядок виводу | Джерело (номер завдання) |
|---|---|---|
| 1 | X-Powered-By: PHP/5.6.40 | A.3.3 |
| 2 | P3P: CP="NOI ADM DEV PSAi COM NAV OUR OTRo STP IND DEM" | A.3.3 |
| 3 | Last-Modified: Mon, 07 Dec 2026 12:35:46 GMT | A.3.3|

---

## Додаток Д. Зведення результатів завдання A.3

**Вузол, з яким установлювалося з'єднання (у всіх пробах однаковий):**

| Проба | Значення поля `Host` | Версія | Код стану | Обсяг тіла відповіді | Збігається з A.1 (так / ні) |
|---|---|---|---|---|---|
| A.1 (вихідна) | `tnpu.edu.ua` | 1.1 | `HTTP/1.1 301 Moved Permanently` | 228 | — |
| A.2 | поле відсутнє | 1.1 | `HTTP/1.1 400 Bad Request` | 226 | Ні |
| A.3.1 | `knu.ua` | 1.1 | `HTTP/1.1 200 OK` | 1334184 | Ні |
| A.3.2 | `opism-pr02.invalid` | 1.1 | `HTTP/1.1 200 OK` | 1334184 | Ні |
| A.3.3 | поле відсутнє | 1.0 | `HTTP/1.1 200 OK` | 1334184 | Ні |

**Висновок за таблицею (2–4 речення):** що саме змінювалося у запиті від проби до проби і як на це реагував сервер.

У завданнях постійно змінювався хост, від чого поверталися різні коди(3 відповіді з кодом 200 та 1 з кодом 400 та 301)

---

## Декларування використання технологій штучного інтелекту

Для цієї роботи встановлено **рівень Р3 — ШІ як співвиконавець**.

Виводи команд частини A не можуть бути згенеровані та мають бути отримані внаслідок фактичного виконання команд.

**Чи використовувалися технології ШІ під час виконання роботи:** <ні>

