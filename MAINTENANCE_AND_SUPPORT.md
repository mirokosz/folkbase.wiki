# 6. Utrzymanie, Rozwój i Monitorowanie Systemu

Dokument opisuje zasady wersjonowania aplikacji FolkBase, procedury zgłaszania i naprawy błędów oraz strategię monitorowania wydajności w środowisku chmurowym.

---

## 1. Rozbudowa i Wersjonowanie Systemu

System wykorzystuje **Wersjonowanie Semantyczne (SemVer 2.0.0)** w formacie `X.Y.Z` (Major.Minor.Patch).

### Zasady numeracji wersji:
* **Z (Patch):** `1.0.1` -> `1.0.2`
    * Drobne poprawki błędów (Bugfixes).
    * Zmiany nieznaczące (literówki, drobne stylowanie CSS).
    * Nie wymagają migracji danych.
* **Y (Minor):** `1.0.0` -> `1.1.0`
    * Dodanie nowych funkcjonalności (np. nowy moduł "Finanse").
    * Zmiany kompatybilne wstecz (aplikacja nadal działa na starej strukturze bazy).
* **X (Major):** `1.0.0` -> `2.0.0`
    * Gruntowna przebudowa architektury (np. migracja z Firebase na SQL).
    * Zmiany zrywające kompatybilność wsteczną (Breaking Changes).

### Procedura Podnoszenia Wersji
1.  **Release Cycle:** Czas wydania nowej wersji jest **zmienny** i zależy od ukończenia funkcjonalności (Feature-driven development).
2.  **Release Notes:** Każdemu wydaniu towarzyszy plik `CHANGELOG.md` w repozytorium, zawierający listę zmian dla deweloperów i administratorów.
3.  **Wsteczna Kompatybilność:** Ze względu na charakter aplikacji (SPA), użytkownik końcowy zawsze otrzymuje najnowszą wersję po odświeżeniu przeglądarki.
    * *Ryzyko:* Struktura dokumentów w bazie danych Firestore.
    * *Zasada:* Przy dodawaniu nowych pól do bazy, kod frontendu musi obsługiwać ich brak w starych dokumentach (wartości domyślne), aby uniknąć błędów u użytkowników z "zcache'owaną" wersją aplikacji.

---

## 2. Serwisowanie i Obsługa Błędów

### Backlog Błędów
Wszystkie błędy i usterki są rejestrowane w systemie **GitHub Issues**. Każde zgłoszenie musi zawierać: opis błędu, kroki do reprodukcji oraz (opcjonalnie) zrzut ekranu.

### Kategorie Błędów i SLA (Service Level Agreement)

| Kategoria | Opis | Czas Reakcji | Czas Naprawy |
| :--- | :--- | :--- | :--- |
| **Krytyczny** | Aplikacja nie działa, utrata danych, brak możliwości logowania. | < 4h | < 24h (Hotfix) |
| **Ważny** | Kluczowa funkcja nie działa (np. Skaner QR), ale istnieje obejście (ręczna obecność). | < 24h | Następny Sprint |
| **Normalny** | Błąd UI, literówka, błąd nieblokujący pracy. | < 3 dni | Backlog |

### Kanały Zgłoszeniowe
1.  **Dla Członków Zespołu:** Bezpośrednie zgłoszenie do Instruktora/Admina lub e-mail na adres techniczny (`support@folkbase.app` - alias).
2.  **Dla Administratora:** Utworzenie zgłoszenia "Bug Report" w repozytorium GitHub.

### Procedura Naprawcza (Hotfix)
W przypadku błędu krytycznego na produkcji:
1.  Utworzenie gałęzi `hotfix/opis-bledu` bezpośrednio z `main`.
2.  Naprawa usterki i testy lokalne.
3.  Szybki Deploy (`npm run build` + `firebase deploy`).
4.  Scalenie zmian wstecz do gałęzi deweloperskich.

---

## 3. Testy Wydajnościowe i Monitorowanie

Ze względu na architekturę Serverless, monitorowanie skupia się na limitach usług chmurowych oraz wydajności klienta (przeglądarki).

### A. Limity Chmurowe (Firebase Quotas)
Aplikacja działa w planie Spark (Darmowym). Monitorowanie odbywa się w konsoli Firebase ("Usage").

**Kluczowe wskaźniki (Granice Systemu):**
* **Firestore Reads:** Limit 50,000 odczytów / dzień.
    * *Optymalizacja:* Aplikacja wykorzystuje `onSnapshot` tylko tam, gdzie to konieczne, oraz indeksy proste.
* **Firestore Writes:** Limit 20,000 zapisów / dzień.
* **Storage Bandwidth:** Limit 1 GB transferu / dzień.

### B. Wydajność Interfejsu (Frontend Performance)
Testy wydajności UI przeprowadzane są za pomocą narzędzia **Google Lighthouse** wbudowanego w przeglądarkę Chrome.

**Obszary badania:**
* **FCP (First Contentful Paint):** Czas do wyświetlenia pierwszego elementu (np. Loadera).
* **Rendering list:** Płynność przewijania listy obecności i członków (zastosowanie wirtualizacji przy dużych zbiorach danych).
* **RWD:** Testy responsywności na urządzeniach mobilnych (Chrome DevTools -> Device Mode) symulujące słabsze procesory (CPU Throttling 4x).

### C. Testy Mobilne
Jako aplikacja "Mobile-First", FolkBase jest weryfikowana na:
1.  **Symulatorach:** Chrome DevTools (iPhone SE, Pixel 5).
2.  **Urządzeniach fizycznych:** Testy manualne na systemach Android (Chrome) oraz iOS (Safari) w celu weryfikacji dostępu do kamery dla modułu QR.