# heroku demo

Aplikacja Spring Boot 2.2 (Java 8) wystawiająca punkty mapy zaimportowane z Google Sheets (Google Apps Script) / CSV.

## Konfiguracja (zmienne środowiskowe)
- `SHEETS_IMPORT_URL` – adres wdrożenia Google Apps Script zwracającego JSON (wymagany do `/reload`).
- `CORS_ALLOWED_ORIGIN` – dozwolony origin dla CORS (domyślnie `*`; na produkcji ustaw konkretny adres).
- `PORT` – port HTTP (Heroku ustawia sam).

## Uruchomienie
    ./mvnw spring-boot:run
    ./mvnw -B verify

Wdrożenie na Heroku: `Procfile` i `system.properties` są w repo.
