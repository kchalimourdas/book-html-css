# Παράρτημα Α. Μια ματιά στη Sass

4 κώδικες από το βιβλίο «Φτιάχνω τη δική μου ιστοσελίδα με HTML και CSS».

## Η Sass στον υπολογιστή σου

Ο browser δεν διαβάζει Sass. Χρειάζεσαι έναν μεταγλωττιστή που μετατρέπει το `style.scss` σε `style.css`. Ο πιο εύκολος τρόπος είναι μια επέκταση του VS Code.

### Με την επέκταση Live Sass Compiler

1. Στο VS Code άνοιξε τις επεκτάσεις (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>X</kbd>) και γράψε _Live Sass Compiler_. Εγκατάστησε αυτήν του **Glenn Marks**. Η παλιότερη, του Ritwick Dey, δεν συντηρείται πια.
2. Άνοιξε τον φάκελο του έργου σου (**File → Open Folder**) και φτιάξε ένα αρχείο `style.scss`.
3. Πάτα **Watch Sass** στην κάτω μπάρα. Από εκεί και πέρα, κάθε φορά που αποθηκεύεις το `style.scss`, φτιάχνεται αυτόματα δίπλα του το `style.css`.
4. Στην HTML συνδέεις το `style.css`, όχι το `style.scss`.
5. Για να σταματήσει, πάτα ξανά το ίδιο σημείο της κάτω μπάρας.

Αν θέλεις το `style.css` να γράφεται στον φάκελο `styles`, πρόσθεσε στις ρυθμίσεις του VS Code (`settings.json`):

```
"liveSassCompile.settings.formats": [
  { "format": "expanded", "extensionName": ".css", "savePath": "/styles" }
]
```

### Για προχωρημένους: από τη γραμμή εντολών

Αν έχεις εγκατεστημένο το Node.js:

```
npm install -g sass
sass --watch style.scss style.css
```

_Οι οθόνες των εφαρμογών αλλάζουν συχνά. Τελευταία ενημέρωση: Δεκέμβριος 2026._

## Εισαγωγή

- [01.scss](00-eisagogi/01.scss) · SCSS · `$team-color: #1f6f78;`
- [02.scss](00-eisagogi/02.scss) · SCSS · `/* στο ίδιο αρχείο: το $team-color ορίστηκε στο προηγούμενο παράδειγμα…`
- [03.scss](00-eisagogi/03.scss) · SCSS · `@mixin badge($color) {`
- [04.scss](00-eisagogi/04.scss) · SCSS · `.button { padding: 10px 20px; border-radius: 6px; }`
