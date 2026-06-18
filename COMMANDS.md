# 📋 Lista komend / Command List

> 🇵🇱 Polskie opisy komend dostępne przez `/pomoc` i `/pomoc-admin`
> 🇬🇧 English descriptions available via `/help` and `/help-admin`

---

## 💰 Ekonomia / Economy

| Komenda | Opis |
|---|---|
| `/pracuj` | Zarabiaj pieniądze do portfela |
| `/okradnij <@osoba>` | Spróbuj okraść innego gracza |
| `/kasyno <kwota>` | Postaw zakład w kasynie |
| `/wplac <kwota\|all>` | Wpłać pieniądze z portfela do banku |
| `/wyplac <kwota\|all>` | Wypłać pieniądze z banku do portfela |
| `/saldo` | Sprawdź saldo portfela i banku |
| `/sklep [rola]` | Przeglądaj lub kup role w sklepie |
| `/przelej <@osoba> <kwota>` | Wyślij pieniądze innemu graczowi |
| `/top-pieniadzy` | Ranking najbogatszych graczy |
| `/zbierz-dochod` | Odbierz dzienny dochód |

---

## 🏢 Firmy / Companies

| Komenda | Opis |
|---|---|
| `/firma lista` | Lista dostępnych firm na serwerze |
| `/firma kup <nazwa>` | Kup firmę |
| `/firma moja` | Panel Twojej firmy |
| `/firma zaplac <nazwa> <kwota>` | Zapłać wybranej firmie |
| `/firma saldo` | Sprawdź saldo firmy |
| `/firma edytuj [nowa_nazwa] [opis]` | Edytuj nazwę lub opis firmy *(właściciel)* |
| `/firma ustaw_cene <nazwa> <cena>` | Ustaw cenę sprzedaży firmy *(właściciel)* |
| `/firma sprzedaz <nazwa> <dostepna>` | Włącz/wyłącz możliwość kupna *(właściciel)* |
| `/firma zatrudnij <@user>` | Zatrudnij pracownika *(właściciel)* |
| `/firma zwolnij <@user>` | Zwolnij pracownika *(właściciel)* |
| `/firma wyplata <@pracownik> <kwota>` | Wypłać pracownikowi *(właściciel)* |

---

## 📈 Poziomy / Levels

| Komenda | Opis |
|---|---|
| `/level [@użytkownik]` | Sprawdź poziom, XP i pozycję w rankingu |
| `/top-level` | Ranking graczy z najwyższym poziomem |

---

## 📑 Dokumenty i pojazdy / Documents & Vehicles

| Komenda | Opis |
|---|---|
| `/dowod` | Generuj dowód osobisty RP |
| `/zakup-pojazdu <imię> <pojazd> <kolor> <paliwo> <@discord>` | Dodaj informacje o zakupie pojazdu |
| `/rejestracja-pojazdu <imię> <@discord> <marka> <model> <kolor> <rejestracja>` | Zarejestruj pojazd |

---

## 👮 Policja / Police

| Komenda | Opis |
|---|---|
| `/mandat <@user> <kwota> <powód> [prawo_jazdy] [punkty_karne]` | Wystaw mandat *(policjanci)* |
| `/splac <numer_mandatu> [kwota]` | Spłać mandat |
| `/moje-mandaty [@użytkownik]` | Sprawdź mandaty |
| `/lista-policjantow` | Lista wszystkich policjantów |

---

## 🚗 Prawo Jazdy / Driver's License

| Komenda | Opis |
|---|---|
| `/prawo-jazdy <@user> <kategoria> <imię> [...]` | Wystaw prawo jazdy *(egzaminatorzy)* |
| `/cofnij-prawo-jazdy <@user> [kategoria] [powód]` | Cofa prawo jazdy *(egzaminatorzy)* |
| `/moje-prawo-jazdy [@użytkownik]` | Sprawdź prawa jazdy |
| `/lista-egzaminatorow` | Lista wszystkich egzaminatorów |

---

## 🔫 Pozwolenie na Broń / Firearms Permit

| Komenda | Opis |
|---|---|
| `/pozwolenie-na-bron <@user> <typ>` | Wystaw pozwolenie na broń *(Komendanci)* |
| `/cofnij-pozwolenie <@user> [typ] [powód]` | Cofa pozwolenie *(Komendanci)* |
| `/moje-pozwolenie [@użytkownik]` | Sprawdź pozwolenia |
| `/lista-komendantow` | Lista wszystkich Komendantów Policji |

---

## 🎭 RolePlay

