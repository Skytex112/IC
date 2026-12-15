<!--
Бланк звіту до лабораторної роботи «TLS та сертифікати».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота 2. TLS та сертифікати

| Поле | Значення |
|---|---|
| ПІБ | Білоусов Микола Вікторович |
| Група | ІПЗ-2.01 |
| Ідентифікатор | s02 |
| Дата виконання | 14.12.2026|
| Середовище | GitHub Codespaces |
| Версія OpenSSL | OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024) |

## Параметри варіанта

<!-- Переписати з картки stand/cards/<id>.md. -->

| Параметр | Значення |
|---|---|
| Віддалений сервер | cdn.s02.lab |
| Імена для сертифіката | `www.s02.lab`, `docs.s02.lab` |
| Ваш сервер (IP) | 10.53.1.1 |

<!-- Якщо стенд перезапускався під час роботи, вказати, після якого завдання. -->

## Завдання 1. HTTP і HTTPS у дампі трафіку

Вивід кроку 1.1:

```
root@s02:/# cd /lab/work
timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 80' > t1-http.txt &
sleep 1; curl -s http://cdn.s02.lab/; wait
grep -a -E 'GET /|Host:|server: web' t1-http.txt
[1] 42
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: cdn.s02.lab
SNI: 
protocol: HTTP/1.1 
client: 10.53.1.1
10 packets captured
10 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 80' > t1-http.txt
12:59:41.844163 IP 10.53.1.1.39458 > 10.53.0.80.80: Flags [P.], seq 1:75, ack 1, win 502, options [nop,nop,TS val 110207278 ecr 4123317950], length 74: HTTP: GET / HTTP/1.1
........GET / HTTP/1.1
Host: cdn.s02.lab
server: web
Host: cdn.s02.lab
```

Вивід кроку 1.2:

```
root@s02:/lab/work# timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t1-https.txt &
sleep 1; curl -s --cacert $STAND_CA https://cdn.s02.lab/; wait
grep -a -c -E 'GET /|server: web' t1-https.txt
grep -a -o 'cdn.s02.lab' t1-https.txt | wc -l
[1] 48
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: cdn.s02.lab
SNI: cdn.s02.lab
protocol: HTTP/2.0 TLSv1.3
client: 10.53.1.1
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t1-https.txt
0
1
```

| Що шукали в дампі | HTTP | HTTPS |
|---|---|---|
| рядок запиту `GET /` | GET / HTTP/1.1 (знайдено) | не знайдено (0 / зашифровано) |
| заголовок `Host` | cdn.s02.lab (знайдено) | не знайдено (0 / зашифровано) |
| тіло відповіді (`server: web`) | web (знайдено) | не знайдено (0 / зашифровано) |
| ім'я віддаленого сервера (кількість входжень) | 2 (знайдено) | 1 (знайдено в SNI) |

1. У якому повідомленні і в якому полі передається ім'я сервера, яке видно в дампі HTTPS?
Ім'я сервера передається в повідомленні ClientHello під час TLS-рукостискання, у розширенні SNI

2. Чому рядок `SNI:` у відповіді сервера порожній для HTTP і заповнений для HTTPS?
Тому що HTTP не використовує TLS-рукостискання, а отже, не передає розширення SNI. HTTPS використовує TLS, під час якого клієнт передає ім'я сервера через SNI.

3. Рядок `protocol:` показує HTTP/1.1 для запиту по HTTP і HTTP/2.0 для запиту по HTTPS, хоча обидва запити виконано однією командою `curl` без додаткових ключів. Що визначило версію HTTP у другому випадку?
Версію HTTP визначив механізм ALPN (Application-Layer Protocol Negotiation) під час TLS-рукостискання. Клієнт curl запропонував підтримувані протоколи, а сервер cdn.s02.lab вибрав HTTP/2.0.

## Завдання 2. Рукостискання по записах

Вивід кроку 2.1 (TLS 1.3):

```
root@s02:/lab/work# openssl s_client -connect cdn.s02.lab:443 -servername cdn.s02.lab -alpn h2,http/1.1 \
  -CAfile $STAND_CA -trace </dev/null > t2-13.txt 2>&1
grep -a -E '^(Sent|Received) Record|Content Type|^    [A-Z][A-Za-z]+, Length' t2-13.txt
grep -a -E '^(ALPN|New,)|Verify return' t2-13.txt
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=322
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=118
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    EncryptedExtensions, Length=15
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Certificate, Length=972
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    CertificateVerify, Length=74
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Alert (21)
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 0 (ok)
```

