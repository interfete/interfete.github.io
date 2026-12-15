---
layout: default
title: Tema 2
nav_order: 22
nav_exclude: false
search_exclude: false
---

# CIW Științele Comunicării
## Tema 2: Pagină de prezentare pentru o carte

### Obiectiv
Realizarea unei **pagini de prezentare (*landing page*) pentru o carte** (o carte preferată, citită recent sau relevantă pentru voi), stilizată folosind **CSS propriu** (`style.css`).

---

### Date calendaristice
* **Data publicării:** 09.12.2026 (accesibilă anticipat de pe 07.12.2026)
* **Soft deadline:** 16.12.2026, ora 23:59:59
* **Hard deadline:** 13.01.2027, ora 23:59:59

* **Regula de întârziere:** Pe perioada vacanței de iarnă (19.12.2026 – 10.01.2027) **nu** se scad puncte pentru întârziere. Începând de joi, **17.12.2026**, se aplică o depunctare de **0.5p** (din cele 5p ale temei) pentru fiecare zi de întârziere până la *hard deadline* (13.01.2027, ora 23:59:59, maxim 5 zile / -2.5p), cu excepția zilelor de vacanță!
* După *hard deadline* nu se mai poate trimite tema!

Astfel, vedeți niște exemple de punctaj maxim în funcție de data de trimitere:
- trimitere pe 16.12.2026 - maxim 5p (fără depunctare)
- trimitere pe 17.12.2026 - maxim 4.5p (1 zi x 0.5p depunctare)
- trimitere pe 18.12.2026 - maxim 4p (2 zile x 0.5p depunctare)
- trimitere pe 19.12.2026 - maxim 4p (2 zile x 0.5p depunctare - nu se mai fac depunctări suplimentare în vacanță)
- trimitere pe 25.12.2026 - maxim 4p (2 zile x 0.5p depunctare - nu se mai fac depunctări suplimentare în vacanță)
- trimitere pe 10.01.2027 - maxim 4p (2 zile x 0.5p depunctare - nu se mai fac depunctări suplimentare în vacanță)
- trimitere pe 11.01.2027 - maxim 3.5p (3 zile x 0.5p depunctare)
- trimitere pe 12.01.2027 - maxim 3p (4 zile x 0.5p depunctare)
- trimitere pe 13.01.2027 - maxim 2.5p (5 zile x 0.5p depunctare)

---

### Cerințe specifice

#### 1. Structura generală a paginii (`index.html`)
Pagina trebuie să aibă structura completă HTML5 (`<!DOCTYPE html>`, `<html>`, `<head>`, `<title>`, `<body>`) și să includă următoarele elemente semantice:
* un `<header>` cu titlul cărții într-un tag `<h1>` și autorul acesteia într-un subtitlu (de ex. `<p>` sau `<h2>`);
* o secțiune principală (`<main>`) care să conțină:
  * o **secțiune de prezentare** în care descrieți pe scurt subiectul cărții, tema principală și cui i se adresează;
  * o **secțiune cu 3 carduri** care să prezinte 3 idei/capitole cheie din carte, 3 motive pentru care merită citită sau 3 formate disponibile (de ex. „Ediție tipărită”, „E-book”, „Audiobook”), fiecare card având un titlu, o scurtă descriere și un buton / link de tip *Call to Action* (de ex. „Citește mai mult” sau „Comandă”);
  * o **secțiune suplimentară** cu un citat preferat din carte sau o recomandare personală (de ex. într-un tag `<blockquote>` sau `<aside>`);
* un `<footer>` în care veți introduce numele vostru, e-mail-ul și o adresă de contact (de exemplu adresa Universității).

#### 2. Stilizare CSS și Box Model (`style.css`)
Creați un fișier separat `style.css` și legați-l în `<head>`-ul paginii prin `<link rel="stylesheet" href="style.css">`. Nu folosiți stiluri inline (`style="..."`) în fișierul HTML.