| Komenda | Opis |
|---|---|
| `/me <akcja>` | Wykonaj akcję swoją postacią |
| `/do <opis>` | Opisz sytuację lub otoczenie |
| `/ooc <tekst>` | Wyślij wiadomość poza rolą (OOC) |
| `/try <akcja>` | Losowy wynik akcji RP — 50/50 |
| `/hug <@osoba>` | Przytul gracza |
| `/slap <@osoba>` | Uderz gracza |
| `/kiss <@osoba>` | Pocałuj gracza |
| `/trade <@osoba> <przedmiot>` | Przekaż przedmiot graczowi |

---

## 📌 Inne / Other

| Komenda | Opis |
|---|---|
| `/ciekawostka` | Losowa ciekawostka |
| `/cytat` | Losowy cytat |
| `/ping` | Ping bota |
| `/report-bug-bot <typ> <opis>` | Wyślij raport o błędzie |
| `/kpn <wybór>` | Kamień, papier, nożyce z botem |
| `/kolko-i-krzyzyk` | Kółko i krzyżyk z graczem |
| `/zarty` | Losowy żart |
| `/losowy-memy-dnia <kategoria>` | Losowy mem dnia |
| `/kolo-fortuny <opcje>` | Koło fortuny |
| `/przypomnienie <czas> <treść>` | Ustaw przypomnienie |
| `/server-informacje` | Informacje o serwerze |
| `/uzytkownik-informacje [@user]` | Informacje o użytkowniku |
| `/nie-zjedz-zlego-cukierka [@przeciwnik]` | Minigra — zatrute cukierki |
| `/zagraj-w-butelke [@przeciwnik]` | Minigra — butelka |

---

## 🛡️ Administracja / Administration
> Komendy dostępne tylko dla administratorów serwera.

### 👋 Powitania / Welcome
| Komenda | Opis |
|---|---|
| `/welcome-info` | Pokaż konfigurację powitań |
| `/welcome join-channel` | Ustaw kanał dołączeń |
| `/welcome leave-channel` | Ustaw kanał wyjść |
| `/welcome join-embed` | Skonfiguruj embed dołączenia |
| `/welcome leave-embed` | Skonfiguruj embed wyjścia |
| `/welcome kick-embed` | Skonfiguruj embed kicka |
| `/welcome ban-embed` | Skonfiguruj embed bana |

### 📝 Embedy / Embeds
| Komenda | Opis |
|---|---|
| `/embed <#kanał> <opis> <kolor> [...]` | Utwórz i wyślij niestandardowy embed |

### 🛠️ Ekonomia (Admin)
| Komenda | Opis |
|---|---|
| `/economy view` | Pokaż ustawienia ekonomii |
| `/economy setup ...` | Konfiguruj system ekonomii |
| `/money add <@user> <kwota>` | Dodaj pieniądze graczowi |
| `/money remove <@user> <kwota>` | Usuń pieniądze graczowi |

### 🏢 Firmy (Admin)
| Komenda | Opis |
|---|---|
| `/firma dodaj <nazwa> [opis] [cena]` | Dodaj firmę na serwer |
| `/firma usun <nazwa>` | Usuń firmę z serwera |

### 🎤 Auto Kanał Głosowy
| Komenda | Opis |
|---|---|
| `/autovc view` | Pokaż konfigurację Auto VC |
| `/autovc setup ...` | Konfiguruj Auto VC |

### 🔢 Kanał Liczenia
| Komenda | Opis |
|---|---|
| `/liczenie ustaw <#kanał> <webhook>` | Ustaw kanał liczenia |
| `/liczenie reset` | Zresetuj liczenie |
| `/liczenie usun` | Usuń kanał liczenia |
| `/liczenie info` | Informacje o kanale liczenia |

### 🎉 Konkursy / Giveaways
| Komenda | Opis |
|---|---|
| `/konkurs start <czas> <nagroda> [...]` | Rozpocznij konkurs |
| `/konkurs reroll <messageId>` | Przelosuj zwycięzcę |

### 🎭 Panele Ról
| Komenda | Opis |
|---|---|
| `/panel-roli-emotka ...` | Utwórz panel ról z emoji |
| `/panel-roli-przycisk ...` | Utwórz panel ról z przyciskami |
| `/panel-roli-usun <typ>` | Usuń panel ról |

### 🛡️ Auto-Moderacja
| Komenda | Opis |
|---|---|
| `/automod view` | Pokaż ustawienia Auto-Moda |
| `/automod setup ...` | Konfiguruj Auto-Moda |
| `/automod add-word <słowo>` | Dodaj słowo do czarnej listy |
| `/automod remove-word <słowo>` | Usuń słowo z czarnej listy |
| `/automod list-words` | Lista zbanowanych słów |