Вивід кроку 2.2 (TLS 1.2):

```
root@s02:/lab/work# openssl s_client -connect cdn.s02.lab:443 -servername cdn.s02.lab -alpn h2,http/1.1 \
  -CAfile $STAND_CA -tls1_2 -trace </dev/null > t2-12.txt 2>&1
grep -a -E '^(Sent|Received) Record|Content Type|^    [A-Z][A-Za-z]+, Length' t2-12.txt
grep -a -E '^(ALPN|New,)|Verify return' t2-12.txt
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=217
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=74
Received Record
  Content Type = Handshake (22)
    Certificate, Length=967
Received Record
  Content Type = Handshake (22)
    ServerKeyExchange, Length=111
Received Record
  Content Type = Handshake (22)
    ServerHelloDone, Length=0
Sent Record
  Content Type = Handshake (22)
    ClientKeyExchange, Length=33
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = Handshake (22)
    NewSessionTicket, Length=214
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = ApplicationData (23)
Sent Record
  Content Type = Alert (21)
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
ALPN protocol: h2
    Verify return code: 0 (ok)
```

<!-- Один рядок на кожен запис з виводу 2.1, у тому самому порядку. Напрям: К→С або С→К. -->

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
|---|---|---|---|---|---|
| 1 | К→С | Handshake (22) | - | ClientHello | 322 |
| 2 | С→К | Handshake (22) | - | ServerHello | 118 |
| 3 | С→К | ChangeCipherSpec (20) | - | - | - |
| 4 | С→К | ApplicationData (23) | Handshake (22) | EncryptedExtensions | 15 |
| 5 | С→К | ApplicationData (23) | Handshake (22) | Certificate | 972 |
| 6 | С→К | ApplicationData (23) | Handshake (22) | CertificateVerify | 74 |
| 7 | С→К | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 8 | К→С | ChangeCipherSpec (20) | - | - | - |
| 9 | К→С | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 10 | К→С | ApplicationData (23) | Alert (21) | - | - |

Вивід кроків 2.3 і 2.4:

```
root@s02:/lab/work# grep -a -A3 'extension_type=server_name' t2-13.txt | head -4
        extension_type=server_name(0), length=16
          0000 - 00 0e 00 00 0b 63 64 6e-2e 73 30 32 2e 6c 61   .....cdn.s02.la
          000f - 62                                             b
        extension_type=ec_point_formats(11), length=4
root@s02:/lab/work# for v in 1.3 1.2; do
  timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt &
  sleep 1; curl -s -o /dev/null --tlsv1.2 --tls-max $v --cacert $STAND_CA https://cdn.s02.lab/; wait
  echo "TLS $v: $(grep -a -c 'OPISM Stand Intermediate' t2-dump-$v.txt)"
done
[1] 64
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
23 packets captured
23 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.3: 0
[1] 70
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
21 packets captured
21 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.2: 2
```

| Показник | TLS 1.3 | TLS 1.2 |
|---|---|---|
| Довжина ClientHello, байт | 322 | 217 |
| Номер першого запису, тип якого спостерігач не бачить | 4 (EncryptedExtensions) | 8 (Finished) |
| Кількість RTT від ClientHello до першого HTTP-запиту | 1 RTT | 2 RTT |
| Чи видно сертифікат у дампі (результат 2.4) | ні (0) | так (2) |
| Обраний протокол ALPN | h2 | h2 |

1. За якими рядками виводу 2.1 визначено, з якого запису починається шифрування? Що бачить спостерігач замість типу кожного наступного запису?
За рядком Content Type = ApplicationData (23) та появою Inner Content Type = Handshake (22) у 4-му записі (EncryptedExtensions) визначаємо, що починається передача зашифрованих даних. Спостерігач бачить лише зовнішній тип ApplicationData (23), але не може визначити внутрішній тип повідомлення.
2. Чому ClientHello у TLS 1.3 довший, ніж у TLS 1.2? Назвіть розширення, яке за рахунок цього скорочує рукостискання на один RTT.
ClientHello у TLS 1.3 (322 байти проти 217 байтів у TLS 1.2) містить більше розширень, зокрема supported_versions та key_share. Розширення key_share дозволяє одразу передати ключові параметри, завдяки чому рукостискання скорочується на один RTT.
3. Довжина розширення `server_name` у виводі 2.3 становить 17 байт для імені з 12 символів. З яких частин складається це значення і яким воно буде для вашого імені?
Довжина складається з 2 байтів довжини списку імен, 1 байта типу імені, 2 байтів довжини домену та байтів самого імені (5 + N). Для cdn.s02.lab (11 символів) довжина становить 16 байтів (для www.s02.lab — також 16 байтів, для docs.s02.lab — 17 байтів).
4. Навіщо в TLS 1.3 передається запис ChangeCipherSpec, якщо в рукостисканні він нічого не змінює?
Запис ChangeCipherSpec у TLS 1.3 передається для сумісності зі старими мережевими пристроями (middleboxes). Він є фіктивним і не змінює стан шифрування під час рукостискання.
## Завдання 3. Сертифікат для власного сервера

