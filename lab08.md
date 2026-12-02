---
layout: default
title: Laborator 08
nav_order: 10
nav_exclude: false
search_exclude: false
---

# CIW Științele Comunicării

## Laborator 08: Selectori avansați în CSS

### Introducere

În CSS, selectorii reprezintă mecanismul prin care alegem elementele HTML pe care vrem să le stilizăm. Pe lângă selectorii de bază (de tag, de clasă, de id), CSS oferă o gamă largă de **selectori avansați** care permit target-area precisă a unor elemente în funcție de structură, poziție, atribute sau stare. Aceștia cresc controlul asupra stilurilor și <u>reduc nevoia de a adăuga clase suplimentare în HTML</u>.

În acest laborator vom explora patru categorii importante:
- **selectorii combinatori**
- **selectorii de atribute**
- **pseudo-clasele**
- **pseudo-elementele**

### Selectorii combinatori

#### Selectorul de descendență (`A B`)

Selectează orice element `B` aflat în interiorul lui `A` (la orice nivel "dedesubt").

```css
div p {
    color: blue;
}
```

Codul de mai sus selectează toate tag-urile de tip `p` (paragraf) care se află undeva într-un tag de tip `div` (sunt copii, nepoți, strănepoți, etc. ai acestuia).

#### Selectorul tip copil (`A > B`)

Selectează doar elementele de tip `B` care sunt copii  ai elementului de tip `A` (descendență directă).

```css
ul > li {
    font-weight: bold;
}
```

Codul de mai sus selectează toate tag-urile de tip `li` (*list item*) care sunt copii (nu nepoți, nu strănepoți, etc.) ai tag-ului `ul`.

#### Frate adiacent (`A + B`)

Selectează elementele de tip `B` care apar imediat după elementele de tip `A`.

```css
h2 + p {
    margin-top: 0;
}
```

Codul de mai sus selectează toate tag-urile de tip `p` care apar imediat după un tag de tip `h2` (practic, doar primul paragraf după fiecare antet de nivel 2).

#### Frate generic (`A ~ B`)

Selectează toate elementele de tip `B` care apar pe același nivel după `A`.

```css
h2 ~ p {
    color: gray;
}
```

Codul de mai sus selectează toate tag-urile de tip `p` care apare pe același nivel cu un tag de tip `h2` (au același părinte).

### Selectori de atribute

Permit selectarea elementelor în funcție de prezența sau valoarea unui atribut.

#### Prezența atributului

Selectează elementele care au un anumit atribut setat.

```css
input[required] {
    border: 2px solid red;
}
```

Codul de mai sus selectează toate tag-urile de tip `input` care au atributul `required` setat.

#### Egalitate exactă

Selectează elementele care au un atribut setat la o valoare fixată.

```css
a[target="_blank"] {
    color: green;
}
```

Codul de mai sus selectează toate tag-urile de tip `a` care au atributul `target` setat la valoarea `_blank`.

<mark>Setarea atributlui `target` la valoarea `_blank` face ca browser-ul să deschidă link-ul într-un tab nou, nu în același timp. Astfel, vizitatorul paginii rămâne și cu pagina originală deschisă atunci când dă click pe un link.</mark>

#### Valoare care începe cu... (^=)

Selectează elementele care au un atribut setat la o valoare care începe cu șirul specificat.

```css
a[href^="https://"] {
    color: red;
}
```

Codul de mai sus selectează toate tag-urile de tip `a` care au atributul `href` setat să înceapă cu `https://` (practic, toate link-urile către resurse ce folosesc HTTPs).

#### Valoare care se termină cu... ($=)

Selectează elementele care au un atribut setat la o valoare care se termină cu șirul specificat.

```css
a[href$=".pdf"] {
    color: red;
}
```

Codul de mai sus selectează toate tag-urile de tip `a` care au atributul `href` setat să se termine cu `.pdf` (practic, toate link-urile către fișiere de tip PDF).

#### Valoare care conține... (*=)

Selectează elementele care au un atribut setat la o valoare care conține șirul specificat.

```css
div[class*="error"] {
    background: pink;
}
```

Codul de mai sus selectează toate tag-urile de tip `div` care au atributul `class` setat să conțină `error`.

### Pseudo-clase

Pseudo-clasele descriu *stări dinamice* ale elementelor.

#### Stări ale linkurilor

Link-urile din site au diverse stări. Cele mai importante sunt:
- `hover` - utilizatorul stă cu mouse-ul deasupra;
- `active` - utilizatorul a selectat link-ul prin intermediul tastaturii (a navigat folosind tasta *Tab*);
- `visited` - utilizatorul a vizitat acel link anterior.

```css
a:hover { color: red; }
a:active { color: orange; }
a:visited { color: purple; }
```

Codul de mai sus colorează în mod diferit link-urile care sunt: evidențiate cu mouse-ul, evidențiate de la tastatură, respectiv care au fost deja vizitate.

