# PHP Login System

🇬🇧 [English](#-english) · 🇮🇹 [Italiano](#-italiano)

---

## 🇬🇧 English

### Description

A simple PHP authentication system with sign-up, login, a protected dashboard and logout. It uses MySQL with prepared statements, password hashing and PHP sessions, plus input validation, error messages and a show/hide password toggle.

It started from a basic school exercise (hardcoded credentials, no database, no sessions) and was extended into a more realistic version.

### Features

- User registration with email and password
- Login with credential check against the database
- Protected dashboard (redirects to login if not authenticated)
- Logout (session destroyed)
- Server-side validation (valid email, password of at least 8 characters)
- Error messages passed via session and shown above the form
- Password hashed with `password_hash()` and checked with `password_verify()`
- SQL injection protection with prepared statements
- Show/hide password button (JavaScript + SVG icons)

### Tech stack

PHP · MySQL (mysqli) · HTML5 · CSS3 · vanilla JavaScript

### Project structure

```
.
├── login.php          # Login form
├── signUp.php         # Registration form
├── dashboard.php      # Protected page
├── logOut.php         # Destroys the session
├── styles.css         # Styles
├── script.js          # Show/hide password toggle
├── assets/
│   ├── show.svg
│   └── hidden.svg
└── api/
    ├── apiLogIn.php   # Login logic
    └── apiSignUp.php  # Registration logic
```

### Requirements

- PHP 7.4+ with the `mysqli` extension
- MySQL or MariaDB
- A web server (Apache, Nginx, or `php -S`)

### Installation and usage

```bash
git clone https://github.com/pierfrancescoblancato/login.git
cd login
```

1. Copy the project into your web root (e.g. `/var/www/html/login-system`).
2. Create the database and table:
   ```sql
   CREATE DATABASE corso41;
   USE corso41;

   CREATE TABLE logData (
       id INT AUTO_INCREMENT PRIMARY KEY,
       email VARCHAR(255) NOT NULL UNIQUE,
       password VARCHAR(255) NOT NULL
   );
   ```
3. Set your database credentials in `api/apiLogIn.php` and `api/apiSignUp.php`:
   ```php
   $conn = new mysqli("localhost", "root", "your_password", "corso41");
   ```
4. Open `http://localhost/login-system/signUp.php`, create an account, then log in.

### How it works

1. **Sign-up**: `signUp.php` posts to `api/apiSignUp.php`, which validates the input, hashes the password and inserts the user into `logData`.
2. **Login**: `login.php` posts to `api/apiLogIn.php`, which fetches the user by email and verifies the password. On success it stores the email in `$_SESSION['email']`.
3. **Dashboard**: `dashboard.php` checks the session and shows the logged-in email.
4. **Logout**: `logOut.php` clears and destroys the session.

### Notes and known issues

- **File name case**: the code redirects to `logIn.php`, `login.php`, `logout.php` and `logOut.php` inconsistently. On Linux (case-sensitive) this breaks the links. Pick one name for each file and use it everywhere (for example `login.php` and `logout.php`).
- **Credentials in code**: the database user and password are hardcoded. For anything beyond local practice, move them to a config file or environment variables outside the web root, and do not use the MySQL `root` user.
- **Password sanitization at login**: `apiLogIn.php` runs `htmlspecialchars(strip_tags())` on the password. This can alter passwords containing `<`, `>`, `&` or quotes and stop them from matching. Use `trim()` only, as `apiSignUp.php` does.
- **Duplicate emails**: sign-up reports a generic database error if the email already exists. Handle it with a friendlier message.
- **Error output**: `htmlspecialchars` is applied to inputs before storing; it is better to store raw values and escape on output.
- The test credentials shown on the pages (`email@gmail.com` / `12345678`) work only after registering that account.
- **Forgot password**: the login page links to `passwordForget.php`, which does not exist yet.

### License

Educational project.

---

## 🇮🇹 Italiano

### Descrizione

Un semplice sistema di autenticazione in PHP con registrazione, login, dashboard protetta e logout. Usa MySQL con prepared statements, hashing delle password e sessioni PHP, oltre a validazione degli input, messaggi di errore e un pulsante per mostrare/nascondere la password.

Nasce da un esercizio scolastico di base (credenziali hardcoded, niente database, niente sessioni) ed è stato esteso in una versione più realistica.

### Funzionalità

- Registrazione utente con email e password
- Login con verifica delle credenziali sul database
- Dashboard protetta (reindirizza al login se non autenticati)
- Logout (sessione distrutta)
- Validazione lato server (email valida, password di almeno 8 caratteri)
- Messaggi di errore passati tramite sessione e mostrati sopra il form
- Password salvata con `password_hash()` e verificata con `password_verify()`
- Protezione da SQL injection con prepared statements
- Pulsante mostra/nascondi password (JavaScript + icone SVG)

### Tecnologie

PHP · MySQL (mysqli) · HTML5 · CSS3 · JavaScript puro

### Struttura del progetto

```
.
├── login.php          # Form di login
├── signUp.php         # Form di registrazione
├── dashboard.php      # Pagina protetta
├── logOut.php         # Distrugge la sessione
├── styles.css         # Stili
├── script.js          # Mostra/nascondi password
├── assets/
│   ├── show.svg
│   └── hidden.svg
└── api/
    ├── apiLogIn.php   # Logica di login
    └── apiSignUp.php  # Logica di registrazione
```

### Requisiti

- PHP 7.4+ con estensione `mysqli`
- MySQL o MariaDB
- Un web server (Apache, Nginx, oppure `php -S`)

### Installazione e avvio

```bash
git clone https://github.com/pierfrancescoblancato/login.git
cd login
```

1. Copia il progetto nella cartella del web server (es. `/var/www/html/login-system`).
2. Crea database e tabella:
   ```sql
   CREATE DATABASE corso41;
   USE corso41;

   CREATE TABLE logData (
       id INT AUTO_INCREMENT PRIMARY KEY,
       email VARCHAR(255) NOT NULL UNIQUE,
       password VARCHAR(255) NOT NULL
   );
   ```
3. Imposta le credenziali del database in `api/apiLogIn.php` e `api/apiSignUp.php`:
   ```php
   $conn = new mysqli("localhost", "root", "tua_password", "corso41");
   ```
4. Apri `http://localhost/login-system/signUp.php`, crea un account e poi fai il login.

### Come funziona

1. **Registrazione**: `signUp.php` invia i dati a `api/apiSignUp.php`, che valida l'input, calcola l'hash della password e inserisce l'utente in `logData`.
2. **Login**: `login.php` invia i dati a `api/apiLogIn.php`, che cerca l'utente per email e verifica la password. Se corretta, salva l'email in `$_SESSION['email']`.
3. **Dashboard**: `dashboard.php` controlla la sessione e mostra l'email dell'utente.
4. **Logout**: `logOut.php` svuota e distrugge la sessione.

### Note e problemi noti

- **Maiuscole nei nomi dei file**: il codice reindirizza a `logIn.php`, `login.php`, `logout.php` e `logOut.php` in modo incoerente. Su Linux (case-sensitive) i link non funzionano. Scegli un solo nome per file e usalo ovunque (ad esempio `login.php` e `logout.php`).
- **Credenziali nel codice**: utente e password del database sono scritti nel codice. Per usi diversi dall'esercitazione in locale, spostali in un file di configurazione o in variabili d'ambiente fuori dalla web root, e non usare l'utente `root` di MySQL.
- **Sanificazione della password nel login**: `apiLogIn.php` applica `htmlspecialchars(strip_tags())` alla password. Questo può alterare password con `<`, `>`, `&` o apici e farle non corrispondere. Usa solo `trim()`, come in `apiSignUp.php`.
- **Email duplicate**: se l'email esiste già, la registrazione mostra un errore generico del database. Conviene gestirlo con un messaggio più chiaro.
- **Escape dei dati**: `htmlspecialchars` viene applicato all'input prima del salvataggio; è meglio salvare il valore originale e fare l'escape in output.
- Le credenziali di test mostrate nelle pagine (`email@gmail.com` / `12345678`) funzionano solo dopo aver registrato quell'account.
- **Password dimenticata**: la pagina di login rimanda a `passwordForget.php`, che non esiste ancora.

### Licenza

Progetto didattico.

---

## Contacts · Contatti

**Pierfrancesco Blancato**

- 📧 Email: [pierfrancescoblancato@gmail.com](mailto:pierfrancescoblancato@gmail.com)
- 💼 LinkedIn: [pierfrancesco-blancato](https://www.linkedin.com/in/pierfrancesco-blancato/)
- 🐙 GitHub: [pierfrancescoblancato](https://github.com/pierfrancescoblancato)