### 💡 Propozycje
| Komenda | Opis |
|---|---|
| `/propozycja setup <#kanał> <wątki>` | Konfiguruj system propozycji |

### 📈 Poziomy (Admin)
| Komenda | Opis |
|---|---|
| `/level-setup [...]` | Konfiguruj system poziomów |

### 🎫 System Ticketów
| Komenda | Opis |
|---|---|
| `/ticket setup ...` | Skonfiguruj system ticketów |

### ⚔️ Moderacja
| Komenda | Opis |
|---|---|
| `/mod kick <@user> [powód]` | Wyrzuć użytkownika |
| `/mod ban <@user> [powód] [czas]` | Zbanuj użytkownika |
| `/mod mute <@user> [czas] [powód]` | Wycisz użytkownika |
| `/mod unmute <@user>` | Usuń wyciszenie |

### 🎫 Auto-Role
| Komenda | Opis |
|---|---|
| `/auto-role ustaw <rola>` | Dodaj rolę do auto-role |
| `/auto-role usuń <rola>` | Usuń rolę z auto-role |
| `/auto-role wyłącz` | Wyłącz auto-role |
| `/auto-role info` | Pokaż skonfigurowane role |
| `/auto-role lista` | Lista zapisanych użytkowników |
| `/auto-role wyczyść` | Wyczyść dane |

### 🎭 Role
| Komenda | Opis |
|---|---|
| `/rola dodaj <@user> <rola>` | Nadaj rolę użytkownikowi |
| `/rola list <@user>` | Pokaż role użytkownika |
| `/rola usunac <@user> <rola>` | Usuń rolę użytkownikowi |

### 📊 Kanały Statystyk
| Komenda | Opis |
|---|---|
| `/statystyki-kanal utworz <nazwa> <typ> <format>` | Utwórz kanał statystyk |
| `/statystyki-kanal usun <typ>` | Usuń kanał statystyk |
| `/statystyki-kanal info` | Pokaż aktywne kanały statystyk |

### 🤖 Auto-Odpowiedzi
| Komenda | Opis |
|---|---|
| `/auto-odpowiedz dodaj <trigger> <odpowiedz> ...` | Dodaj auto-odpowiedź |
| `/auto-odpowiedz usun <trigger>` | Usuń auto-odpowiedź |
| `/auto-odpowiedz lista` | Lista auto-odpowiedzi |
| `/auto-odpowiedz tryb <trigger> <tryb>` | Zmień tryb dopasowania |

### 🚔 RP — Zarządzanie (Admin)
| Komenda | Opis |
|---|---|
| `/dodaj-policjanta <@user>` | Dodaj policjanta |
| `/usun-policjanta <@user>` | Usuń policjanta |
| `/dodaj-egzaminatora <@user>` | Dodaj egzaminatora |
| `/usun-egzaminatora <@user>` | Usuń egzaminatora |
| `/dodaj-komendanta <@user>` | Dodaj Komendanta Policji |
| `/usun-komendanta <@user>` | Usuń Komendanta Policji |
| `/ustaw-dowod ...` | Konfiguruj pola dowodu osobistego |

### 📋 System Logów
| Komenda | Opis |
|---|---|
| `/logi <#kanał> [...]` | Konfiguruj logi serwera |
| `/ustawienia-logi` | Panel zarządzania logami |

### 🎧 Kanał Support
| Komenda | Opis |
|---|---|
| `/kanal-support dodaj` | Dodaj slot support |
| `/kanal-support lista` | Lista slotów support |
| `/kanal-support usun <slot>` | Usuń slot support |

### 🔄 Reset *(tylko właściciel serwera)*
| Komenda | Opis |
|---|---|
| `/reset-ekonomii` | Resetuje cash i bank wszystkich graczy |
| `/reset-firm` | Usuwa wszystkie firmy |
| `/reset-leveli` | Resetuje XP i poziomy |
| `/reset-policjantow` | Czyści listę policjantów |
| `/reset-mandatow` | Usuwa wszystkie mandaty |
| `/reset-egzaminatorow` | Czyści listę egzaminatorów |
| `/reset-praw-jazdy` | Usuwa wszystkie prawa jazdy |
| `/reset-komendantow` | Czyści listę Komendantów |
| `/reset-pozwolen` | Usuwa wszystkie pozwolenia na broń |
