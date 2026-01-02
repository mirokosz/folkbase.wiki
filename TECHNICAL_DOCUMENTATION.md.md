# Dokumentacja Techniczna Systemu FolkBase

**Wersja:** 1.0 (Code Freeze)  
**Status:** Release Candidate  
**Technologia:** React, TypeScript, Firebase

---

## 1. Architektura i Wymagania Środowiskowe

### Przegląd Architektury
FolkBase to aplikacja typu SPA (Single Page Application) realizująca podejście **Serverless**. Aplikacja kliencka (Frontend) komunikuje się bezpośrednio z usługami chmurowymi (Backend-as-a-Service), eliminując potrzebę utrzymywania własnego serwera aplikacyjnego.

* **Frontend:** React 18 (Vite), TypeScript.
* **UI/UX:** Tailwind CSS (podejście Mobile-First).
* **Backend & Baza:** Google Firebase (Ecosystem).
* **Routing:** React Router DOM v6.

### Wymagania Środowiskowe

#### Deweloper (Środowisko Lokalne)
* **System operacyjny:** Windows 10/11, macOS, Linux.
* **Runtime:** Node.js (v18 LTS lub nowszy).
* **Package Manager:** npm (v9+).
* **Edytor:** VS Code (zalecany z wtyczkami ESLint, Prettier).
* **Git:** Wymagany do kontroli wersji.

#### Infrastruktura Chmurowa (Produkcja)
System jest w całości hostowany w chmurze Google Firebase:
1.  **Firebase Hosting:** Serwowanie plików statycznych (build).
2.  **Cloud Firestore:** Baza danych NoSQL.
3.  **Firebase Authentication:** Zarządzanie tożsamością.
4.  **Firebase Storage:** Przechowywanie multimediów (zdjęcia profilowe, zdjęcia strojów).

---

## 2. Dokumentacja Bazy Danych (Firestore)

### Środowisko
Baza danych to **Cloud Firestore** – nierelacyjna baza dokumentowa (NoSQL). Dane zorganizowane są w **Kolekcje** i **Dokumenty**.

### Struktura Danych (Schema)

Wszystkie dane zespołu znajdują się w głównej ścieżce: `teams/folkbase/...`

#### 1. Kolekcja `members` (Użytkownicy)
Przechowuje dane o członkach zespołu.
* **ID Dokumentu:** `UID` (zbieżne z Firebase Auth).
* **Model:**
    * `firstName` (string): Imię.
    * `lastName` (string): Nazwisko.
    * `email` (string): Adres e-mail.
    * `role` (string): `admin` | `instructor` | `member`.
    * `status` (string): `active` | `disabled`.
    * `photoUrl` (string, opcjonalne): URL do avatara.
    * `birthDate` (string, YYYY-MM-DD): *Dane wrażliwe*.
    * `pesel`, `idNumber`, `address`: *Dane wrażliwe (chronione warstwą widoku)*.

#### 2. Kolekcja `schedule` (Wydarzenia)
Centralny grafik prób i występów.
* **ID Dokumentu:** Automatyczny hash.
* **Model:**
    * `title` (string): Tytuł wydarzenia.
    * `type` (string): `rehearsal` | `concert` | `workshop`.
    * `startDate`, `endDate` (Timestamp): Czas trwania.
    * `location` (string): Miejsce.
    * `attendees` (array<string>): Tablica UID obecnych członków.
    * `program` (array<object>): Lista utworów (dla koncertów).

#### 3. Kolekcja `repertoire` (Repertuar)
Baza wiedzy o tańcach i utworach.
* **Model:**
    * `title` (string).
    * `type` (string): `song` | `dance`.
    * `difficulty` (string): `easy` | `medium` | `hard`.
    * `youtubeLink` (string): Link do wideo instruktażowego.

#### 4. Kolekcja `costumes` (Magazyn)
Inwentarz elementów strojów.
* **Model:**
    * `name` (string).
    * `quantity` (number): Ilość dostępna w magazynie.
    * `sizeRange` (string): np. "36-42".
    * `imageUrl` (string): Link do zdjęcia w Storage.

#### 5. Subkolekcje
* `members/{uid}/assignments`: Historia wypożyczeń strojów dla danego członka.

---

## 3. Dokumentacja API i Integracje

