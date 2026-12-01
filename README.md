# Automatyzacja zarządzania infrastrukturą serwerową i wdrożenie aplikacji oparte na podejściu infrastruktura jako kod (IaC)

## Opis projektu

Projekt prezentuje kompletny, zautomatyzowany proces tworzenia infrastruktury chmurowej, konfiguracji systemu operacyjnego, wdrażania usług aplikacyjnych oraz zabezpieczania serwera zgodnie z podejściem **Infrastructure as Code (IaC)**. Całość procesu jest definiowana deklaratywnie w kodzie i uruchamiana jednym poleceniem, co gwarantuje powtarzalność, spójność środowiska i eliminuje błędy wynikające z ręcznej konfiguracji.

Główne cele systemu automatyzacji:
- utworzenie maszyny wirtualnej w środowisku chmurowym **OVHcloud (OpenStack)**,
- automatyczna konfiguracja rekordów DNS w **Cloudflare**,
- utwardzenie i przygotowanie systemu **Debian 13** (użytkownik, SSH, Fail2Ban, zapora `iptables`, środowisko pracy),
- zbudowanie i wdrożenie aplikacji webowej (**Astro**) na serwerze **Apache2**,
- wdrożenie bazy danych **MariaDB** wraz z panelem administracyjnym **phpMyAdmin**,
- wdrożenie serwera **FTP (ProFTPD)** z automatycznym skanowaniem przesyłanych plików przez **ClamAV**,
- uruchomienie monitorowania integralności plików systemowych i aplikacyjnych przy użyciu **AIDE**.

---

## Wykorzystane technologie

| Warstwa | Technologia / Narzędzie | Zastosowanie w projekcie |
| :--- | :--- | :--- |
| Orkiestracja uruchomienia | **GNU Make** | Ujednolicenie komend Terraform i ładowanie poświadczeń (`openrc.sh`) |
| Infrastruktura (IaC) | **Terraform** (`openstack ~> 3.4`, `cloudflare ~> 5`, `ovh ~> 2.11`, `ansible ~> 1.3.0`) | Tworzenie VM w OpenStack, zarządzanie DNS w Cloudflare, wywołanie Ansible |
| Chmura | **OVHcloud Public Cloud (OpenStack)** | Hosting maszyny wirtualnej (`Debian 13`, flavor `d2-4`) |
| DNS i proxy | **Cloudflare** | Rekordy A/CNAME, reverse proxy oraz automatyczny SSL/TLS dla usług HTTP |
| Zarządzanie konfiguracją | **Ansible** | Konfiguracja systemu, wdrażanie usług, zapora sieciowa i zabezpieczenia |
| System operacyjny | **Debian 13 (Trixie)** | System bazowy serwera |
| Serwer WWW i aplikacja | **Apache2**, **Node.js 24**, **pnpm**, **Astro** | Budowa i serwowanie statycznej aplikacji webowej |
| Baza danych | **MariaDB**, **PHP (mod_php / PHP-FPM)**, **phpMyAdmin 5.2.3** | Silnik relacyjnej bazy danych i interfejs zarządzania przez WWW |
| Transfer plików i antywirus | **ProFTPD**, **mod_clamav**, **ClamAV**, **AppArmor** | Serwer FTP ze skanowaniem wgrywanych plików w czasie rzeczywistym |
| Bezpieczeństwo | **iptables** (`iptables-persistent`), **Fail2Ban**, **AIDE** | Filtrowanie ruchu sieciowego, ochrona przed brute-force, wykrywanie zmian w plikach |

---

## Struktura repozytorium

