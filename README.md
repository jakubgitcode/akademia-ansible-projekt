# Akademia Ansible — projekt dla AWX (dzień 5, L19)

Projekt z dni 3–4 szkolenia (`naszaaplikacja`: load balancer nginx, aplikacja pod Apache, baza MySQL) w postaci,
którą AWX pobiera z gita: `ansible.cfg` i pliki `requirements.yml` leżą w głównym katalogu.

| Ścieżka | Do czego |
|---|---|
| `site.yml` | cały projekt: baza, aplikacja, load balancer |
| `inventories/awx/` | inventory dla AWX: hosty kursanta pod adresem z `lab_adres`, hasła zaszyfrowane pojedynczo (`!vault`) |
| `inventories/dev/`, `inventories/prod/` | te same środowiska co w labie, do uruchomienia lokalnie |
| `roles/requirements.yml`, `collections/requirements.yml` | zależności — AWX instaluje je przy synchronizacji projektu |

W AWX (szczegóły w L19):
- **Project**: Source Control Type Git, ten adres, gałąź `main`, Update Revision on Launch;
- **Inventory**: źródło z projektu, plik `inventories/awx/hosts.yml`, zmienna `lab_adres` = adres Twojej maszyny;
- **Credentials**: Machine (klucz `akademia_lab_key`) i Vault z Vault Identifier `prod`.

Hasła vault w tym repozytorium są hasłami labowymi ze szkolenia — szyfrują wyłącznie dane ćwiczeniowe.