### Rodzaj API
Aplikacja nie korzysta z tradycyjnego REST API. Komunikacja odbywa się poprzez **Firebase Web SDK** (v9, modularne), które łączy się bezpośrednio z usługami Google za pomocą protokołu WebSocket/HTTP2.

### Integracje Zewnętrzne

#### 1. EmailJS (`@emailjs/browser`)
* **Cel:** Wysyłanie powiadomień e-mail (np. o nowej ankiecie) bez własnego serwera SMTP.
* **Konfiguracja:** Wymaga zmiennych `SERVICE_ID`, `TEMPLATE_ID`, `PUBLIC_KEY`.
* **Ograniczenia:** Limit darmowy do 200 maili miesięcznie.

#### 2. QR Scanner (`@yudiel/react-qr-scanner`)
* **Cel:** Odczyt kodów QR w module obecności.
* **Wymagania:** Aplikacja musi być serwowana przez **HTTPS** (wymóg przeglądarki dla dostępu do kamery).

#### 3. jsPDF (`jspdf`, `jspdf-autotable`)
* **Cel:** Generowanie plików PDF po stronie klienta (Raporty ankiet, Planery koncertów).
* **Hack:** Wymaga wstrzyknięcia niestandardowej czcionki (Base64), aby obsługiwać polskie znaki (UTF-8).

---

## 4. Biblioteki Wewnętrzne (Internals)

Dokumentacja kluczowych modułów stworzonych na potrzeby projektu.

### A. `AuthContext` (`src/context/AuthContext.tsx`)
* **Opis:** Globalny stan użytkownika.
* **Interfejs:** Udostępnia obiekty `user` (techniczny) i `profile` (biznesowy) oraz metody `logout`.
* **Logika:** Przy starcie aplikacji nasłuchuje sesji Firebase. Jeśli użytkownik jest zalogowany, automatycznie pobiera jego szczegółowe dane z kolekcji `members`.

### B. `pdfHelper` (`src/utils/pdfHelper.ts`)
* **Opis:** Wrapper na bibliotekę jsPDF.
* **Funkcja:** `applyPolishFont(doc)`.
* **Działanie:** Ładuje czcionkę *Roboto-Regular* z pliku `fonts.ts` i ustawia ją jako aktywną w dokumencie PDF, rozwiązując problem "krzaków" zamiast polskich liter.

### C. `emailNotification` (`src/utils/emailNotification.ts`)
* **Opis:** Serwis powiadomień.
* **Funkcja:** `sendNotificationToAll(data)`.
* **Działanie:** Pobiera z bazy listę wszystkich członków o statusie `active`, ekstrahuje ich adresy e-mail, a następnie wysyła żądanie do API EmailJS.

---

## 5. Procedury Uruchomienia i Cykl Pracy

### Procedura Onboarding (Dla nowego dewelopera)

1.  **Pobranie kodu:**
    `git clone <REPO_URL>`
2.  **Instalacja zależności:**
    `npm install`
3.  **Konfiguracja środowiska:**
    Utwórz plik `.env` w głównym katalogu i wklej klucze konfiguracyjne Firebase (dostępne u Administratora):
    ```env
    VITE_FIREBASE_API_KEY=...
    VITE_FIREBASE_AUTH_DOMAIN=...
    VITE_FIREBASE_PROJECT_ID=folkbase
    ...
    ```
4.  **Uruchomienie serwera deweloperskiego:**
    `npm run dev` (Dostęp pod `http://localhost:5173`)

### Proces Budowy (Build)
Model pracy oparty o **Feature Branch Workflow**.
1.  Zmiany wprowadzane są na osobnych branchach.
2.  Zatwierdzenie zmian poprzez **Pull Request** do gałęzi `main`.
3.  Budowa wersji produkcyjnej komendą:
    `npm run build`
    (Tworzy zoptymalizowany katalog `/dist`).

### Procedury Testowe
Ze względu na status "Code Freeze", obowiązują **Manualne Testy Akceptacyjne** przed każdym wdrożeniem:
* [ ] Logowanie (poprawne i błędne dane).
* [ ] CRUD Wydarzeń (Dodanie/Edycja/Usunięcie).
* [ ] Ścieżka Obecności (Generowanie QR -> Skanowanie -> Weryfikacja statusu).
* [ ] Ochrona Danych (Weryfikacja widoczności danych wrażliwych na koncie Member vs Admin).