# Sidekick

[English](README.md) · [简体中文](README.zh-CN.md) · Polski · [Español](README.es.md)

**Twoja osobista przestrzeń do pracy z AI na macOS i Linuksie.**

Sidekick łączy w jednym miejscu czat z AI, agentów, notatki, pliki projektu i terminal. Aplikacja działa na Twoim komputerze, a jej interfejs otwiera się w przeglądarce.

**Bezpłatna aplikacja** · Wybierasz modele · Bez konta w chmurze Sidekick

[Pobierz Sidekick](#pobieranie) · [Pierwsze kroki](#pierwsze-kroki) · [Funkcje](#funkcje) · [Piaskownica i tryby zatwierdzania](#piaskownica-i-tryby-zatwierdzania) · [FAQ](#faq) · [Zgłaszanie problemów](#zgłaszanie-problemów)

Na początek połącz aplikację z usługą dostawcy modeli lub z lokalnym serwerem modeli. Rozmowy i notatki są domyślnie zapisywane na Twoim komputerze. Zewnętrzni dostawcy mogą pobierać opłaty za korzystanie z ich usług.

## Przykładowe polecenia

**Porównanie ofert**

> Porównaj te trzy oferty. Jakie mają wspólne założenia? Które liczby się nie zgadzają? Podaj źródło każdej wartości i wypisz pytania, które wciąż trzeba zadać.

**Artykuł na podstawie notatek**

> Z moich notatek terenowych przygotuj krótki artykuł. Zachowaj mój pierwszy akapit, wykorzystaj przykłady z notatek i zaznacz stwierdzenia, do których brakuje źródła.

**Pierwsze kroki w cudzym kodzie**

> Prześledź, co się dzieje po kliknięciu przycisku „Zapisz”. Pokaż mi odpowiednie pliki, miejsce zapisu danych i testy, które to sprawdzają. Niczego nie zmieniaj.

**Cotygodniowy przegląd projektu**

> W każdy piątek o 16:00 przejrzyj zmiany z ostatniego tygodnia. Podsumuj, co jest gotowe, co utknęło i w jakich sprawach potrzebna jest moja decyzja. Powiadom mnie, gdy raport będzie gotowy.

W ostatnim przykładzie poproś w **Home** o ustawienie harmonogramu i sprawdź w **Triggers** termin kolejnego uruchomienia. O wyznaczonej porze aplikacja musi działać.

## Funkcje

### Planuj w Home, pracuj nad zadaniem w Work

W **Home** możesz zadawać pytania, porządkować pomysły i zlecać zadania. Wpisz `@`, żeby wybrać specjalistę, a następnie określ cel i obszar roboczy. Agent pracuje w osobnej sesji Work. Odpowiedź końcowa trafia do Home, a szczegóły możesz sprawdzić w sesji.

Możesz też od razu rozpocząć sesję **Work** z wybraną rolą. Jeśli do zadania potrzebne są pliki, powiąż sesję z lokalnym folderem. W takim obszarze roboczym `@` służy do wybierania plików projektu. W trakcie rozmowy możesz przeglądać zmiany, otworzyć terminal i śledzić działanie narzędzi.

### Dobierz model do roli

Połącz się z usługami takimi jak OpenAI, Anthropic, Google Gemini czy OpenRouter albo uruchom lokalny model przez Ollama. Możesz też podać adres usługi ze zgodnym API.

Każdemu agentowi możesz przypisać inny model, instrukcje, umiejętności i narzędzia. Na przykład jeden agent pisze szkic na podstawie notatek, a drugi sprawdza fakty w źródłach. Po włączeniu delegowania główny agent w Work może zlecić niezależną weryfikację innej roli. W **Usage** porównasz liczbę tokenów i szacunkowe koszty według modelu lub sesji.

### Zachowaj wiedzę i korzystaj ze sprawdzonych metod

Przeszukuj wcześniejsze rozmowy, dodawaj załączniki i porządkuj notatki Markdown za pomocą kolekcji i tagów. W nowej rozmowie odwołaj się do konkretnej notatki, zamiast wklejać całą dyskusję. Narzędzie do obsługi notatek nie udostępnia agentom zawartości prywatnych kolekcji.

| Co chcesz zrobić? | Z czego skorzystać? |
| --- | --- |
| Wstawić zapisane polecenie i poprawić je przed wysłaniem | **Commands** — wpisz `/` i wybierz polecenie |
| Nauczyć agenta metody pracy, np. sprawdzania kodu według listy kontrolnej | **Skills** — wybierz umiejętność za pomocą `$` lub włącz ją dla roli |
| Zareagować na zdarzenie podczas pracy agenta lub narzędzia | **Hooks** — np. wyślij powiadomienie po nieudanej próbie |
| Udostępnić roli zewnętrzną usługę | **MCP** — połącz usługę i wybierz dostępne dla roli narzędzia |

### Zaplanuj zadania i sprawdzaj wyniki

W **Triggers** możesz zaplanować zadanie jednorazowe lub cykliczne albo uruchamiać je na uwierzytelnione żądanie z innej usługi. Wybierz agenta, opisz zadanie i określ, kiedy chcesz otrzymać powiadomienie. Pełny raport znajdziesz w sesji zadania.

Powiadomienia możesz odbierać w aplikacji, przez Telegram, e-mail, Discord, Slack lub webhook.

### Dyktowanie, wyszukiwanie w internecie i multimedia

Po pobraniu pakietu językowego możesz dyktować polecenia dzięki lokalnemu rozpoznawaniu mowy. Po skonfigurowaniu odpowiednich narzędzi i modeli możesz też przeszukiwać internet oraz generować obrazy i filmy.

## Piaskownica i tryby zatwierdzania

**Piaskownica ogranicza dostęp narzędzi do zasobów. Tryb zatwierdzania określa, kiedy agent musi poprosić Cię o zgodę.** Zatwierdzenie polecenia nie daje mu dostępu do folderu poza piaskownicą. Z kolei prośba „nie zmieniaj plików” nie odbiera uprawnień do zapisu.

### Listy dozwolonych ścieżek

W **Agents → Tools** wybierasz narzędzia dostępne dla danej roli. Domyślnie polecenia w piaskownicy mogą zapisywać pliki w obszarze roboczym i systemowych katalogach tymczasowych. Nie mają dostępu do odczytu całego katalogu domowego.

Jeśli często korzystasz z innych plików, w **Settings → Sandbox → Filesystem access** dodaj ich bezwzględne ścieżki w obrębie katalogu domowego:

- **Additional readable paths** — dostęp do odczytu, np. do dokumentacji.
- **Additional writable paths** — dostęp do odczytu i zapisu, np. do folderu na raporty. Nie możesz dodać tu całego katalogu domowego.

Uprawnienia do folderu obejmują też jego zawartość. **Prawo zapisu ma pierwszeństwo**: dodanie pliku do listy tylko do odczytu nie chroni go przed zmianami, jeśli folder nadrzędny jest zapisywalny. Na tej stronie zobaczysz też ścieżki `sandbox_readable_paths` i `sandbox_writable_paths` z `config.yaml`. Aby je zmienić, edytuj plik i uruchom Sidekick ponownie.

Przy jednorazowym zadaniu agent może poprosić o tymczasowy dostęp przez `request_permissions`. Jeśli ma porównać plik projektu z jednym dokumentem z folderu Pobrane, wystarczy zezwolić na odczyt tego dokumentu. Nie trzeba dodawać całego folderu do listy.

### Sieć, polecenia i zmienne środowiskowe

- **Settings → Sandbox → Network access** — zezwól poleceniom powłoki w piaskownicy na dostęp do sieci lub wymagaj zgody. Narzędzie `code_exec` do wykonywania skryptów JavaScript i TypeScript ma osobny przełącznik sieci, domyślnie wyłączony nawet w trybie Full Access.
- **Settings → Tools Settings → shell** — reguły poleceń działają niezależnie od uprawnień do plików. Dodanie `pwd` do **Always allow commands** pozwala pominąć zwykłe potwierdzenie w trybie Restricted. Nie znosi blokad poleceń ani nie rozszerza dostępu do plików czy sieci.
- **Inherited environment variables** — wybierz zmienne systemu, które mogą dziedziczyć powłoka w piaskownicy i `code_exec`. **Pusta lista oznacza brak filtrowania według listy**, a nie puste środowisko. Opcja **Use login shell** również wyłącza ten filtr dla obu narzędzi.

### Kiedy agent pyta o zgodę?

**Home** zawsze działa w trybie **Trusted**. W **Work** wybierasz tryb obok pola wiadomości. Domyślny tryb nowych sesji Work to **Supervised**. Możesz go zmienić w **Settings → General → New Session Approval Mode**.

| Tryb | Operacje na plikach | Polecenia powłoki wykonywane przez agenta | Skrypty `code_exec` |
| --- | --- | --- | --- |
| **Restricted** | Zwykły odczyt i edycja wymagają zgody nawet w obszarze roboczym. | W piaskownicy. Zwykle wymagają zgody, chyba że działa reguła **Always allow**. | Zawsze wymagają zgody. |
| **Supervised** | Automatyczny odczyt i zapis w obszarze roboczym. Zapis w folderach przypisanych umiejętności nadal wymaga zgody. | Zwykłe polecenia działają automatycznie w piaskownicy. | Domyślnie wymagają zgody. Możesz to zmienić w **Settings → Tools Settings**. |
| **Trusted** | Automatyczny odczyt i zapis w ramach uprawnień. Dodatkowe ścieżki wymagają zgody. | Zwykłe polecenia działają automatycznie w piaskownicy. | Działają automatycznie w piaskownicy. |
| **Full Access** | Narzędzia mogą sięgać poza obszar roboczy. Nadal obowiązują ograniczenia narzędzi i systemu. | W sesjach interaktywnych polecenia działają **poza piaskownicą powłoki**, z dostępem do sieci. | Nadal w piaskownicy, bez zwykłego pytania o zgodę. |

**Trusted nie wyłącza piaskownicy.** Jeśli środowisko na to pozwala, możesz jednorazowo zatwierdzić wykonanie konkretnego polecenia poza piaskownicą. Nie zmienia to trybu sesji i nie dotyczy `code_exec`. Reguły **Always confirm** dla powłoki i jawne wymagania zatwierdzania narzędzi MCP obowiązują w każdym trybie.

Te ustawienia dotyczą narzędzi agenta, a nie poleceń wpisywanych przez Ciebie w terminalu. Polecenia powłoki wykonywane przez Hook Agent pozostają w piaskownicy. Nie zakładaj, że zewnętrzne serwery MCP lub polecenia uruchamiane bezpośrednio przez Hooks korzystają z piaskownicy agenta.

## Pobieranie

Kliknij nazwę pliku w tabeli, aby pobrać najnowszą wersję. Starsze wersje znajdziesz na stronie [Releases](https://github.com/gihnius/sidekick/releases). Aby sprawdzić architekturę procesora, wpisz w terminalu `uname -m`. Archiwa **Source code** tworzone przez GitHub nie zawierają aplikacji.

| System | Procesor | Plik |
| --- | --- | --- |
| macOS | Apple silicon (`arm64`) | [`sidekick-darwin-arm64.dmg`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-darwin-arm64.dmg) |
| macOS | Intel (`x86_64`) | [`sidekick-darwin-x64.dmg`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-darwin-x64.dmg) |
| Linux | Intel/AMD (`x86_64`) | [`sidekick-linux-x64`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-linux-x64) |
| Linux | ARM64 (`aarch64`) | [`sidekick-linux-arm64`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-linux-arm64) |

Aby sprawdzić plik, wykonaj `shasum -a 256 PLIK` na macOS lub `sha256sum PLIK` na Linuksie. Zamiast `PLIK` wpisz nazwę pliku. Porównaj wynik z odpowiednim wpisem w [`checksums.txt`](https://github.com/gihnius/sidekick/releases/latest/download/checksums.txt) z tego samego wydania.

## Instalacja

**macOS** — Otwórz DMG, skopiuj `Sidekick.app` do `~/Applications` (w razie potrzeby utwórz ten folder), wysuń obraz dysku i otwórz kopię. Aplikacja nie ma podpisu Apple Developer ID i nie przeszła notaryzacji Apple. Jeśli macOS ją zablokuje, najpierw sprawdź sumę kontrolną. Jeśli ufasz aplikacji, skorzystaj z [instrukcji Apple](https://support.apple.com/pl-pl/102445), aby zezwolić na otwarcie w **Ustawieniach systemowych → Prywatność i ochrona**. Po aktualizacji system może ponownie poprosić o zgodę.

Jeśli na Macu korzystasz z samodzielnego pliku wykonywalnego, zamknij program i jednorazowo zainstaluj aplikację z obrazu DMG. Kolejne aktualizacje wykonasz w aplikacji.

**Linux z pulpitem (Debian, Ubuntu)** — Pobierz [`install-desktop.sh`](https://github.com/gihnius/sidekick/releases/latest/download/install-desktop.sh) oraz odpowiedni plik wykonywalny z tego samego wydania. Zapisz oba pliki w jednym folderze, nie zmieniając ich nazw. W tym folderze wykonaj:

```sh
sh install-desktop.sh
```

Skrypt instaluje lub zastępuje `~/.local/bin/sidekick` i dodaje ikonę Sidekick do menu aplikacji. Nie używaj `sudo`. Aby uruchomić program bez instalacji, wykonaj `chmod +x sidekick-linux-x64`, a następnie `./sidekick-linux-x64` (na ARM zamień `x64` na `arm64`).

## Pierwsze kroki

1. Uruchom Sidekick. Jeśli przeglądarka się nie otworzy, przejdź do [localhost:1897](http://localhost:1897) lub wybierz **Open in browser** z menu ikony w zasobniku. Utwórz lokalne konto administratora i zatwierdź port.
2. W **Settings → LLM Providers** włącz dostawcę i zaloguj się, wpisz klucz API lub skonfiguruj adres lokalnego serwera. Znajdź model do rozmowy i dodaj go do ulubionych.
3. W **Agents** utwórz lub wybierz rolę. Przypisz jej model w zakładce **About** i sprawdź uprawnienia w **Tools**. Samo dodanie modelu do ulubionych nie przypisuje go do roli.
4. Rozpocznij sesję **Work** z tą rolą. Do rozmowy nie potrzebujesz folderu. Aby wypróbować narzędzia do pracy na plikach, dodaj folder testowy w **Workspaces** i wybierz go w sesji. W trybie **Restricted** więcej czynności wymaga Twojej zgody.

Na początek zapytaj: „Jakie pliki tu są? Opisz każdy z nich jednym zdaniem. Niczego nie zmieniaj”.

## Prywatność i kopie zapasowe

Sidekick domyślnie zapisuje rozmowy, notatki i ustawienia lokalnie w `~/.local/share/sidekick/`. Zewnętrzne modele i narzędzia mogą otrzymywać polecenia, zawartość plików i inne informacje potrzebne do wykonania zadania. Przed pracą z danymi poufnymi sprawdź, jakie usługi są podłączone.

Przed aktualizacją poczekaj, aż agenci zakończą pracę, i wyeksportuj dane w **Settings → System → Data Management**. Archiwum **nie jest szyfrowane**. Przechowuj je w bezpiecznym miejscu. Osobno wykonaj kopię plików projektów i zawartości domyślnego folderu roboczego.

## Aktualizacje

Podczas pracy Sidekick sprawdza dostępność aktualizacji co 48 godzin i wyświetla w aplikacji jedno powiadomienie o każdej nowej wersji. Aby sprawdzić wcześniej, wybierz **Check Update** w menu ikony w zasobniku lub **Settings → About → Check for Updates**.

W **Settings → About** wybierz **Update Now**, aby rozpocząć pobieranie. Sidekick zweryfikuje pobrany plik, zastąpi aplikację w folderze z prawem zapisu i uruchomi się ponownie, jeśli nic nie jest w toku. Jeśli pobieranie się nie powiedzie, wybierz **Retry Update**. Po ponownym uruchomieniu zapisz swoją pracę i wybierz **Refresh now**, aby wczytać nowy interfejs.

Jeśli trwa sesja, działa terminal lub w tle wykonuje się Hook, Sidekick zainstaluje aktualizację bez ponownego uruchamiania. Poczekaj na zakończenie pracy, wybierz **Quit** z menu ikony w zasobniku i ponownie otwórz Sidekick. Samo zamknięcie karty przeglądarki nie wyłącza aplikacji.

Przypomnienie o ponownym uruchomieniu pozostaje widoczne po przejściu na inną stronę. Aby je ukryć, wybierz **Later**. Sidekick nadal sprawdza dostępność nowych wersji, ale przed instalacją kolejnej aktualizacji trzeba go ponownie uruchomić.

**Linux bez ikony w zasobniku:** Jeśli aplikację uruchomiono z menu aplikacji, otwórz Monitor systemu, wybierz własny proces `sidekick` i użyj opcji **Zakończ proces** (`SIGTERM`), a nie **Zabij proces**. Poczekaj, aż proces się zakończy, i otwórz Sidekick ponownie z menu aplikacji. Jeśli program działa w terminalu, naciśnij w nim `Ctrl+C`, a następnie powtórz polecenie uruchamiające.

## FAQ

**Czy Sidekick jest bezpłatny?**

Tak. Obecnie pobieranie i używanie aplikacji jest bezpłatne. Nie potrzebujesz abonamentu Sidekick. Aplikacja nie obejmuje środków na korzystanie z API, a zewnętrzni dostawcy mogą pobierać opłaty za użycie swoich usług.

**Skoro nie trzeba rejestrować się w chmurze, po co mi konto?**

Konto tworzone podczas pierwszej konfiguracji zabezpiecza lokalną instalację. To osobne konto, niezależne od kont u dostawców modeli.

**Czy potrzebuję klucza API? Czy mogę pracować offline?**

To zależy od modelu. Niektórzy dostawcy pozwalają się zalogować zamiast podawać klucz API. Z lokalnym serwerem, takim jak Ollama, i pobranym modelem możesz rozmawiać bez korzystania z API w chmurze. Wyszukiwanie w internecie i usługi zdalne nadal wymagają połączenia. Sidekick sprawdza też aktualizacje na GitHubie i może pobrać Bun do wykonywania skryptów.

**Czy kod źródłowy Sidekick jest otwarty?**

Nie. Udostępniamy skompilowaną aplikację. W tym repozytorium znajdziesz poradniki, pliki do pobrania i miejsce do zgłaszania problemów.

## Zgłaszanie problemów

[Zgłaszając problem](https://github.com/gihnius/sidekick/issues), podaj wersję Sidekick, system, procesor i kroki pozwalające odtworzyć problem. Nie publikuj kluczy, prywatnych rozmów ani plików.

Licencje komponentów zewnętrznych znajdziesz w pliku [`THIRD-PARTY-NOTICES.txt`](https://github.com/gihnius/sidekick/releases/latest/download/THIRD-PARTY-NOTICES.txt) dołączonym do każdego wydania.