```text
.
├── Makefile                            # Automatyzacja uruchamiania Terraform (init, plan, apply, destroy, all)
├── ansible.cfg                         # Globalna konfiguracja Ansible (timeout = 300 s)
├── terraform/
│   ├── providers.tf                    # Deklaracja wymaganych providerów Terraform i endpointu OpenStack (OVH)
│   ├── variables.tf                    # Zmienne wejściowe (strefa Cloudflare oraz nazwy domen)
│   ├── instances.tf                    # Definicja instancji VM w OpenStack oraz wywołanie playbooka Ansible
│   ├── dns.tf                          # Definicja rekordów DNS w Cloudflare (A i CNAME)
│   └── openrc.sh                       # (lokalny) Skrypt z poświadczeniami OpenStack / Cloudflare
└── ansible/
    ├── deploy.yml                      # Główny playbook łączący pre_tasks i 5 ról konfiguracyjnych
    └── roles/
        ├── debian-deploy/              # Podstawowa konfiguracja systemu, użytkownika, SSH, ZSH/Vim, Fail2Ban, iptables
        ├── astro-deploy/               # Node.js 24, build aplikacji Astro, Apache2, otwarcie portów HTTP/HTTPS
        ├── mysql-deploy/               # MariaDB, PHP, phpMyAdmin 5.2.3, VirtualHost Apache2
        ├── ftp-deploy/                 # ProFTPD + mod_clamav + ClamAV (TCP 3310 + AppArmor), porty FTP
        └── aide-deploy/                # AIDE (reguły, powiadomienia mailowe do roota, timer, baza wzorcowa)
```

---

## Uruchamianie automatyzacji (`Makefile`)

Procesem steruje `Makefile`, który przed każdym wywołaniem Terraform przechodzi do katalogu `terraform/` i wczytuje zmienne środowiskowe z pliku `openrc.sh`:

- `make init` — inicjalizuje katalog roboczy Terraform i aktualizuje providery (`terraform init -upgrade`),
- `make plan` — wyświetla plan zmian bez ich wprowadzania (`terraform plan`),
- `make apply` — tworzy infrastrukturę i uruchamia konfigurację Ansible bez interaktywnego potwierdzenia (`terraform apply -auto-approve`),
- `make destroy` — usuwa całą utworzoną infrastrukturę oraz rekordy DNS (`terraform destroy -auto-approve`),
- `make all` — wykonuje kolejno `init` oraz `apply`.

---

# Część I – Terraform (infrastruktura i orkiestracja)

Warstwa Terraform odpowiada za przygotowanie zasobów chmurowych, konfigurację DNS oraz przekazanie parametrów połączenia do Ansible.

## 1. Konfiguracja providerów (`terraform/providers.tf`)

Zdefiniowano czterech dostawców:
- `terraform-provider-openstack/openstack` (`~> 3.4`) — skonfigurowany z punktem autoryzacji OVHcloud (`https://auth.cloud.ovh.net/`, domena `default`),
- `cloudflare/cloudflare` (`~> 5`) — zarządzanie rekordami DNS,
- `ovh/ovh` (`~> 2.11`) — integracja z API OVH,
- `ansible/ansible` (`~> 1.3.0`) — natywne uruchamianie playbooka Ansible bezpośrednio z poziomu Terraform.

## 2. Zmienne wejściowe (`terraform/variables.tf`)

| Zmienna | Typ | Domyślna wartość | Opis |
| :--- | :--- | :--- | :--- |
| `cloudflare_zone_id` | `string` (sensitive) | *(wymagana)* | Identyfikator strefy DNS w Cloudflare |
| `domain_name` | `string` | `app.wlodek.net` | Domena główna aplikacji Astro |
| `pma_domain_name` | `string` | `pma.wlodek.net` | Subdomena panelu phpMyAdmin |
| `ftp_domain_name` | `string` | `files.wlodek.net` | Subdomena serwera FTP |

## 3. Tworzenie maszyny wirtualnej (`terraform/instances.tf`)

Zasób `openstack_compute_instance_v2.instance` tworzy instancję o następujących parametrach:
- **nazwa**: `Node-01`,
- **system operacyjny**: `Debian 13`,
- **flavor**: `d2-4` (zasoby CPU/RAM),
- **sieć**: `Ext-Net` (publiczny adres IPv4),
- **klucz SSH**: `ssh` (wstępnie zaimportowana para kluczy w OpenStack).

