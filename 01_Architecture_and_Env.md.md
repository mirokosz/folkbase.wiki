# Architektura i Wymagania Środowiskowe

## Architektura Systemu
FolkBase to aplikacja typu SPA (Single Page Application) zbudowana w podejściu Serverless.
- **Frontend:** React 18, TypeScript, Vite.
- **Backend/Baza:** Google Firebase (Firestore, Auth, Storage).
- **Styling:** Tailwind CSS (Mobile-First).


## Wymagania Środowiskowe

### Deweloper (Local Environment)
Aby uruchomić projekt lokalnie, wymagane jest następujące oprogramowanie:
* **System operacyjny:** Windows 10/11, macOS lub Linux.
* **Runtime:** Node.js (wersja zalecana: v18 LTS lub nowsza).
* **Menedżer pakietów:** npm (v9+) lub yarn.
* **Przeglądarka:** Chrome/Edge/Firefox (z silnikiem wspierającym ES6).
* **Git:** Do kontroli wersji.

### Infrastruktura Chmurowa (Produkcja)
Aplikacja jest hostowana i obsługiwana w całości przez infrastrukturę Google Firebase (Plan Blaze).
* **Hosting:** Firebase Hosting (serwowanie plików statycznych).
* **Baza Danych:** Cloud Firestore (NoSQL).
* **Autoryzacja:** Firebase Authentication.
* **Pliki:** Firebase Storage.

### Wymagania Sprzętowe (Klient)
Aplikacja działa w przeglądarce użytkownika końcowego.
* **Minimalne:** Smartfon z Android/iOS (ostatnie 2-3 wersje) lub komputer biurowy z 4GB RAM.
* **Zalecane:** Urządzenie z dostępem do kamery (dla modułu Skanera QR).