#### Elementul primul sau ultimul copil

Aceste pseudo-clase permit selecția primului și a ultimului copil de un anumit tip.

```css
li:first-child { font-weight: bold; }
li:last-child { font-style: italic; }
```

Codul de mai sus selectează tag-ul de tip `li` care este primul copil, respectiv cel care este ultimul copil (în părintele lor).

#### Selectare pe poziție

Aceste pseudo-clase permit selecția elementelor în funcție de poziția lor în cadrul părintelui.

```css
li:nth-child(odd) { background: #eee; }
li:nth-child(3) { color: blue; }
```

Codul de mai sus selectează:
- toate elementele de tip `li` care se află pe poziții impare (*odd*);
- elementul de tip `li` care se află pe poziția 3 (este al treilea element de acest tip).

### Pseudo-elemente

Pseudo-elementele creează *părți virtuale* ale elementelor (așa cum le spune numele, ele nu există în HTML, ci doar în CSS). Acestea permit adăugarea de conținut artificial într-o pagină HTML.

#### `::before` și `::after`

Aceste pseudo-elemente creează o zonă de conținut înaintea, respectiv după elementul selectat.

```css
p::before {
    content: "-> ";
}
p::after {
    content: " <-";
}
```

Codul de mai sus selectează și adaugă conținut artificial pentru a aplica un efect mai interesant paragrafelor. Astfel, selectorii adaugă:
- înaintea fiecărui paragraf o "săgeată dreapta" (creată artificial din caracterele *minus*, *mai mare* și *spațiu*);
- după fiecare paragraf o "săgeată stânga" (creată artificial din caracterele *spațiu*, *mai mic* și *minus*).

#### Selectarea primei litere

Acest pseudo-element configurează modul în care se afișează prima literă a selectorului.

```css
p::first-letter {
    font-size: 2em;
    color: red;
}
```

Codul de mai sus selectează prima literă din cadrul fiecărui paragraf și îi aplică o mărime de font și o culoare specifică.

#### Selectarea primei linii

Acest pseudo-element configurează modul în care se afișează prima linie de text a selectorului.

```css
p::first-line {
    font-weight: bold;
}
```

Codul de mai sus selectează prima linie din cadrul fiecărui paragraf și îi aplică modificări de tip text îngroșat. Redimensionarea ferestrei de browser face ca modificările se aplice în funcție de lățimea ferestrei.

### Exerciții

#### 1. Selectori combinatori

Creează următoarea structură HTML:

```html
<div class="container">
    <h2>Titlu</h2>
    <p>Paragraf 1</p>
    <p>Paragraf 2</p>
    <section>
        <p>Paragraf în secțiune</p>
    </section>
</div>
```

**Cerințe:**

- Selectează doar paragrafele **copii direcți** ai `div`-ului.
- Colorează orice paragraf descendent al `div`-ului într-o culoare diferită.
- Fă ca `Paragraf 2` să aibă alt stil (de ex.: test îngroșat, text înclinat, text subliniat) folosind `p + p`.

#### 2. Selectori de atribute

Creează un formular cu:

```html
<input type="text" required>
<input type="email">
<input type="password" placeholder="Parola">

<a href="manual.pdf">Manual</a>
<a href="https://site.com">Site</a>
```

**Cerințe:**

- Pune border roșu câmpurilor care au atributul `required` setat (`border: 1px solid red;`).
- Evidențiază linkurile către PDF folosind un selector care specifică cu ce se termină un link.
- Evidențiază imaginile (poți adăuga una) care au sursă externă (atributul `src` începe cu `http`).

#### 3. Pseudo-clase

Creează o listă (ordonată sau neordonată) cu minim 6 elemente în care adaugi posturi TV cunoscute.

**Cerințe:**

- Marchează elementele impare cu un background specific.
- Marchează al treilea element cu o culoare specială.
- Fă ca la *hover* pe un element să se mărească ușor fontul.

#### 4. Pseudo-elemente

Scrie un paragraf de 3–4 rânduri de text. Îl poți genera folosim *Lorem ipsum* în Visual Studio Code sau poți prelua conținut de pe un site de știri.

**Cerințe:**

- Adaugă un simbol special înainte și după paragraf (de ex.: `<>`, `==`).
- Mărește prima literă.
- Îngroașă prima linie.

#### 5. Exercțiu integrator (Opțional)

Creează un card HTML cu:

- titlu - numele tău;
- imagine (de pe <a href="https://unsplash.com/" target="_blank">Unsplash</a>);
- descriere - semigrupa ta;
- buton - *Contactează-mă*.

**Cerințe:**

- Folosește un pseudo-element pentru a adăuga o "banderolă" ("NEW") în colț.
- Schimbă culoarea cardului la hover (pseudo-clasă).
- Stilizează doar butonul cu un selector de atribut (`button[type="button"]`).
- Folosește un selector combinator pentru a stiliza textul aflat imediat după imagine.
