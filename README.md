Projekt polega na nauce gita.

Źródła: https://www.markdownguide.org/basic-syntax/

## Continuous Integration

Projekt korzysta z automatycznego workflow **GitHub Actions** (`.github/workflows/build.yaml`), który sprawdza strukturę repozytorium, buduje i uruchamia aplikację oraz zapisuje gotową paczkę wynikową jako artefakt.

### Zdarzenia uruchamiające workflow
Pipeline uruchamia się automatycznie przy:
* **push** na gałąź `main`,
* **pull_request** skierowanym do gałęzi `main`,
* **workflow_dispatch** (ręczne uruchomienie z poziomu zakładki Actions).

### Konfiguracja środowiska
* **Sprawdzany projekt:** `./Projekt-informatyka.csproj`
* **Wersja .NET:** `10.0.x`

### Wykonywane kontrole i kroki
1. **Check repository structure:** uruchomienie skryptu Bash (`scripts/check-repository.sh`), który sprawdza, czy podano ścieżkę do projektu, czy plik `.csproj` istnieje oraz czy `README.md` nie jest pusty. W przypadku błędu skrypt przerywa działanie z kodem wyjścia `1`.
2. **Restore dependencies:** pobranie zależności projektu (`dotnet restore`).
3. **Build project:** kompilacja aplikacji w trybie `Release` (`dotnet build --configuration Release --no-restore`).
4. **Publish project:** przygotowanie gotowych plików aplikacji w katalogu `./artifacts/app` (`dotnet publish --configuration Release --no-restore --output ./artifacts/app`).
5. **Upload build artifact:** wysłanie skompilowanej paczki do GitHub Actions.
6. **Run project:** uruchomienie zbudowanej aplikacji w celu weryfikacji działania (`dotnet run --project "$PROJECT_PATH" --configuration Release --no-build`).

### Artefakt kompilacji
* **Nazwa artefaktu:** `app-<sha>` (gdzie `<sha>` to pełny skrót commita, z którego powstała paczka, np. `app-9af09bc2cfd2610d0dbf5749ffa563dbd0ee685e`).
* **Czas przechowywania:** 7 dni (`retention-days: 7`).

### Gdzie znaleźć logi i artefakty na GitHubie?
1. Wejdź w zakładkę **Actions** w górnym menu repozytorium (lub kliknij **Details** przy kontrolach wewnątrz otwartego Pull Requesta).
2. Wybierz konkretne uruchomienie workflow z listy, aby otworzyć stronę podsumowania.
3. **Logi:** kliknij job **build**, a następnie rozwiń wybrany krok, aby przejrzeć jego wyjście lub komunikat błędu.
4. **Artefakty:** na dole strony podsumowania uruchomienia znajduje się sekcja **Artifacts**, z której można pobrać archiwum `.zip` z gotową aplikacją.