Вивід кроків 3.1 і 3.2:

```
root@s02:/lab/work# acme-root
openssl x509 -in /lab/tls/acme-root.crt -noout -subject -dates
збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 7b5afd
notBefore=Dec 14 12:48:31 2026 GMT
notAfter=Dec 14 12:48:31 2056 GMT

root@s02:/lab/work# curl -sS --cacert /lab/tls/acme-root.crt https://www.s02.lab/
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

Вивід кроку 3.3 (останні рядки `lego` і рядки журналу nginx):

```
root@s02:/lab/work# lego --server $ACME_DIR --email admin@s02.lab --accept-tos --path /lab/work/lego \
  --http --http.webroot /var/www/acme \
  --domains www.s02.lab --domains docs.s02.lab run --no-bundle
grep acme-challenge /var/log/nginx/access.log
2026/12/14 13:25:24 No key found for account admin@s02.lab. Generating a P256 key.
2026/12/14 13:25:24 Saved key to /lab/work/lego/accounts/ca.lab_14000/admin@s02.lab/keys/admin@s02.lab.key
2026/12/14 13:25:24 [INFO] acme: Registering account for admin@s02.lab
!!!! HEADS UP !!!!

Your account credentials have been saved in your Let's Encrypt
configuration directory at "/lab/work/lego/accounts".

You should make a secure backup of this folder now. This
configuration directory will also contain certificates and
private keys obtained from Let's Encrypt so making regular
backups of this folder is ideal.
2026/12/14 13:25:24 [INFO] [www.s02.lab, docs.s02.lab] acme: Obtaining SAN certificate
2026/12/14 13:25:24 [INFO] [www.s02.lab] AuthURL: https://ca.lab:14000/authZ/CSNf1A1VCzWWdSBJyVhEC0xeHGkjkFOOkwabPQ-c6o0
2026/12/14 13:25:24 [INFO] [docs.s02.lab] AuthURL: https://ca.lab:14000/authZ/7lFbplLwN0eBCW7UR7EKuxMv8yW411wa35XCO9liicU
2026/12/14 13:25:24 [INFO] [www.s02.lab] acme: Could not find solver for: tls-alpn-01
2026/12/14 13:25:24 [INFO] [www.s02.lab] acme: use http-01 solver
2026/12/14 13:25:24 [INFO] [docs.s02.lab] acme: Could not find solver for: tls-alpn-01
2026/12/14 13:25:24 [INFO] [docs.s02.lab] acme: use http-01 solver
2026/12/14 13:25:24 [INFO] [www.s02.lab] acme: Trying to solve HTTP-01
2026/12/14 13:25:29 [INFO] [www.s02.lab] The server validated our request
2026/12/14 13:25:29 [INFO] [docs.s02.lab] acme: Trying to solve HTTP-01
2026/12/14 13:25:31 [INFO] [docs.s02.lab] The server validated our request
2026/12/14 13:25:31 [INFO] [www.s02.lab, docs.s02.lab] acme: Validations succeeded; requesting certificates
2026/12/14 13:25:31 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/14 13:25:32 [INFO] [www.s02.lab] Server responded with a certificate.
10.53.0.10 - - [14/Dec/2026:13:25:24 +0000] "GET /.well-known/acme-challenge/fDJwholimArwlwMVVUS4Loh7wtkGD8sYuTGV4TV_GFQ HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [14/Dec/2026:13:25:24 +0000] "GET /.well-known/acme-challenge/fDJwholimArwlwMVVUS4Loh7wtkGD8sYuTGV4TV_GFQ HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [14/Dec/2026:13:25:24 +0000] "GET /.well-known/acme-challenge/fDJwholimArwlwMVVUS4Loh7wtkGD8sYuTGV4TV_GFQ HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [14/Dec/2026:13:25:29 +0000] "GET /.well-known/acme-challenge/7gi0wDCay9CFO_QyzH_2gr5Btl13ntZcb3vW-Hdt3tc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [14/Dec/2026:13:25:29 +0000] "GET /.well-known/acme-challenge/7gi0wDCay9CFO_QyzH_2gr5Btl13ntZcb3vW-Hdt3tc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [14/Dec/2026:13:25:29 +0000] "GET /.well-known/acme-challenge/7gi0wDCay9CFO_QyzH_2gr5Btl13ntZcb3vW-Hdt3tc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
```

Вивід кроку 3.4:

```
root@s02:/lab/work# cd /lab/work/lego/certificates
openssl x509 -in www.s02.lab.crt -noout -subject -issuer -dates -serial -ext subjectAltName
openssl x509 -in www.s02.lab.issuer.crt -noout -subject -issuer
subject=CN = www.s02.lab
issuer=CN = Pebble Intermediate CA 705da0
notBefore=Dec 14 13:25:31 2026 GMT
notAfter=Dec 14 13:25:30 2031 GMT
serial=3753F8D7C7D2EA77
X509v3 Subject Alternative Name: 
    DNS:www.s02.lab, DNS:docs.s02.lab
