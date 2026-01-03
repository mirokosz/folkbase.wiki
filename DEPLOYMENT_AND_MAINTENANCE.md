# Procedury Odbioru, Wdrożenia i Utrzymania

Dokument definiuje zasady przekazania gotowego produktu FolkBase, proces jego instalacji na środowisku docelowym oraz strategie utrzymania.

---

## 1. Procedura Odbioru Produktu

Ze względu na architekturę projektu, odbiór następuje na wersji wdrożonej do chmury Firebase (Production Environment).

### A. Weryfikacja Funkcjonalności (UAT)
Odbiór polega na weryfikacji działania aplikacji pod publicznym adresem URL (domena `*.web.app` lub `*.firebaseapp.com`).

**Scenariusze odbiorcze:**
1.  **Dostępność:** Aplikacja ładuje się poprawnie w przeglądarce.
2.  **Role:** Weryfikacja logowania na przygotowane konta testowe (Admin vs Member).
3.  **Procesy biznesowe:**
    * Przejście ścieżki: *Grafik -> Dodaj Wydarzenie -> Sprawdź widoczność u członka*.
    * Przejście ścieżki: *Profil -> Edycja zdjęcia -> Zapis*.

### B. Protokół Zgodności
Po pozytywnej weryfikacji następuje zamknięcie fazy developmentu (Code Freeze na branchu `main`). Ewentualne błędy krytyczne są naprawiane w trybie "Hotfix" i wdrażane ponownie.

---

## 2. Procedura Wdrożenia (Deployment)

FolkBase jest aplikacją typu Web App hostowaną w modelu Serverless. Wdrożenie polega na zbudowaniu plików statycznych i wysłaniu ich na serwery Google.

### A. Wymagania Wstępne
Osoba wdrażająca musi posiadać:
* Dostęp do repozytorium kodu (branch `main`).
* Zainstalowane środowisko `Node.js` oraz `Firebase CLI`.
* Konto Google z uprawnieniami do projektu Firebase.

### B. Konfiguracja "Seed Data" (Pierwsze uruchomienie)
System nie posiada publicznej rejestracji. Pierwsze konto Administratora należy utworzyć ręcznie:
1.  Zaloguj się do **Firebase Console**.
2.  Przejdź do sekcji **Authentication** -> **Users**.
3.  Kliknij "Add user" i podaj adres e-mail oraz hasło dla Głównego Administratora.
4.  (Opcjonalnie) W bazie Firestore (kolekcja `members`) ustaw dla tego użytkownika pole `role: 'admin'`.

### C. Proces Instalacji (Krok po kroku)

1.  **Zalogowanie do chmury:**
    W terminalu wpisz:
    ```bash
    firebase login
    ```
2.  **Budowa aplikacji (Build):**
    Skompiluj kod TypeScript do wersji produkcyjnej:
    ```bash
    npm run build
    ```
    *Wynik: Utworzenie katalogu `/dist` ze zoptymalizowanymi plikami.*

3.  **Wdrożenie (Deploy):**
    Wyślij pliki na hosting:
    ```bash
    firebase deploy
    ```
    *Komenda automatycznie wykrywa ustawienia w pliku `firebase.json` i publikuje aplikację.*

---

## 3. Konfiguracja Usług Zewnętrznych

### EmailJS (Powiadomienia)
Obsługa wysyłki maili jest zintegrowana w kodzie aplikacji.
* **Lokalizacja konfiguracji:** Plik `src/utils/emailNotification.ts`.
* **Wymagane klucze:** `SERVICE_ID`, `TEMPLATE_ID`, `PUBLIC_KEY`.
* **Uwaga:** W przypadku zmiany konta EmailJS, należy zaktualizować te stałe w kodzie źródłowym i ponownie wdrożyć aplikację (procedura Deploy).

---

## 4. Polityka Kopii Zapasowych (Backup)

Za bezpieczeństwo fizyczne danych odpowiada dostawca chmury (Google Cloud Platform). Poniższa procedura dotyczy logicznej kopii danych.

### A. Odpowiedzialność
Administrator Systemu jest zobowiązany do okresowego eksportu danych, aby zabezpieczyć się przed przypadkowym usunięciem danych przez użytkowników (błąd ludzki).

### B. Procedura Backup (Ręczna)
Ze względu na darmowy plan taryfowy (Spark), zaleca się ręczny eksport krytycznych kolekcji (`members`, `schedule`, `repertoire`).

1.  Wejdź do **Google Cloud Console** (powiązanej z projektem Firebase).
2.  Uruchom **Cloud Shell**.
3.  Wykonaj komendę eksportu do dedykowanego Bucketu:
    ```bash
    gcloud firestore export gs://[NAZWA_BUCKETU_BACKUP]
    ```

---

## 5. Procedura Odtworzenia Systemu (Disaster Recovery)

W przypadku awarii krytycznej (np. usunięcie projektu, błędne nadpisanie danych).

### Scenariusz: Awaria Aplikacji (Frontend)
1.  Pobierz ostatnią stabilną wersję kodu z gałęzi `main`.
2.  Uruchom komendę `npm run build` oraz `firebase deploy`.
3.  Czas przywrócenia dostępności: < 10 minut.

### Scenariusz: Utrata Danych
1.  Zablokuj dostęp do aplikacji (np. wyłączając hosting), aby uniknąć niespójności.
2.  W konsoli Google Cloud zaimportuj dane z ostatniej kopii zapasowej:
    ```bash
    gcloud firestore import gs://[NAZWA_BUCKETU_BACKUP]/[DATA_KOPII]
    ```
3.  Zweryfikuj poprawność danych (czy lista członków jest widoczna).
4.  Przywróć działanie aplikacji.