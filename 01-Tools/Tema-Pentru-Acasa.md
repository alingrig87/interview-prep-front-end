# 📝 Tema pentru Acasă - Tools și Setup

## Obiectiv
Prin această temă vei practica toate conceptele învățate despre VS Code, Chrome DevTools, Git Bash și Git/GitHub.

---

## Exercițiul 1: Proiect Nou în VS Code (20 puncte)

### Cerințe:
1. Creează un folder nou pe Desktop numit `tema-tools`
2. Deschide-l în VS Code
3. Creează următoarea structură:
   ```
   tema-tools/
   ├── index.html
   ├── about.html
   ├── css/
   │   ├── style.css
   │   └── reset.css
   ├── js/
   │   └── main.js
   └── images/
   ```

### Pași:
- Folosește VS Code pentru a crea folderele și fișierele
- În `index.html`, creează o pagină HTML validă cu:
  - Un titlu în `<head>`
  - Un header cu navigare (link către `about.html`)
  - Un main cu conținut
  - Un footer
- În `css/style.css`, adaugă stiluri de bază (culori, fonturi)
- În `js/main.js`, adaugă un `console.log('Tema Tools!')`

### Verificare:
- [ ] Structura de foldere este corectă
- [ ] `index.html` este valid HTML
- [ ] CSS-ul este conectat corect
- [ ] JavaScript-ul este conectat corect

---

## Exercițiul 2: Scurtături VS Code (15 puncte)

### Cerințe:
În fișierul `index.html`, folosește următoarele scurtături:

1. **`Ctrl + D`**: Selectează toate aparițiile cuvântului "html" și înlocuiește-le cu "HTML"
2. **`Alt + ↓`**: Mută o linie de cod mai jos
3. **`Shift + Alt + ↓`**: Copiază o linie de cod
4. **`Ctrl + /`**: Comentează 3 linii de cod
5. **`Ctrl + P`**: Deschide rapid fișierul `style.css`
6. **`Ctrl + Shift + K`**: Șterge o linie de cod (poți să o adaugi înapoi)

### Verificare:
- [ ] Toate scurtăturile au fost folosite corect
- [ ] Fișierul este salvat (`Ctrl + S`)

---

## Exercițiul 3: Chrome DevTools (20 puncte)

### Cerințe:
1. Deschide `index.html` cu Live Server în VS Code
2. Deschide Chrome DevTools (`F12`)
3. Folosește selectorul de elemente (`Ctrl + Shift + C`) și:
   - Selectează header-ul
   - Modifică culoarea textului în DevTools (panoul Styles)
   - Modifică background-color-ul
4. În Console (`Ctrl + Shift + J`), scrie:
   ```javascript
   document.querySelector('h1').textContent = 'Modificat din Console!';
   ```
5. Modifică textul din footer folosind Console

### Verificare:
- [ ] DevTools deschis corect
- [ ] Elemente modificate în panoul Styles
- [ ] Cod JavaScript rulat în Console
- [ ] Modificările sunt vizibile în browser

---

## Exercițiul 4: Git Bash - Comenzi (20 puncte)

### Cerințe:
Deschide Git Bash în folderul `tema-tools` și execută:

1. **Verifică locația**: `pwd`
2. **Listează fișierele**: `ls -l`
3. **Creează un folder nou**: `mkdir assets`
4. **Creează un fișier nou**: `touch assets/logo.txt`
5. **Scrie text în fișier**: `echo "Logo placeholder" > assets/logo.txt`
6. **Vezi conținutul**: `cat assets/logo.txt`
7. **Copiază fișierul**: `cp assets/logo.txt assets/logo-backup.txt`
8. **Verifică copierea**: `ls assets/`
9. **Redenumește**: `mv assets/logo-backup.txt assets/backup-logo.txt`
10. **Șterge backup-ul**: `rm assets/backup-logo.txt`

### Verificare:
- [ ] Toate comenzile au fost executate cu succes
- [ ] Folderul `assets` există
- [ ] Fișierul `logo.txt` există și are conținut

---

## Exercițiul 5: Git - Repository Local (25 puncte)

### Cerințe:
1. **Inițializează Git**:
   ```bash
   git init
   ```

2. **Verifică statusul**:
   ```bash
   git status
   ```

3. **Creează un fișier `.gitignore`** cu următoarele:
   ```
   *.log
   *.tmp
   .DS_Store
   Thumbs.db
   ```

4. **Adaugă toate fișierele**:
   ```bash
   git add .
   ```

5. **Fă primul commit**:
   ```bash
   git commit -m "Initial commit: Created project structure"
   ```

6. **Modifică `index.html`** (adaugă un paragraf nou)

7. **Verifică modificările**:
   ```bash
   git status
   git diff
   ```

8. **Adaugă și commit modificarea**:
   ```bash
   git add index.html
   git commit -m "Added new paragraph to homepage"
   ```

9. **Vezi istoricul**:
   ```bash
   git log --oneline
   ```

### Verificare:
- [ ] Repository Git inițializat
- [ ] `.gitignore` creat corect
- [ ] Cel puțin 2 commit-uri făcute
- [ ] Istoricul arată corect

---

## Exercițiul 6: GitHub - Repository Online (BONUS - 10 puncte)

### Cerințe:
1. Creează un repository nou pe GitHub (nume: `tema-tools`)
2. Conectează proiectul local cu GitHub:
   ```bash
   git remote add origin https://github.com/username/tema-tools.git
   ```
3. Trimite codul pe GitHub:
   ```bash
   git push -u origin main
   ```

### Verificare:
- [ ] Repository creat pe GitHub
- [ ] Codul este vizibil pe GitHub
- [ ] Toate fișierele sunt acolo

---

## Checklist Final

### VS Code:
- [ ] Proiect creat cu structura corectă
- [ ] Scurtăturile folosite corect
- [ ] Live Server instalat și folosit

### Chrome DevTools:
- [ ] DevTools deschis și folosit
- [ ] Elemente modificate în Styles
- [ ] Console folosit pentru JavaScript

### Git Bash:
- [ ] Toate comenzile executate cu succes
- [ ] Fișiere și foldere create/manipulate

### Git/GitHub:
- [ ] Repository local creat
- [ ] Commit-uri făcute corect
- [ ] (BONUS) Codul este pe GitHub

---

## Livrare

1. **Salvează toate modificările** în VS Code
2. **Fă un commit final**:
   ```bash
   git add .
   git commit -m "Completed homework assignment"
   ```
3. **Dacă ai făcut BONUS**, push pe GitHub:
   ```bash
   git push
   ```

---
