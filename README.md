# klient.dysza.app — Klient

Moduł Dysza.App dla Pracowni Sushi: karta klienta po numerze telefonu.

- Wpisujesz numer (dowolny zapis: spacje, myślniki, +48, 0048) i widzisz kartę: liczby, adresy dostaw (od najczęstszego),
  ulubione zestawy, zamówienia od najnowszego (z pozycjami po rozwinięciu) i rezerwacje stolików.
- Dane: zamówienia Fabryki z eksportów FABRYKA (od 5.11.2026, baza czyta nowe co 10 minut) ze szczegółami z Utargometru
  i rezerwacje stolików; starsze eksporty z Dysku wgrywa Architekt na tej stronie.
- Dostęp: na razie tylko Architekt (moduł „Klient” jest w managerze „wkrótce”). Każde wyszukanie trafia do dziennika.
  Nie ma listy klientów ani eksportu.

Strona nie zawiera żadnych danych. Po zalogowaniu (login z karty i PIN z manager.dysza.app) dane przychodzą z funkcji bazy
`klient_*`, które same pilnują dostępu.

Wersja 2026-12-01 20:33 · 163c6d5