Po utworzeniu instancji jej adres IP (`network[0].fixed_ip_v4`) jest dynamicznie odczytywany przez zasoby DNS oraz zasób Ansible.

## 4. Konfiguracja DNS w Cloudflare (`terraform/dns.tf`)

Tworzonych jest 6 rekordów DNS z automatycznym czasem TTL (`ttl = 1`), wskazujących na adres IP nowo utworzonej maszyny:

| Zasób Terraform | Rekord | Typ | Cel | Proxy Cloudflare | Przeznaczenie |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `appRecordA` | `app.wlodek.net` | `A` | IP instancji | **Włączone** | Główny adres aplikacji Astro (SSL/TLS po stronie Cloudflare) |
| `appRecordCNAME` | `www.app.wlodek.net` | `CNAME` | `app.wlodek.net` | **Włączone** | Alias `www` dla aplikacji Astro |
| `pmaRecordA` | `pma.wlodek.net` | `A` | IP instancji | **Włączone** | Panel phpMyAdmin (SSL/TLS po stronie Cloudflare) |
| `pmaRecordCNAME` | `www.pma.wlodek.net` | `CNAME` | `pma.wlodek.net` | **Włączone** | Alias `www` dla phpMyAdmin |
| `ftpRecordA` | `files.wlodek.net` | `A` | IP instancji | **Wyłączone** | Bezpośredni dostęp do serwera FTP (ruch FTP nie przechodzi przez proxy HTTP Cloudflare) |
| `connection` | `vps.<domena>` | `A` | IP instancji | **Wyłączone** | Bezpośredni dostęp administracyjny (np. SSH) |

## 5. Integracja z Ansible i wynik (`terraform/instances.tf`)

Zasób `ansible_playbook.playbook` uruchamia playbook `ansible/deploy.yml` przeciwko adresowi IP nowo utworzonej instancji z flagą `replayable = true` (umożliwiającą ponowne wykonanie przy kolejnych przebiegach `terraform apply`).

Przekazywane zmienne (`extra_vars`):
- `app_domain_name` — nazwa rekordu A aplikacji Astro,
- `pma_domain_name` — nazwa rekordu A dla phpMyAdmin,
- `ansible_user` (`debian`), `ansible_port` (`22`), `ansible_ssh_private_key_file` (`~/ssh_klucz`), `become` (`true`),
- `username` oraz `password` — dane tworzonego konta administratora.

Na zakończenie Terraform eksportuje zmienną wyjściową `ansible_stdout`, prezentującą pełny log z wykonania playbooka Ansible.

---

# Część II – Ansible (konfiguracja systemu, wdrożenie i bezpieczeństwo)

Główny playbook `ansible/deploy.yml` działa z podwyższonymi uprawnieniami (`become: true`) i ma wyłączone natychmiastowe zbieranie faktów (`gather_facts: false`), ponieważ świeżo utworzona VM może jeszcze uruchamiać usługę SSH. W sekcji `pre_tasks` playbook:
1. Oczekuje na dostępność połączenia SSH (`ansible.builtin.wait_for_connection`, limit `300 s`, spójny z `timeout = 300` w `ansible.cfg`).
2. Zbiera fakty systemowe (`ansible.builtin.setup`).

Następnie wykonywane jest **5 ról w ściśle określonej kolejności**:
1. `debian-deploy`
2. `astro-deploy`
3. `mysql-deploy`
4. `ftp-deploy`
5. `aide-deploy`

---

## Rola 1: `debian-deploy` – konfiguracja bazowa i utwardzenie systemu

### Zarządzanie użytkownikiem, SSH i `sudo`
- Idempotentnie odczytuje bazy `passwd` i `group` modułem `ansible.builtin.getent`.
- Jeśli grupa lub użytkownik (`username`) nie istnieją, tworzy je, przypisuje użytkownika do grupy `sudo` i ustawia hasło zahashowane algorytmem **SHA-512**.
- Dodaje klucz publiczny SSH (z lokalnego `~/.ssh/authorized_keys`) do `/home/<username>/.ssh/authorized_keys`.
- Wpisuje regułę `<username> ALL=(ALL) NOPASSWD:ALL` do `/etc/sudoers`.

