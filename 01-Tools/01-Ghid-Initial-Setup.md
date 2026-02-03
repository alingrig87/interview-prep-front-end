# Ghid Complet: Setup Initial pentru Front-End Development

## 📚 Cuprins
1. [VS Code - Primul Pas](#1-vs-code---primul-pas)
2. [Chrome DevTools - Inspectarea Paginilor](#2-chrome-devtools---inspectarea-paginilor)
3. [Git Bash - Comenzi de Bază](#3-git-bash---comenzi-de-bază)
4. [Git și GitHub - Controlul Versiunilor](#4-git-și-github---controlul-versiunilor)

---

## 1. VS Code - Primul Pas

### Ce este VS Code?

**Visual Studio Code** (sau VS Code) este un editor de cod gratuit și foarte popular. Este ca un "Word pentru programatori" - un loc unde scrii cod, dar are multe funcții speciale care te ajută să scrii cod mai rapid și mai ușor.

### Instalarea VS Code

1. **Descarcă VS Code:**
   - Mergi la: https://code.visualstudio.com/
   - Click pe "Download for Windows"
   - Rulează fișierul descărcat
   - Bifează "Add to PATH" în timpul instalării (important!)

2. **Prima deschidere:**
   - VS Code se deschide automat
   - Alege tema (Dark/Light) - recomand Dark pentru ochi
   - Gata! Ai instalat VS Code

### Interfața VS Code - Explicație Simplă

- **Sidebar stânga**: Vezi fișierele proiectului tău
- **Editor central**: Aici scrii codul
- **Terminal jos**: Aici rulezi comenzi (ca Git Bash)
- **Panou dreapta**: Extensii, Git, etc.

### Exercițiu 1: Creează Primul Tău Proiect

**Pași:**
1. Deschide VS Code
2. Click pe `File → Open Folder` (sau `Ctrl + K, Ctrl + O`)
3. Creează un folder nou pe Desktop numit `primul-meu-proiect`
4. Selectează acel folder în VS Code

**Ce vezi?**
- Sidebar-ul arată folderul tău (momentan gol)
- Editor-ul este gol, așteaptă să scrii ceva

### Exercițiu 2: Creează Primul Tău Fișier

**Pași:**
1. În sidebar, click dreapta pe folderul `primul-meu-proiect`
2. Selectează `New File`
3. Numește-l `index.html`
4. Scrie în el:
   ```html
   <!DOCTYPE html>
   <html>
   <head>
     <title>Primul meu site</title>
   </head>
   <body>
     <h1>Bună ziua!</h1>
     <p>Acesta este primul meu fișier HTML.</p>
   </body>
   </html>
   ```
5. Salvează cu `Ctrl + S`

**Ce ai învățat?**
- Cum creezi un fișier nou în VS Code
- Cum scrii și salvezi cod

### Exercițiu 3: Creează Structura unui Proiect

**Pași:**
1. În sidebar, click dreapta pe `primul-meu-proiect`
2. Selectează `New Folder`
3. Numește-l `css`
4. Click dreapta pe `css` → `New File` → `style.css`
5. Scrie în `style.css`:
   ```css
   body {
     font-family: Arial, sans-serif;
     background-color: #f0f0f0;
   }
   
   h1 {
     color: blue;
   }
   ```
6. Creează un alt folder `js`
7. În `js`, creează `script.js` cu:
   ```javascript
   console.log('Salut din JavaScript!');
   ```
8. Modifică `index.html` să includă CSS și JS:
   ```html
   <!DOCTYPE html>
   <html>
   <head>
     <title>Primul meu site</title>
     <link rel="stylesheet" href="css/style.css">
   </head>
   <body>
     <h1>Bună ziua!</h1>
     <p>Acesta este primul meu fișier HTML.</p>
     <script src="js/script.js"></script>
   </body>
   </html>
   ```

**Structura ta arată așa:**
```
primul-meu-proiect/
  ├── index.html
  ├── css/
  │   └── style.css
  └── js/
      └── script.js
```

### Scurtături Super Importante în VS Code

#### Navigare Rapidă:
- `Ctrl + P` - Deschide orice fișier rapid (scrii numele și apare)
- `Ctrl + B` - Ascunde/arată sidebar-ul
- `Ctrl + J` - Ascunde/arată terminalul
- `Ctrl + \` - Împarte ecranul în două (vezi 2 fișiere simultan)

#### Editare Rapidă:
- `Ctrl + /` - Comentează/decomentează linia
- `Alt + ↑` - Mută linia în sus
- `Alt + ↓` - Mută linia în jos
- `Shift + Alt + ↑` - Copiază linia deasupra
- `Shift + Alt + ↓` - Copiază linia dedesubt
- `Ctrl + D` - Selectează următorul cuvânt identic (foarte util!)
- `Ctrl + Shift + K` - Șterge linia întreagă

#### Căutare:
- `Ctrl + F` - Caută în fișierul curent
- `Ctrl + H` - Caută și înlocuiește
- `Ctrl + Shift + F` - Caută în toate fișierele proiectului

#### Altele:
- `Ctrl + ,` - Deschide setările
- `Ctrl + Shift + P` - Command Palette (comenzi rapide)
- `Ctrl + S` - Salvează (foarte important!)

### Exercițiu 4: Practică Scurtăturile

**Pași:**
1. Deschide `index.html`
2. Folosește `Ctrl + D` de 3 ori pe cuvântul "meu" - vezi cum se selectează toate aparițiile
3. Scrie "NOSTRU" pentru a le înlocui pe toate simultan
4. Folosește `Alt + ↓` pentru a muta o linie mai jos
5. Folosește `Ctrl + /` pentru a comenta o linie
6. Folosește `Ctrl + P` și scrie "style" - vezi cum apare `style.css`
7. Apasă Enter pentru a-l deschide

**Ce ai învățat?**
- Scurtăturile te fac mult mai rapid!

### Extensii Super Smechere pentru VS Code

#### 1. **Live Server** (MUST HAVE!)
- **Cum o găsești**: Click pe iconița Extensions (`Ctrl + Shift + X`), caută "Live Server"
- **De ce e smechere**: Când modifici HTML/CSS, pagina se actualizează automat în browser!
- **Cum o folosești**: 
  1. Click dreapta pe `index.html`
  2. Selectează "Open with Live Server"
  3. Browser-ul se deschide automat
  4. Modifică ceva în VS Code → salvează → vezi schimbarea instant în browser!

#### 2. **Prettier - Code Formatter**
- **Cum o găsești**: Caută "Prettier" în Extensions
- **De ce e smechere**: Formatează automat codul frumos când salvezi
- **Cum o configurezi**: Vezi mai jos

#### 3. **Auto Rename Tag**
- **Cum o găsești**: Caută "Auto Rename Tag"
- **De ce e smechere**: Când schimbi `<div>` în `<section>`, se schimbă automat și tag-ul de închidere!

#### 4. **GitLens**
- **Cum o găsești**: Caută "GitLens"
- **De ce e smechere**: Vezi cine a scris fiecare linie de cod și când (foarte util când lucrezi în echipă)

### Configurare VS Code - settings.json

**Cum deschizi settings.json:**
1. `Ctrl + Shift + P`
2. Scrie "Preferences: Open User Settings (JSON)"
3. Apasă Enter

**Copiază această configurare:**

```json
{
  // Editor - mărime font
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.formatOnSave": true,
  "editor.formatOnPaste": true,
  
  // Salvare automată
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  
  // Terminal - folosește Git Bash
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  
  // Prettier
  "prettier.singleQuote": true,
  "prettier.semi": true,
  "prettier.tabWidth": 2
}
```

**Ce face fiecare setare:**
- `fontSize: 14` - Mărimea textului
- `tabSize: 2` - Când apeși Tab, sare 2 spații (standard pentru front-end)
- `formatOnSave: true` - Formatează codul automat când salvezi
- `autoSave: "afterDelay"` - Salvează automat după 1 secundă de inactivitate

### Exercițiu 5: Instalează și Testează Live Server

**Pași:**
1. Instalează extensia Live Server (vezi mai sus)
2. În proiectul tău `primul-meu-proiect`, deschide `index.html`
3. Click dreapta pe `index.html` → "Open with Live Server"
4. Browser-ul se deschide cu pagina ta
5. În VS Code, modifică textul din `<h1>` în "Salut din VS Code!"
6. Salvează (`Ctrl + S`)
7. **Vezi magia**: Browser-ul se actualizează automat! 🎉

---

## 2. Chrome DevTools - Inspectarea Paginilor

### Ce sunt DevTools?

**Chrome DevTools** sunt unelte speciale în browser care te ajută să vezi cum funcționează o pagină web. Poți vedea HTML-ul, CSS-ul, JavaScript-ul și poți modifica totul în timp real!

### Cum Deschizi DevTools?

**3 moduri super simple:**
1. Apasă `F12` - cel mai rapid!
2. Click dreapta pe orice element → "Inspect"
3. `Ctrl + Shift + I` - deschide DevTools

### Panoul Elements - Inspectarea HTML

**Ce vezi:**
- **Stânga**: HTML-ul paginii (structura)
- **Dreapta**: CSS-ul aplicat elementului selectat

**Cum funcționează:**
1. Deschide DevTools (`F12`)
2. În panoul Elements (stânga), vezi toate tag-urile HTML
3. Click pe un element → vezi CSS-ul lui în dreapta
4. Poți modifica direct în DevTools!

### Exercițiu 6: Inspectează Google.com

**Pași:**
1. Deschide Chrome
2. Mergi la https://www.google.com
3. Apasă `F12` (DevTools se deschide)
4. Click pe iconița de selector (stânga sus în DevTools) sau apasă `Ctrl + Shift + C`
5. Mută mouse-ul peste logo-ul Google
6. Click pe logo
7. **Vezi**: În panoul Elements, elementul `<img>` este evidențiat
8. În panoul Styles (dreapta), vezi toate stilurile CSS

**Experimentează:**
- În panoul Styles, găsește `width` sau `height`
- Dublu-click pe valoare și schimb-o (ex: `width: 500px`)
- **Vezi**: Logo-ul se schimbă instant! (doar pe computerul tău)

### Exercițiu 7: Modifică Textul unei Pagini

**Pași:**
1. Pe Google.com, cu DevTools deschis
2. Click pe selector (`Ctrl + Shift + C`)
3. Click pe textul "Google" (sau orice text)
4. În panoul Elements, dublu-click pe textul din HTML
5. Scrie "Test 123"
6. Apasă Enter
7. **Vezi**: Textul s-a schimbat pe pagină! (doar pentru tine, nu permanent)

### Panoul Console - Rulează JavaScript

**Ce face:**
- Poți rula cod JavaScript direct în browser
- Vezi erori și mesaje
- Testează cod rapid

**Cum deschizi:**
- `Ctrl + Shift + J` - deschide direct la Console
- Sau click pe tab-ul "Console" în DevTools

### Exercițiu 8: Testează Console-ul

**Pași:**
1. Pe orice pagină web, deschide Console (`Ctrl + Shift + J`)
2. Scrie și apasă Enter:
   ```javascript
   console.log('Salut din Console!');
   ```
3. Vezi mesajul în consolă
4. Scrie:
   ```javascript
   document.querySelector('h1');
   ```
5. Vezi elementul HTML returnat
6. Scrie:
   ```javascript
   document.querySelector('h1').style.color = 'red';
   ```
7. **Vezi**: Primul `<h1>` din pagină devine roșu!

### Scurtături DevTools

- `F12` - Deschide/închide DevTools
- `Ctrl + Shift + C` - Activează selectorul de elemente
- `Ctrl + Shift + J` - Deschide Console
- `Ctrl + [` / `Ctrl + ]` - Schimbă între panouri
- `Esc` - Ascunde/arată Console (când ești în alt panou)

### Exercițiu 9: Inspectează Proiectul Tău

**Pași:**
1. Deschide proiectul tău `primul-meu-proiect` cu Live Server
2. Apasă `F12` în browser
3. Click pe selector (`Ctrl + Shift + C`)
4. Click pe textul "Bună ziua!"
5. În panoul Styles, modifică `color: blue` în `color: red`
6. **Vezi**: Textul devine roșu instant!
7. În Console, scrie:
   ```javascript
   document.querySelector('h1').textContent = 'Modificat din Console!';
   ```
8. **Vezi**: Textul se schimbă!

---

## 3. Git Bash - Comenzi de Bază

### Ce este Git Bash?

**Git Bash** este un terminal (fereastră neagră) unde scrii comenzi pentru a controla computerul. Este ca "Explorer-ul" dar cu text în loc de click-uri.

### Cum Deschizi Git Bash?

**2 moduri:**
1. În VS Code: `Ctrl + J` (deschide terminalul)
2. Separately: Click dreapta pe Desktop → "Git Bash Here"

### Comenzi de Bază - Navigare

#### `pwd` - Unde sunt?
```bash
pwd
```
**Ce face**: Arată folderul în care ești acum
**Exemplu output**: `/c/Users/Tu/Desktop`

#### `ls` - Ce fișiere sunt aici?
```bash
ls
```
**Ce face**: Listează toate fișierele și folderele din locația curentă
**Variante:**
- `ls -l` - Listare detaliată
- `ls -a` - Arată și fișierele ascunse

#### `cd` - Schimbă folderul
```bash
cd Desktop
cd primul-meu-proiect
cd ..
```
**Ce face**: 
- `cd nume_folder` - Intră în folder
- `cd ..` - Ieși dintr-un folder (mergi înapoi)
- `cd ~` - Mergi în folderul home (utilizator)

#### `mkdir` - Creează folder
```bash
mkdir test-folder
mkdir proiect-nou
```
**Ce face**: Creează un folder nou

#### `touch` - Creează fișier gol
```bash
touch test.txt
touch index.html
touch style.css
```
**Ce face**: Creează un fișier nou (gol)

#### `rm` - Șterge fișier
```bash
rm test.txt
rm -r test-folder
```
**Ce face**: 
- `rm nume_fisier` - Șterge un fișier
- `rm -r nume_folder` - Șterge un folder (cu tot conținutul)

**⚠️ ATENȚIE**: `rm` șterge permanent! Nu poți recupera!

### Exercițiu 10: Navighează cu Git Bash

**Pași:**
1. Deschide Git Bash (click dreapta pe Desktop → "Git Bash Here")
2. Scrie `pwd` - vezi unde ești
3. Scrie `ls` - vezi ce fișiere sunt pe Desktop
4. Scrie `cd primul-meu-proiect` (sau numele proiectului tău)
5. Scrie `pwd` - vezi că ai intrat în folder
6. Scrie `ls` - vezi fișierele proiectului
7. Scrie `cd ..` - ieși din folder
8. Scrie `pwd` - ești din nou pe Desktop

### Exercițiu 11: Creează Structură cu Git Bash

**Pași:**
1. În Git Bash, pe Desktop, scrie:
   ```bash
   mkdir proiect-bash
   cd proiect-bash
   ```
2. Creează structura:
   ```bash
   mkdir css
   mkdir js
   mkdir images
   touch index.html
   touch css/style.css
   touch js/script.js
   ```
3. Verifică cu `ls -R` (listare recursivă)
4. Deschide proiectul în VS Code:
   - `code .` (punct = folderul curent)
   - Sau manual: File → Open Folder → selectează `proiect-bash`

**Structura creată:**
```
proiect-bash/
  ├── index.html
  ├── css/
  │   └── style.css
  ├── js/
  │   └── script.js
  └── images/
```

### Comenzi Utile Suplimentare

#### `cat` - Vezi conținutul unui fișier
```bash
cat index.html
```

#### `echo` - Scrie text într-un fișier
```bash
echo "<h1>Salut</h1>" > index.html
echo "body { color: red; }" > css/style.css
```

#### `cp` - Copiază fișier
```bash
cp index.html index-backup.html
```

#### `mv` - Mută sau redenumește
```bash
mv index.html home.html  # Redenumește
mv style.css css/        # Mută în folder
```

### Exercițiu 12: Manipulează Fișiere cu Git Bash

**Pași:**
1. În `proiect-bash`, scrie:
   ```bash
   echo "<!DOCTYPE html>" > index.html
   echo "<html><body><h1>Test</h1></body></html>" >> index.html
   ```
   (>> adaugă la sfârșit, > suprascrie)
2. Verifică cu `cat index.html`
3. Copiază: `cp index.html backup.html`
4. Verifică cu `ls`
5. Șterge backup: `rm backup.html`

---

## 4. Git și GitHub - Controlul Versiunilor

### Ce este Git? (Explicație Simplă)

**Git** este ca un "Time Machine" pentru codul tău:
- **Salvează** versiuni ale codului (commit-uri)
- **Urmărește** toate modificările
- **Permite** să revii la versiuni anterioare dacă ceva merge rău
- **Ajută** când lucrezi în echipă

**GitHub** este ca "Google Drive pentru cod" - stochează codul tău online.

### Instalarea Git

1. **Descarcă Git:**
   - Mergi la: https://git-scm.com/download/win
   - Descarcă și instalează (click Next peste tot)

2. **Verifică instalarea:**
   Deschide Git Bash și scrie:
   ```bash
   git --version
   ```
   Ar trebui să vezi ceva ca: `git version 2.42.0`

### Configurarea Git (O Singură Dată)

**Deschide Git Bash și scrie:**

```bash
git config --global user.name "Prenume Nume"
git config --global user.email "email@example.com"
```

**Verifică:**
```bash
git config --list
```

### Comenzi Git de Bază

#### `git init` - Începe un proiect Git
```bash
git init
```
**Ce face**: Transformă folderul curent într-un "repository Git"

#### `git status` - Vezi ce s-a schimbat
```bash
git status
```
**Ce face**: Arată ce fișiere sunt modificate, noi sau șterse

#### `git add` - Pregătește fișierele pentru salvare
```bash
git add index.html        # Adaugă un fișier
git add .                 # Adaugă toate fișierele
git add css/              # Adaugă un folder întreg
```

#### `git commit` - Salvează o versiune
```bash
git commit -m "Mesaj care descrie ce ai făcut"
```
**Exemple de mesaje:**
- `git commit -m "Added navigation menu"`
- `git commit -m "Fixed CSS bug"`
- `git commit -m "Created homepage"`

#### `git log` - Vezi istoricul
```bash
git log
git log --oneline        # Versiune scurtă
```

### Exercițiu 13: Primul Tău Repository Git

**Pași:**
1. Deschide Git Bash în folderul `primul-meu-proiect`
2. Scrie:
   ```bash
   git init
   ```
3. Verifică cu:
   ```bash
   git status
   ```
   Vezi toate fișierele "untracked" (neurmărite)
4. Adaugă toate fișierele:
   ```bash
   git add .
   ```
5. Verifică din nou:
   ```bash
   git status
   ```
   Acum vezi "Changes to be committed"
6. Fă primul commit:
   ```bash
   git commit -m "Initial commit: Created project structure"
   ```
7. Vezi istoricul:
   ```bash
   git log
   ```

**Ce ai făcut?**
- Ai creat primul tău "snapshot" al proiectului!
- Git acum știe starea inițială a codului tău

### Exercițiu 14: Modifică și Commit

**Pași:**
1. În VS Code, modifică `index.html` (adaugă ceva nou)
2. Salvează (`Ctrl + S`)
3. În Git Bash, scrie:
   ```bash
   git status
   ```
   Vezi că `index.html` este "modified"
4. Adaugă modificarea:
   ```bash
   git add index.html
   ```
5. Fă commit:
   ```bash
   git commit -m "Updated homepage content"
   ```
6. Verifică istoricul:
   ```bash
   git log --oneline
   ```
   Vezi 2 commit-uri!

### GitHub - Crearea Contului

1. **Mergi la**: https://github.com
2. **Click**: "Sign up"
3. **Completează**: Username, Email, Parolă
4. **Verifică**: Email-ul (check inbox)

### Crearea unui Repository pe GitHub

1. **Pe GitHub**, click pe `+` (dreapta sus) → "New repository"
2. **Nume**: `test-repo` (sau orice vrei)
3. **Visibility**: Public sau Private
4. **NU** bifează "Add a README" (o facem manual)
5. **Click**: "Create repository"

### Conectarea Proiectului Local cu GitHub

**GitHub îți dă niște comenzi. Folosește acestea:**

```bash
# Conectează proiectul local cu GitHub
git remote add origin https://github.com/username/test-repo.git

# Trimite codul pe GitHub
git push -u origin main
```

**Dacă folosești `master` în loc de `main`:**
```bash
git branch -M main  # Schimbă numele branch-ului în main
git push -u origin main
```

### Exercițiu 15: Trimite Codul pe GitHub

**Pași:**
1. Pe GitHub, creează un repository nou (vezi mai sus)
2. Copiază URL-ul (ex: `https://github.com/username/test-repo.git`)
3. În Git Bash, în folderul proiectului tău:
   ```bash
   git remote add origin https://github.com/username/test-repo.git
   ```
4. Trimite codul:
   ```bash
   git push -u origin main
   ```
5. **Dacă cere username/password**: 
   - Username: username-ul tău GitHub
   - Password: folosește un "Personal Access Token" (vezi mai jos)

**Cum creezi Personal Access Token:**
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token
3. Bifează "repo" (toate)
4. Generate
5. **Copiază token-ul** (nu îl vei mai vedea!)
6. Folosește-l ca parolă când Git cere password

### Workflow Zilnic: Git în VS Code

**VS Code are integrare Git super bună!**

#### Pasul 1: Deschide Proiectul
- `File → Open Folder` → selectează proiectul

#### Pasul 2: Fă Modificări
- Editează fișierele normal

#### Pasul 3: Vezi Modificările
- Click pe iconița Git din sidebar (`Ctrl + Shift + G`)
- Vezi toate fișierele modificate

#### Pasul 4: Stage (Adaugă la Staging)
- Click pe `+` lângă fiecare fișier
- Sau click pe `+` lângă "Changes" pentru toate

#### Pasul 5: Commit
- Scrie mesajul în caseta de sus
- Apasă `Ctrl + Enter` sau click pe ✓

#### Pasul 6: Push
- Click pe `...` (sus în panoul Git)
- Selectează "Push"
- Sau `Ctrl + Shift + P` → "Git: Push"

### Exercițiu 16: Workflow Complet în VS Code

**Pași:**
1. Deschide `primul-meu-proiect` în VS Code
2. Modifică `index.html` (adaugă un paragraf nou)
3. Modifică `css/style.css` (schimbă o culoare)
4. Apasă `Ctrl + Shift + G` (panoul Git)
5. Vezi 2 fișiere modificate
6. Click pe `+` lângă fiecare fișier
7. Scrie mesaj: "Updated homepage and styles"
8. Apasă `Ctrl + Enter` (commit)
9. Click pe `...` → "Push"
10. Verifică pe GitHub - codul tău este acolo! 🎉

### Comenzi Git Utile

```bash
# Vezi diferențele
git diff

# Vezi ce fișiere sunt modificate
git status

# Adaugă toate modificările
git add .

# Commit cu mesaj
git commit -m "Mesaj"

# Push pe GitHub
git push

# Actualizează din GitHub
git pull

# Vezi istoricul scurt
git log --oneline --graph
```

### .gitignore - Fișiere de Ignorat

**Creează un fișier `.gitignore` în root-ul proiectului:**

```
# Fișiere temporare
*.tmp
*.log

# Foldere de dependențe
node_modules/

# Fișiere de sistem
.DS_Store
Thumbs.db
```

**Ce face**: Git va ignora aceste fișiere (nu le va urmări)

### Exercițiu 17: Creează .gitignore

**Pași:**
1. În VS Code, creează fișier nou `.gitignore`
2. Adaugă:
   ```
   *.log
   node_modules/
   .DS_Store
   ```
3. Salvează
4. În Git Bash:
   ```bash
   git add .gitignore
   git commit -m "Added .gitignore"
   git push
   ```

---

## Rezumat - Ce Ai Învățat

### VS Code:
- ✅ Creare fișiere și foldere
- ✅ Scurtături cheie pentru viteză
- ✅ Extensii utile (Live Server, Prettier, etc.)
- ✅ Configurare settings.json

### Chrome DevTools:
- ✅ Inspectarea elementelor HTML
- ✅ Modificarea CSS în timp real
- ✅ Folosirea Console-ului pentru JavaScript

### Git Bash:
- ✅ Navigare (`cd`, `ls`, `pwd`)
- ✅ Creare fișiere/foldere (`mkdir`, `touch`)
- ✅ Manipulare fișiere (`cp`, `mv`, `rm`)

### Git și GitHub:
- ✅ Creare repository local (`git init`)
- ✅ Commit modificări (`git add`, `git commit`)
- ✅ Push pe GitHub (`git push`)
- ✅ Workflow în VS Code

**Acum ești pregătit să începi să scrii cod serios!** 🚀