subject=CN = Pebble Intermediate CA 705da0
issuer=CN = Pebble Root CA 7b5afd
```

Вивід кроку 3.5:

```
root@s02:/lab/work/lego/certificates# cp www.s02.lab.crt /lab/tls/server.crt
cp www.s02.lab.key /lab/tls/server.key
web-reload
curl -sS --cacert /lab/tls/acme-root.crt https://www.s02.lab/
openssl s_client -connect www.s02.lab:443 -servername www.s02.lab -CAfile /lab/tls/acme-root.crt \
  </dev/null 2>/dev/null | sed -n '/^Certificate chain/,/^---/p;/^Verify return code/p'
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/14 13:27:23 [notice] 93#93: signal process started
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
Certificate chain
 0 s:CN = www.s02.lab
   i:CN = Pebble Intermediate CA 705da0
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 14 13:25:31 2026 GMT; NotAfter: Dec 14 13:25:30 2031 GMT
---
Verify return code: 21 (unable to verify the first certificate)
```

Вивід кроку 3.6:

```
root@s02:/lab/work/lego/certificates# cat www.s02.lab.crt www.s02.lab.issuer.crt > /lab/tls/server.crt
web-reload
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/14 13:29:29 [notice] 101#101: signal process started
```

| Параметр | Значення |
|---|---|
| Видавець сертифіката сервера | CN = Pebble Intermediate CA 705da0 |
| Видавець сертифіката видавця | CN = Pebble Root CA 7b5afd |
| Імена в SAN | DNS:www.s02.lab, DNS:docs.s02.lab |
| Строк дії (від – до) | Dec 14 13:25:31 2026 GMT – Dec 14 13:25:30 2031 GMT |
| Тип ключа сервера і алгоритм підпису | id-ecPublicKey, 256 (bit); RSA-SHA256 |
| Кількість сертифікатів, які надсилає сервер, у кроці 3.5 і в кроці 3.6 | 3.5 - 1 (лише сертифікат сервера); 3.6 - 2 (сертифікат сервера + сертифікат проміжного видавця)|

1. Хто і як перевірив, що ви контролюєте обидва імена? Вкажіть рядки виводу, які це підтверджують.
Центр сертифікації Pebble перевірив контроль над обома доменами за допомогою HTTP-01 challenge. У журналі nginx є запити від 10.53.0.10 до /.well-known/acme-challenge/ зі статусом 200:У виводі lego також є рядки The server validated our request для www.s02.lab і docs.s02.lab
2. Чому в кроці 3.5 перевірка не пройшла, хоча корінь центру сертифікації вказано в `--cacert`, а сертифікат виданий правильно?
Перевірка не пройшла, оскільки сервер надсилав лише власний сертифікат, без проміжного сертифіката видавця. Тому клієнт не міг побудувати повний ланцюжок довіри до кореневого сертифіката.
3. У виводі ланцюжка для сертифіката сервера вказано `id-ecPublicKey` і `RSA-SHA256`. Що означає кожне з цих значень і чому вони не суперечать одне одному?
id-ecPublicKey означає, що відкритий ключ сервера використовує алгоритм еліптичних кривих. RSA-SHA256 означає, що сертифікат підписаний проміжним видавцем за допомогою RSA та хеш-функції SHA-256. Вони не суперечать одне одному, оскільки описують різні криптографічні сутності.
4. Що станеться з перевіркою вашого сервера після перезапуску стенда і чому? Що в реальній інфраструктурі відповідає цій ситуації?
Після перезапуску стенда перевірка не пройде, оскільки Pebble створить новий кореневий сертифікат, якому клієнт ще не довіряє. У реальній інфраструктурі подібна ситуація виникає під час заміни, ротації або відкликання кореневого/проміжного сертифіката центру сертифікації.
## Завдання 4. Діагностика несправностей

Вивід кроку 4.1:

```
root@s02:/lab/work/lego/certificates# cat www.s02.lab.crt www.s02.lab.issuer.crt > /lab/tls/server.crt
web-reload
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/14 13:29:29 [notice] 101#101: signal process started
root@s02:/lab/work/lego/certificates# for i in 1 2 3 4 5; do
  n=f$i.s02.lab; echo "=== $n"
  curl -sS --cacert $STAND_CA https://$n/ 2>&1 | head -1
  openssl s_client -connect $n:443 -servername $n -CAfile $STAND_CA </dev/null 2>/dev/null \
    | sed -n '/^Certificate chain/,/^---/p;/^Verify return code/p' | grep -v PKEY