### Fail2Ban (ochrona przed atakami brute-force)
- Instaluje pakiet `fail2ban` i uruchamia usługę przy starcie systemu.
- Wdraża konfigurację `/etc/fail2ban/jail.local` (z pliku `files/fail2ban.local`):
  - `bantime = 43200` (blokada na 12 godzin),
  - `findtime = 3600` (okno obserwacji 1 godzina),
  - `maxretry = 3` (blokada po 3 nieudanych próbach),
  - `action = iptables-multiport`,
  - włączony jail `[sshd]`.

### Środowisko pracy administratora (ZSH i Vim)
- Wykonywane warunkowo, gdy bieżąca powłoka nie jest ustawiona na `/usr/bin/zsh`.
- Instaluje narzędzia: `git`, `zsh`, `vim`, `shellcheck`, `htop`.
- Pobiera **Oh My Zsh**, wtyczki (`k`, `zsh-256color`, `zsh-autosuggestions`, `zsh-completions`, `lxd-completion-zsh`, `zsh-syntax-highlighting`) oraz motyw **Powerlevel10k**.
- Instaluje wtyczki dla edytora **Vim** (`vim-airline`, `vim-airline-themes`, `vim-lastplace`, `auto-pairs`, `ale`, `vim-code-dark`).
- Wgrywa gotowe pliki konfiguracyjne (`.zshrc`, `.p10k.zsh`, `.vimrc`), ustawia uprawnienia, tworzy dowiązania symboliczne tych plików w `/root/` oraz zmienia powłokę użytkownika i `root` na `/usr/bin/zsh`.

### Podstawowa zapora sieciowa (`iptables`)
- Instaluje `iptables` oraz `iptables-persistent`.
- Konfiguruje reguły bazowe (dla **IPv4** i **IPv6**):
  - akceptacja ruchu na interfejsie pętli zwrotnej (`lo`),
  - akceptacja połączeń nawiązanych i powiązanych (`ESTABLISHED,RELATED`),
  - akceptacja połączeń przychodzących na port `22/TCP` (SSH),
  - ustawienie domyślnej polityki **`DROP`** na łańcuchach `INPUT` i `FORWARD`.
- Zapisuje reguły na stałe w `/etc/iptables/rules.v4` oraz `/etc/iptables/rules.v6` (`community.general.iptables_state`).

---

## Rola 2: `astro-deploy` – budowa i wdrożenie aplikacji webowej

### Środowisko Node.js 24 i `pnpm`
- Instaluje pakiety pomocnicze (`ca-certificates`, `curl`, `gnupg`, `rsync`).
- Pobiera klucz GPG repozytorium **NodeSource** do `/usr/share/keyrings/nodesource.gpg`, dodaje repozytorium `node_24.x` i instaluje pakiet `nodejs`.
- Sprawdza obecność `pnpm` i w razie braku instaluje go globalnie (`npm install -g pnpm`).

### Budowa i wdrożenie aplikacji Astro
- Klonuje repozytorium aplikacji (`https://github.com/krycha1248/my-website.git`, gałąź `master`) do katalogu tymczasowego `/tmp/my-website`.
- Instaluje zależności projektu (`pnpm`) oraz wykonuje build (`pnpm run build`), przekazując dynamiczny adres strony w zmiennej środowiskowej `PUBLIC_SITE_URL=https://<app_domain_name>`.
- Usuwa zbędny plik `.htaccess` z katalogu `dist/`.
- Tworzy katalog docelowy `/var/www/<app_domain_name>` (`www-data:www-data`, tryb `0750`) i synchronizuje zawartość `dist/` za pomocą `ansible.posix.synchronize` z flagami `--delete` oraz restrykcyjnymi uprawnieniami (`Du=rwx,Dg=rx,Do=,Fu=rw,Fg=r,Fo=`).
- Usuwa katalog tymczasowy `/tmp/my-website`.

