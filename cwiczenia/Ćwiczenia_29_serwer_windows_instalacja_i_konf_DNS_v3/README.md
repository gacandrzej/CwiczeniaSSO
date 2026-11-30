# Ćwiczenia 29 -- konfiguracja usługi DNS na Windows serwer

1. Zaloguj się na swoje konto administrator.

1. Sprawdź czy dolna i górna karta sieciowa ma następującą
    konfigurację:
    - ip: 10.9.8.1/26
      - brak bramki,
      - 1 DNS 10.9.8.1
    - ip górnej karty: 172.18.19.2/28
      - bramka: 172.18.19.1,
      - 1 DNS 8.8.8.8
1. Sprawdź ustawienia kart sieciowych w wierszu poleceń:

   ```bash
   ipconfig /all
   route print.
   ```

1. Sprawdź czy jest zainstalowana rola AD i poprawnie skonfigurowana.

1. Sprawdź w Menedżerze Serwera czy jest zainstalowana rola DNS. Jeśli
    tak to przejdź do następnego punktu.

1. W strefie przeszukiwania do przodu dodaj następujące rekordy:
    - hosta ipv4 dla stacji o nazwie pc1
    - alias dla swojego serwera o nazwie ftp
    - poczty o priorytecie 5 i nazwie poczta
    - poczty o priorytecie 12 i nazwie mail
    - hosta ipv6 dla stacji o nazwie pc1
    - srv
      ![image1](media/image1.png)
    - txt
    - inny przez Ciebie wybrany, np. HINFO

      ![image2](media/image2.png)

1. Przetestuj działanie DNS dla dodanych rekordów narzędziem nslookup
    na serwerze i stacji roboczej.

   ```bash
   # Alias serwera 
   nslookup -type=CNAME ftp.zsmeie.abcd 
   ```

   ```bash
   # test poczty 
   nslookup -type=MX poczta.zsmeie.abcd 
   nslookup -type=MX mail.zsmeie.abcd 
   ```

   ```bash
   # test recordu txt 
   nslookup -type=TXT tekstowy1.zsmeie.abcd 
   ```

   ```bash
   # host pc1 dla ipv4
   nslookup -type=A pc1.zsmeie.abcd 
   # host dla ipv6
   nslookup -type=AAAA ipv6.zsmeie.abcd 
   ```

   ```bash
   # rekord startowy strefy
   nslookup -type=SOA zsmeie.abcd
   # Autorytatywne serwery nazw 
   nsllokup -type=NS zsmeie.abcd 
   ```

   ```bash
   # sekord srv
   nslookup -type=SRV _ftp._tcp.zsmeie.abcd 
   # jeśli masz błędną odpowiedź to spróbuj:
   ipconfig /flushdns
   ```

1. Przetestuj działanie dla dodanych rekordów narzędziami:

   ```bash
   nslookup 
   host
   dig
   ```

   na stacji roboczej **ubuntu**.

   ![image3](media/image3.png)

   ```bash
   # pytanie o rekordy txt 
   dig @10.9.8.1 -t txt tekstowy1.zsmeie.abcd 
   # pytanie o rekordy pocztowe
   dig -t MX poczta.zsmeie.abcd 
   ```

1. Dodaj strefę przeszukiwania wstecz.

   ![image5](media/image5.png)

   ![image6](media/image6.png)

   Kolejny krok:

   ![image7](media/image7.png)

1. W strefie przeszukiwania wstecz dodaj następujące rekordy:
   - wskaźnika dla stacji pc1
   - wskaźnika dla twojego serwera
   - alias dla stacji o nazwie twoje_imie
   - alias dla serwera
   - srv
   - txt o nazwie tekstowy2
   - inny przez Ciebie wybrany

1. Przetestuj działanie DNS dla dodanych rekordów narzędziem nslookup
    na serwerze i stacji roboczej.

   ```bash
   nslookup -type=PTR 10.9.8.2 
   ```

   ```bash
   # zapytanie o alias henryk w strefie wstecznej
   nslookup -type=CNAME henryk.8.9.10.in-addr.arpa
   ```

   ![image8](media/image8.png)

   ![image9](media/image9.png)

1. Przetestuj działanie dla dodanych rekordów narzędziami:

   ```bash
   nslookup 
   host
   dig
   ```

   na stacji roboczej **ubuntu**.

   ```bash
   # strefę wsteczną odpytujemy przez -x 
   dig @10.9.8.1 -x 10.9.8.2 
   dig -x 10.9.8.1 
   # o rekord tekstowy 
   dig -t cname henryk.8.9.10.in-addr.arpa 
   dig -t txt tekstowy2.8.9.10.in-addr.arpa  
   ```

   ```bash
   # po dodaniu srv pojawi się _tcp 
   ipconfig /flushdns
   nslookup -type=SRV _ftp._tcp.8.9.10.in-addr.arpa 127.0.0.1
   ```

   ![image10](media/image10.png)

1. Dodaj odpowiednie rekordy tak, aby w przeglądarce działała strona

   [**www.zsmeie.abcd**](http://www.zsmeie.abcd/)

   ![image11](media/image11.png)

   ![image12](media/image12.png)

1. Usuń strefę przeszukiwania **wstecznego.**

1. Usuń dodane przez Ciebie rekordy w strefie przeszukiwania do przodu.

1. Druga osoba wykonuje powyższe ćwiczenia.

1. Koniec. 🔚

---

Zadania egzaminacyjne dla DNS:

| rok  | miesiąc  | nr. zadania | witryna |
|:----:|:--------:|:-----------:|:-------:|
| 2022 | czerwiec | 2           | ???     |
| 2025 | styczeń  | 9           | record www     |

---
