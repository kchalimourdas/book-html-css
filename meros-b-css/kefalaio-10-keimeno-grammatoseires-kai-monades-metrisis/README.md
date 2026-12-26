# Κεφάλαιο 10. Κείμενο: γραμματοσειρές και μονάδες μέτρησης

17 κώδικες από το βιβλίο «Φτιάχνω τη δική μου ιστοσελίδα με HTML και CSS».

Τα παραδείγματα του κεφαλαίου σε λειτουργία, έτοιμα να ανοίξουν στον browser: [kchalimourdas.github.io/book-html-css/10](https://kchalimourdas.github.io/book-html-css/10/)

## Γραμματοσειρές από το Google Fonts βήμα βήμα

1. Πήγαινε στο [fonts.google.com](https://fonts.google.com).
2. Άνοιξε τα φίλτρα (**Filters**) και στη γλώσσα (**Language**) διάλεξε **Greek**. Έτσι βλέπεις μόνο γραμματοσειρές με ελληνικούς χαρακτήρες.
3. Άνοιξε μια γραμματοσειρά, π.χ. την Comfortaa, και πάτα **Get font**.
4. Πάτα **Get embed code**.
5. Αν θέλεις, άλλαξε ποια πάχη θα φορτώνονται (**Change styles**) και κράτησε μόνο όσα χρειάζεσαι, π.χ. 400 και 700.
6. Στην καρτέλα **Web**, με επιλεγμένο το `<link>`, πάτα **Copy code**. Επικόλλησε τον κώδικα στο `head` της σελίδας σου, πριν από το δικό σου `<link>` για το `style.css`.
7. Στη CSS γράψε το όνομα της γραμματοσειράς στο `font-family`, με εναλλακτικές μετά το κόμμα, όπως στην ενότητα 10.6.

Ο κώδικας που δίνει σήμερα η Google έχει και δύο γραμμές `<link rel="preconnect">` πριν από το κύριο `<link>`. Κράτησέ τες: βοηθούν τη γραμματοσειρά να φορτώσει λίγο πιο γρήγορα.

_Οι οθόνες των εφαρμογών αλλάζουν συχνά. Τελευταία ενημέρωση: Δεκέμβριος 2026._

## 10.1 Η γραμματοσειρά: font-family

- [01.css](01-i-grammatoseira-font-family/01.css) · CSS · `body {`

## 10.3 Μονάδες μέτρησης μήκους

- [01.css](03-monades-metrisis-mikous/01.css) · CSS · `.cover {`
- [02.html](03-monades-metrisis-mikous/02.html) · HTML · `<section class="cover">`

## 10.4 Οι μονάδες em και rem

- [01.html](04-oi-monades-em-kai-rem/01.html) · HTML · `<ul class="menu">`
- [02.css](04-oi-monades-em-kai-rem/02.css) · CSS · `html  { font-size: 16px; }`

## 10.6 Γραμματοσειρές από το διαδίκτυο

- [01.html](06-grammatoseires-apo-to-diadiktyo/01.html) · HTML · `<head>`
- [02.css](06-grammatoseires-apo-to-diadiktyo/02.css) · CSS · `h1 {`
- [03.css](06-grammatoseires-apo-to-diadiktyo/03.css) · CSS · `@font-face {`

## 10.7 Υπολογισμοί: calc(), min(), max() και clamp()

- [01.css](07-ypologismoi-calc-min-max-kai-clamp/01.css) · CSS · `.main-column {`

## Ασκήσεις

- [askisi-02.css](askiseis/askisi-02.css) · CSS · `h1 {`

## Λύσεις (από το Παράρτημα Γ)

- [askisi-01-1.html](luseis/askisi-01-1.html) · HTML · `<p class="f1">Σάββατο πρωί, ρόδες γυρνούν</p>`
- [askisi-01-2.css](luseis/askisi-01-2.css) · CSS · `.f1 { font-family: serif; }`
- [askisi-02.css](luseis/askisi-02.css) · CSS · `h1 {`
- [askisi-03.css](luseis/askisi-03.css) · CSS · `ul {`
- [askisi-04-1.html](luseis/askisi-04-1.html) · HTML · `<link rel="stylesheet"`
- [askisi-04-2.css](luseis/askisi-04-2.css) · CSS · `body {`
- [askisi-05.css](luseis/askisi-05.css) · CSS · `article {`