### Serwer WWW (Apache2) i zapora
- Instaluje `apache2` i włącza jego autostart.
- Generuje plik VirtualHost `/etc/apache2/sites-available/<app_domain_name>.conf` na porcie `80` (z `ServerName` oraz `ServerAlias www.<app_domain_name>`), aktywuje go dowiązaniem w `sites-enabled/` i restartuje Apache2.
- Otwiera porty `80/TCP` (HTTP) i `443/TCP` (HTTPS) w `iptables` oraz utrwala reguły.

---

## Rola 3: `mysql-deploy` – baza danych MariaDB i phpMyAdmin

### Instalacja MariaDB i PHP
- Instaluje silnik bazy danych (`mariadb-server`, `mariadb-client`, `python3-pymysql`), `tar` oraz stos PHP z integracją Apache2 (`php-fpm`, `libapache2-mod-php`, `php-mysql`, `php-mbstring`, `php-zip`, `php-gd`, `php-xml`, `php-curl`).
- Włącza autostart usługi `mysql`.

### Konfiguracja bazy i użytkownika
- Poprzez lokalne gniazdo Unix (`/var/run/mysqld/mysqld.sock`) tworzy bazę danych `test_db` oraz użytkownika `test_user` z pełnymi uprawnieniami do `test_db.*`.

### Wdrożenie phpMyAdmin 5.2.3
- Pobiera oficjalne archiwum `phpMyAdmin-5.2.3-all-languages.tar.gz` i rozpakowuje je do `/var/www/<pma_domain_name>` (`www-data:www-data`, uprawnienia `u=rwX,g=rX,o=`).
- Na podstawie `config.sample.inc.php` tworzy `config.inc.php` (tryb `0640`, nie nadpisując istniejącego pliku przy kolejnych uruchomieniach) i automatycznie generuje losowy 32-znakowy sekret `blowfish_secret` służący do szyfrowania ciasteczek sesyjnych.
- Wdraża VirtualHost Apache2 dla domeny `<pma_domain_name>` (`DirectoryIndex index.php`), aktywuje konfigurację, restartuje Apache2 oraz zapewnia otwarte porty `80` i `443` w `iptables`.

---

## Rola 4: `ftp-deploy` – serwer FTP (ProFTPD) ze skanowaniem ClamAV

### Instalacja i struktura konta FTP
- Instaluje pakiety: `proftpd-core`, `proftpd-mod-clamav`, `clamav`, `clamav-daemon`.
- Tworzy strukturę katalogów:
  - `/srv/ftp` (`root:root`, `0755`),
  - `/srv/ftp/ftp_user` (`root:root`, `0755`) — katalog domowy użytkownika w trybie chroot,
  - `/srv/ftp/ftp_user/FTP` (`ftp_user:ftp_user`, `0755`) — dedykowany katalog do przesyłania plików.
- Tworzy użytkownika systemowego `ftp_user` z powłoką `/usr/sbin/nologin` (brak dostępu do powłoki SSH) i dopisuje `/usr/sbin/nologin` do `/etc/shells`, co jest wymagane przez dyrektywę `RequireValidShell on` w ProFTPD.