done
=== f1.s02.lab
server: web, f1
Certificate chain
 0 s:CN = f1.s02.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 14 12:48:30 2026 GMT; NotAfter: Mar 14 12:48:30 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 14 12:48:29 2026 GMT; NotAfter: Dec 13 12:48:29 2031 GMT
---
Verify return code: 0 (ok)
=== f2.s02.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f2.s02.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 14 12:48:30 2026 GMT; NotAfter: Mar 14 12:48:30 2027 GMT
---
Verify return code: 21 (unable to verify the first certificate)
=== f3.s02.lab
curl: (60) SSL certificate problem: self-signed certificate
Certificate chain
 0 s:CN = f3.s02.lab
   i:CN = f3.s02.lab
   v:NotBefore: Dec 14 12:48:30 2026 GMT; NotAfter: Mar 14 12:48:30 2027 GMT
---
Verify return code: 18 (self-signed certificate)
=== f4.s02.lab
curl: (60) SSL certificate problem: certificate has expired
Certificate chain
 0 s:CN = f4.s02.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: May 28 12:48:30 2026 GMT; NotAfter: Nov 24 12:48:30 2026 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 14 12:48:29 2026 GMT; NotAfter: Dec 13 12:48:29 2031 GMT
---
Verify return code: 10 (certificate has expired)
=== f5.s02.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f5.s02.lab
   i:O = Foreign Org, CN = Foreign Intermediate CA
   v:NotBefore: Dec 14 12:48:30 2026 GMT; NotAfter: Mar 14 12:48:30 2027 GMT
 1 s:O = Foreign Org, CN = Foreign Intermediate CA
   i:O = Foreign Org, CN = Foreign Root CA
   v:NotBefore: Dec 14 12:48:29 2026 GMT; NotAfter: Dec 13 12:48:29 2031 GMT