Fișierul `style.css` trebuie să includă:
* reguli pe selectori de **tag** (ex. `body`, `h1`, `footer`) și selectori de **clasă** (ex. `.card`, `.btn`);
* utilizarea proprietăților de tip **Box Model** (`padding`, `margin`, `border`) pentru delimitarea și spațierea secțiunilor și a cardurilor (fără a folosi `display: flex` sau `display: grid`);
* culori de fundal și text (`background-color`, `color`) cu contrast bun și aspect lizibil;
* stilizare distinctă pentru unul dintre carduri (de ex. printr-o clasă suplimentară care modifică culoarea de fundal sau stilul chenarului `border`).

#### 3. Media query minimal
Includeți în `style.css` **cel puțin o regulă `@media`** simplă (de exemplu `@media (max-width: 768px)`), prin care ajustați lizibilitatea sau spațierea pe ecrane mici (de ex. micșorarea valorii `padding` la secțiuni/carduri sau ajustarea dimensiunii fontului pentru `<h1>`).

#### 4. Validarea codului HTML și CSS
Înainte de trimitere, verificați ambele fișiere folosind validatoarele oficiale W3C:
* **Validator HTML:** [https://validator.w3.org/](https://validator.w3.org/) (codul din `index.html` nu trebuie să aibă erori — mesajele cu roșu; *Warning*-urile nu se depunctează);
* **Validator CSS:** [https://jigsaw.w3.org/css-validator/](https://jigsaw.w3.org/css-validator/) (codul din `style.css` nu trebuie să aibă erori).

---

### Politica privind utilizarea instrumentelor AI / LLM
Această temă evaluează capacitatea voastră de a scrie și înțelege cod HTML5 și CSS de bază.
* Puteți folosi instrumente AI/LLM strict pentru a înțelege concepte teoretice (ex. *„cum funcționează proprietatea padding”* sau *„cum scriu un media query simplu”*), **nu pentru a genera rezolvarea temei**.
* Utilizarea unui LLM pentru generarea codului HTML/CSS al temei (identificabilă prin texte demonstrative generice, rezumate șablon sau nepotriviri între fișiere) atrage o depunctare de **-1.5p**.

---

### Trimiterea temei
Tema se va arhiva într-o arhivă **ZIP** cu nume de forma `IDTeams_Grupa.zip`, de exemplu `874761_411H.zip`, unde `IDTeams` este ID-ul vostru unic de pe Microsoft Teams, iar `411H` este grupa voastră.

Arhiva va conține **exact** următoarele 2 fișiere (direct în rădăcina arhivei, fără subfoldere):
* `index.html` — cu codul HTML;
* `style.css` — cu codul CSS (legat la fișierul HTML).

---

### Barem notare (max. 5p)
1. **Structură HTML validă și semantică** (`DOCTYPE`, `<html>`, `<head>`, `<title>`, `<body>`, `<header>`, `<main>`, `<footer>`, `<h1>`) (**1p**)
2. **Conținutul paginii** (prezentarea cărții, 3 carduri cu titlu/descriere/CTA, secțiune cu citat/recomandare, datele studentului în footer) (**1.5p**)
3. **Fișier CSS legat și utilizarea Box Model** (`<link>`, selectori de tag și clasă, `padding`, `margin`, `border`, culori lizibile, un card stilizat distinct) (**1.5p**)
4. **Media query minimal și aspect general** (regulă `@media` funcțională pe ecran îngust + aspect îngrijit, fără `style` inline) (**1p**)

#### Depunctări (din 5p)
* pagina HTML nu este validă pe [W3C Markup Validator](https://validator.w3.org/) (apar erori cu roșu; *Warning*-urile nu contează) (**-1.5p**)
* fișierul CSS nu este valid pe [W3C CSS Validator](https://jigsaw.w3.org/css-validator/) (apar erori) (**-1.5p**)
* folosirea unui LLM / AI pentru generarea rezolvării (**-1.5p**)
* **-1p** pentru fiecare zi de întârziere față de *soft deadline*, calculată exclusiv începând cu **11.01.2027** până la *hard deadline* (**15.01.2027**, maxim 5 zile)
* tema este copiată de la alt student (**-5p**)

#### Limitări
* Numirea incorectă a arhivei duce la punctaj zero pe temă.
* Lipsa cel puțin a unuia dintre cele 2 fișiere din arhivă (`index.html`, `style.css`) sau plasarea lor într-un subfolder duce la punctaj zero pe temă.