### Integracja ClamAV z systemem, AppArmor i systemd
- Dodaje użytkownika `clamav` do grupy `ftp_user`, aby demon antywirusowy mógł odczytywać przesłane pliki.
- Jeśli obecny jest profil **AppArmor** dla `clamd` (`/etc/apparmor.d/usr.sbin.clamd`), dodaje lokalną regułę `/srv/ftp/** r,` w `/etc/apparmor.d/local/usr.sbin.clamd` i przeładowuje profil (`apparmor_parser -r -K`).
- Weryfikuje obecność bazy sygnatur wirusów (`main.c[vl]d` w `/var/lib/clamav`); jeśli baza nie istnieje, zatrzymuje tymczasowo `clamav-freshclam`, pobiera sygnatury poleceniem `freshclam` i uruchamia usługę aktualizacji automatycznych.
- Konfiguruje nasłuch TCP demona `clamd` na adresie lokalnym `127.0.0.1:3310` w `/etc/clamav/clamd.conf` oraz poprzez nadpisanie systemd socket activation (`/etc/systemd/system/clamav-daemon.socket.d/tcp.conf` z `ListenStream=127.0.0.1:3310`).
- Wywołuje `flush_handlers`, aby `clamav-daemon.socket` i `clamav-daemon.service` działały przed uruchomieniem ProFTPD.

### Konfiguracja ProFTPD i zapory sieciowej
- Włącza moduł `mod_clamav.c` w `/etc/proftpd/modules.conf`.
- Wdraża konfigurację `/etc/proftpd/conf.d/ftp.conf`:
  - `UseIPv6 off`, `Port 21`, `DefaultRoot ~` (izolacja użytkownika w katalogu domowym), `AllowOverwrite on`, `Umask 022 022`,
  - zakres portów dla trybu pasywnego: `PassivePorts 40000 40100`,
  - logowanie transferów i zdarzeń do `/var/log/proftpd/xferlog` oraz `/var/log/proftpd/proftpd.log`,
  - skanowanie plików w locie: `ClamAV on`, `ClamServer 127.0.0.1`, `ClamPort 3310`, `ClamFailsafe off`, `ClamMaxSize 25 Mb`.
- Otwiera w `iptables` porty `20/TCP`, `21/TCP` oraz zakres `40000:40100/TCP` i zapisuje reguły.

---

## Rola 5: `aide-deploy` – monitorowanie integralności plików (AIDE)

Rola jest uruchamiana jako ostatnia w playbooku — na wstępie wywołuje `meta: flush_handlers`, dzięki czemu baza wzorcowa integralności plików zostaje utworzona dopiero po zakończeniu wszystkich konfiguracji i restartów usług z poprzednich ról.

### Instalacja i konfiguracja raportowania
- Instaluje bezinteraktywnie (`DEBIAN_FRONTEND=noninteractive`) pakiety `aide`, `aide-common` oraz `mailutils` (dostarczający polecenie `mail` oraz lokalnego MTA do doręczania wiadomości do skrzynki `root`).
- Konfiguruje plik `/etc/default/aide`:
  - `MAILTO=root` — adresat raportów,
  - `QUIETREPORTS=yes` — wyciszenie pustych raportów; wiadomość e-mail jest wysyłana wyłącznie w przypadku wykrycia zmian w systemie plików lub błędu podczas sprawdzania.

### Własne reguły monitorowania (`/etc/aide/aide.conf.d/99_aide_local`)
Plik reguł ma nazwę zgodną z wymaganym przez `@@x_include` w Debianie wyrażeniem `^[a-zA-Z0-9_-]+$` (bez rozszerzenia po kropce) i rozszerza domyślne reguły Debiana o:
- **objęcie monitorowaniem (`Full`)**: `/var/www` (wykrywanie nieautoryzowanych modyfikacji aplikacji Astro i phpMyAdmin),
- **wykluczenia katalogów o naturalnie zmiennej zawartości** (eliminacja fałszywych alarmów):
  - `!/srv/ftp/ftp_user/FTP` (pliki wgrywane przez użytkowników FTP),
  - `!/var/lib/clamav` (aktualizacje baz sygnatur wirusów),
  - `!/var/lib/mysql` (pliki danych MariaDB),
  - `!/var/lib/fail2ban` (lokalna baza banów Fail2Ban),
  - `!/var/mail` oraz `!/var/spool/exim4` (kolejka i skrzynki pocztowe).

