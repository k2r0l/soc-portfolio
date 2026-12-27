„Ćwiczenie, dane fikcyjne”

# Raport: włamanie na srv-web01, 22.12

## Co się stało

Atakujący z adresu 203.0.113.77 odgadł hasło do konta technicznego backup, które miało uprawnienia administratora. Następnie utworzył własne konto svc-update, aby prawdopodobnie zapewnić sobie powrót na serwer.

## Oś czasu

- 02:14:00- początek ataku
- 02:26:24- udane logowanie atakującego na konto backup
- 02:28:01- utworzenie użytkownika svc-update
- 02:36:34- udane logowanie użytkownika svc-update

## Dowody

```
Dec 22 02:26:07 srv-web01 sshd[1486]: Failed password for postgres from 203.0.113.77 port 44909 ssh2
Dec 22 02:26:09 srv-web01 sshd[1487]: Failed password for root from 203.0.113.77 port 54357 ssh2
Dec 22 02:26:15 srv-web01 sshd[1488]: Failed password for invalid user admin from 203.0.113.77 port 42559 ssh2
Dec 22 02:26:24 srv-web01 sshd[1489]: Accepted password for backup from 203.0.113.77 port 58822 ssh2
Dec 22 02:27:05 srv-web01 sudo: backup : TTY=pts/1 ; PWD=/home/backup ; USER=root ; COMMAND=/usr/bin/id
Dec 22 02:28:00 srv-web01 sudo: backup : TTY=pts/1 ; PWD=/home/backup ; USER=root ; COMMAND=/usr/sbin/useradd -m -G sudo svc-update
Dec 22 02:28:01 srv-web01 useradd[1490]: new user: name=svc-update, UID=1007, GID=1007, home=/home/svc-update, shell=/bin/bash
Dec 22 02:36:34 srv-web01 sshd[1491]: Accepted password for svc-update from 203.0.113.77 port 59110 ssh2
```

## Ocena

Prawdziwy atak. Pomyłka pracownika to z reguły 2-3 nieudane próby i koniec, np.:

```
Dec 22 08:12:10 srv-web01 sshd[1284]: Failed password for piotr from 10.0.0.44 port 51514 ssh2
Dec 22 08:12:19 srv-web01 sshd[1285]: Failed password for piotr from 10.0.0.44 port 51514 ssh2
Dec 22 08:12:31 srv-web01 sshd[1286]: Failed password for piotr from 10.0.0.44 port 51514 ssh2
Dec 22 08:12:43 srv-web01 sshd[1287]: Accepted password for piotr from 10.0.0.44 port 51514 ssh2
```

Tu mamy 187 nieudanych prób, wykonywanych co kilka sekund:

```
Dec 22 02:25:18 srv-web01 sshd[1476]: Failed password for invalid user user from 203.0.113.77 port 44099 ssh2
Dec 22 02:25:21 srv-web01 sshd[1477]: Failed password for invalid user admin from 203.0.113.77 port 55824 ssh2
Dec 22 02:25:27 srv-web01 sshd[1478]: Failed password for postgres from 203.0.113.77 port 41692 ssh2
```

Pracownik nie założyłby też konta o nazwie svc-update o 02:28 w nocy, kilka minut po serii nieudanych logowań.

## Zalecenia

1. Odłączenie srv-web01 od sieci (izolacja, bez wyłączania, żeby nie stracić śladów z pamięci)
2. Blokada adresu 203.0.113.77 na firewallu i zakończenie jego sesji
3. Natychmiastowe przeglądanie serwera, logów oraz trwających sesji w poszukiwaniu podejrzanych adresów IP.
4. Blokada podejrzanych użytkowników, następnie zapisanie logów jako dowody, później usunięcie podejrzanych użytkowników.
5. Dodanie podwójnego uwierzytelnienia do logowania lub logowanie kluczem SSH i wyłączenie logowania hasłem aby poprawić bezpieczeństwo.