---
Verify return code: 20 (unable to get local issuer certificate)
```

| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
|---|---|---|---|---|---|
| f1 | Помилки немає | 0 | Усі перевірки пройшли успішно | Verify return code: 0 (ok) | Нічого змінювати не потрібно. |
| f2 | unable to get local issuer certificate | 21 | Перевірка ланцюжка довіри: неповний ланцюжок (відсутній проміжний сертифікат) | Verify return code: 21 (unable to verify the first certificate) | Додати проміжний сертифікат видавця (OPISM Stand Intermediate CA) у файл сертифіката сервера. |
| f3 | self-signed certificate | 18 | Перевірка довіри до сертифіката | Verify return code: 18 (self-signed certificate) | Отримати сертифікат від довіреного центру сертифікації (CA). |
| f4 | certificate has expired | 10 | Перевірка терміну дії сертифіката | Verify return code: 10 (certificate has expired) | Замінити прострочений сертифікат на новий. |
| f5 | unable to get local issuer certificate | 20 | Перевірка ланцюжка довіри: кореневий CA не є довіреним | Verify return code: 20 (unable to get local issuer certificate) | Отримати сертифікат від довіреного CA або налаштувати довірений ланцюжок сертифікатів. |

1. Для сервера з помилкою `unable to get local issuer certificate` визначте, яка це несправність: сервер не надсилає проміжний сертифікат чи сертифікат виданий центром, якому клієнт не довіряє. Чим ці дві несправності відрізняються у виводі `openssl s_client`?
Помилка unable to get local issuer certificate означає, що клієнт не може побудувати довірений ланцюжок сертифікатів. У нашому варіанті є обидві ці несправності:
Для f2 сервер не надсилає проміжний сертифікат: у виводі openssl s_client в ланцюжку присутній лише один сертифікат (0 s:CN = f2.s02.lab), і повертається Verify return code: 21 (unable to verify the first certificate).
Для f5 сертифікат виданий недовіреним центром: у виводі openssl s_client присутні два сертифікати, включно з Foreign Intermediate CA, але його кореневий центр (Foreign Root CA) не є довіреним, і повертається Verify return code: 20 (unable to get local issuer certificate).
2. Якщо серед ваших серверів є сервер з невідповідним ім'ям, чому `openssl s_client` повертає для нього `Verify return code: 0 (ok)`, а `curl` повідомляє про помилку? Якщо такого сервера немає, дайте відповідь для загального випадку.
У нашому варіанті сервера з невідповідним ім'ям немає. У загальному випадку openssl s_client за замовчуванням перевіряє ланцюжок сертифікатів, але не перевіряє відповідність імені сервера (без прапорця -verify_hostname). Тому він повертає Verify return code: 0 (ok). Натомість curl додатково перевіряє, чи відповідає ім'я сервера іменам у SAN (або CN) сертифіката, і при розбіжності повідомляє про помилку.
3. Які з п'яти серверів відповіли б на запит `curl -k`? Що при цьому втрачається порівняно з `--cacert`?
На всі п'ять серверів (f1–f5) можна надіслати запит за допомогою curl -k, оскільки цей параметр вимикає перевірку сертифіката. Але при цьому втрачається перевірка автентичності сервера: клієнт більше не може переконатися, що з'єднується саме з потрібним сервером, а не зловмисником.
## Завдання 5. Ціна нового з'єднання

**Прогноз** (записати до вимірювання). Скільки RTT мине до завершення кожного етапу:

| Етап | TLS 1.3, нове з'єднання | TLS 1.2, нове з'єднання | Повторне використання з'єднання |
|---|---|---|---|
| `time_connect` | 2 RTT (1 DNS + 1 TCP) | 2 RTT (1 DNS + 1 TCP) | 0 RTT |
| `time_appconnect` | 3 RTT (1 DNS + 1 TCP + 1 TLS) | 4 RTT (1 DNS + 1 TCP + 2 TLS) | 0 RTT |
| `time_starttransfer` | 4 RTT (3 на з'єднання + 1 HTTP) | 5 RTT (4 на з'єднання + 1 HTTP) | 1 RTT (лише HTTP-запит/відповідь) |

Вивід кроків 5.2 і 5.3:

```
root@s02:/lab/work/lego/certificates# F='%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total} %{http_version} %{num_connects}\n'
U=https://cdn.s02.lab/
for i in 1 2 3; do curl -s -o /dev/null --cacert $STAND_CA -w "$F" $U; done
for i in 1 2 3; do curl -s -o /dev/null --tls-max 1.2 --cacert $STAND_CA -w "$F" $U; done
0.091363 0.136554 0.184809 0.230089 0.230142 2 1
0.045480 0.090619 0.138937 0.185073 0.185123 2 1
0.045488 0.090663 0.140291 0.185900 0.185971 2 1
0.045522 0.090657 0.186324 0.231719 0.231788 2 1
0.045471 0.090599 0.183955 0.229261 0.229339 2 1
0.045555 0.090683 0.183992 0.229347 0.229409 2 1
root@s02:/lab/work/lego/certificates# curl -s --cacert $STAND_CA -w "$F" -o /dev/null $U -o /dev/null $U -o /dev/null $U
0.045453 0.090836 0.139033 0.184393 0.184444 2 1
0.000017 0.000000 0.000000 0.045367 0.045425 2 0
0.000019 0.000000 0.000000 0.045350 0.045404 2 0
```

<!-- Значення в мілісекундах. Для нових з'єднань — медіана трьох вимірювань. -->

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
|---|---|---|---|---|---|---|
| TLS 1.3, нове | 45.49 | 90.66 | 140.29 | 185.90 | 185.97 | 1 |
| TLS 1.2, нове | 45.52 | 90.66 | 183.99 | 229.35 | 229.41 | 1 |
| 5.3, перший запит | 45.45 | 90.84 | 139.03 | 184.39 | 184.44 | 1 |
| 5.3, другий запит | 0.02 | 0.00 | 0.00 | 45.37 | 45.43 | 0 |
| 5.3, третій запит | 0.02 | 0.00 | 0.00 | 45.35 | 45.40 | 0 |

RTT, визначений вимірюванням, і з якого значення його визначено:
Виміряний RTT становить приблизно 45,4 мс (визначено зі значення time_starttransfer для повторних запитів у пункті 5.3, а також із різниці між сусідніми етапами з'єднання). DNS-пошук займає близько 1 RTT, а встановлення TCP — 2 RTT разом із DNS. Для TLS 1.3 time_appconnect становить приблизно 3 RTT, для TLS 1.2 — 4 RTT. Час time_starttransfer становить відповідно 4 і 5 RTT. При повторному використанні з'єднання TCP і TLS не встановлюються заново, тому time_starttransfer становить приблизно 1 RTT. Відхилення пояснюються затримками мережі, криптографічними обчисленнями та обробкою запитів сервером.
1. Виразіть кожне виміряне значення через RTT. Де вимірювання відрізняється від цілого числа RTT і чим це пояснюється?
Час DNS-пошуку (time_namelookup) становить приблизно 1 RTT. Встановлення TCP (time_connect) — приблизно 2 RTT разом із DNS-пошуком, тобто 1 RTT на DNS і 1 RTT на TCP. Для TLS 1.3 time_appconnect становить приблизно 3 RTT разом із DNS і TCP, а для TLS 1.2 — приблизно 4 RTT. time_starttransfer становить відповідно приблизно 4 RTT і 5 RTT разом із DNS, TCP, TLS та очікуванням HTTP-відповіді. При повторному використанні з'єднання time_connect і time_appconnect дорівнюють нулю, а time_starttransfer становить приблизно 1 RTT. Невелике перевищення цілого числа RTT на етапі time_appconnect (особливо у TLS 1.3) пояснюється часом, потрібним на криптографічні операції під час TLS-рукостискання, а також накладними витратами на обробку пакетів.
2. Чому `time_namelookup` не близький до нуля, хоча резолвер уже має ім'я в кеші? За яких умов він був би приблизно вдвічі більшим?
Навіть якщо DNS-резолвер уже має запис у кеші, новому процесу curl все одно потрібно надіслати DNS-запит резолверу й отримати відповідь. Тому час становить приблизно 1 RTT. Приблизно вдвічі більшим (близько 2 RTT) він був би, якби запису не було в кеші резолвера і йому довелося б додатково звертатися до інших (авторитетних) DNS-серверів.
3. Сервіс виконує 200 послідовних запитів до цього сервера. Розрахуйте, скільки часу займе лише очікування мережі, якщо кожен запит встановлює нове з'єднання TLS 1.3, нове з'єднання TLS 1.2 і якщо всі запити йдуть через одне з'єднання.
За RTT = 45,4 мс:Нове з'єднання TLS 1.3 для кожного запиту потребує приблизно 3 RTT (136,2 мс) на один запит, тому 200 запитів займуть 27,24 с (якщо враховувати 1 RTT на DNS для кожного запиту — 4 RTT, або 181,6 мс на запит, це складе 36,32 с).
Нове з'єднання TLS 1.2 потребує приблизно 4 RTT (181,6 мс) на один запит, тому 200 запитів займуть 36,32 с (а з урахуванням 1 RTT на DNS — 5 RTT, або 227,0 мс на запит, це складе 45,40 с).
Якщо всі 200 запитів виконуються через одне з'єднання TLS 1.3, перше встановлення з'єднання займе 2 RTT (90,8 мс), а наступні 200 HTTP-запитів і відповідей по 1 RTT — 9 080,0 мс. Разом це 9 170,8 мс, або приблизно 9,17 с (із початковим DNS-запитом на 1 RTT — 9,22 с). Отже, повторне використання одного з'єднання значно скорочує час очікування мережі.
## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося:

## Декларація використання ШІ

Використовувалися інструменти ШІ: <ні>