### Harmonogram i baza wzorcowa
- Wykorzystuje wbudowany w pakiet `aide-common` harmonogram systemowy **systemd timer** `dailyaidecheck.timer` (uruchamiany codziennie), upewniając się, że jest włączony i aktywny.
- Sprawdza istnienie bazy `/var/lib/aide/aide.db` i uruchamia bezinteraktywną inicjalizację/aktualizację bazy wzorcowej poleceniem `aideinit -y -f` wyłącznie wtedy, gdy baza jeszcze nie istnieje lub gdy zmieniono konfigurację AIDE (`/etc/default/aide` lub `99_aide_local`), zachowując pełną idempotentność roli.

---

## Podsumowanie konfiguracji zapory sieciowej (`iptables`)

Domyślna polityka dla łańcuchów `INPUT` oraz `FORWARD` (IPv4 i IPv6) to **`DROP`**. Zezwolono wyłącznie na ruch niezbędny do działania wdrożonych usług:

| Port / Reguła | Protokół | Usługa | Rola Ansible |
| :--- | :--- | :--- | :--- |
| Interfejs `lo` | wszystkie | Komunikacja lokalna (m.in. Apache ↔ MariaDB, ProFTPD ↔ ClamAV) | `debian-deploy` |
| `ESTABLISHED,RELATED` | wszystkie | Ruch powrotny dla nawiązanych połączeń | `debian-deploy` |
| `22` | TCP | SSH (chroniony dodatkowo przez Fail2Ban) | `debian-deploy` |
| `80`, `443` | TCP | HTTP / HTTPS – Apache2 (Astro i phpMyAdmin za proxy Cloudflare) | `astro-deploy`, `mysql-deploy` |
| `20`, `21` | TCP | FTP – kanał danych i sterowania (ProFTPD) | `ftp-deploy` |
| `40000:40100` | TCP | FTP – zakres portów trybu pasywnego | `ftp-deploy` |

Reguły są po każdej zmianie zapisywane trwale do `/etc/iptables/rules.v4` oraz `/etc/iptables/rules.v6`.

---

## Pełny przebieg procesu wdrożenia (End-to-End)

1. Uruchomienie `make all` (wczytanie `openrc.sh`, inicjalizacja providerów i start `terraform apply`).
2. **Terraform** tworzy maszynę wirtualną `Node-01` (`Debian 13`, `d2-4`) w chmurze OVHcloud (OpenStack) i pobiera jej publiczny adres IPv4.
3. **Terraform** tworzy 6 rekordów DNS w Cloudflare (dla aplikacji Astro, phpMyAdmin, FTP i dostępu SSH).
4. **Terraform** wywołuje playbook `ansible/deploy.yml` poprzez providera `ansible/ansible`, przekazując adres IP, dane dostępowe i nazwy domen.
5. **Ansible** oczekuje na gotowość SSH, zbiera fakty systemowe i wykonuje kolejno role:
   - `debian-deploy` — konto administratora, SSH, `sudo`, Fail2Ban, ZSH/Vim, bazowy firewall `iptables`,
   - `astro-deploy` — Node.js 24, `pnpm`, build i wdrożenie aplikacji Astro, Apache2, porty 80/443,
   - `mysql-deploy` — MariaDB, baza i użytkownik, PHP, phpMyAdmin 5.2.3 z wygenerowanym `blowfish_secret`, VirtualHost Apache2,
   - `ftp-deploy` — ProFTPD z chrootem, ClamAV na `127.0.0.1:3310` z konfiguracją AppArmor i systemd socket, skanowanie `mod_clamav`, porty FTP,
   - `aide-deploy` — AIDE, konfiguracja raportowania mailowego do `root` przy zmianach, reguły dla `/var/www` i wykluczenia katalogów dynamicznych, włączenie `dailyaidecheck.timer`, inicjalizacja bazy wzorcowej.
6. **Terraform** zwraca pełny wynik działania Ansible (`ansible_stdout`), a wszystkie usługi (strona WWW, phpMyAdmin, serwer FTP z antywirusem oraz monitoring integralności AIDE) są gotowe do pracy.
