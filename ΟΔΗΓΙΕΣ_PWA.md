# 📱 576Budget PWA — Οδηγός Εγκατάστασης σε Κινητό / Tablet

## Τι είναι;
Το 576Budget PWA λειτουργεί σαν κανονική εφαρμογή στο κινητό/tablet σου,
χωρίς να χρειάζεται App Store ή Google Play.

---

## ΒΗΜΑ 1: Ανέβασμα σε Server (ή τοπική χρήση)

### Επιλογή Α: Δωρεάν hosting (GitHub Pages) — ΣΥΝΙΣΤΑΤΑΙ
1. Φτιάξε λογαριασμό στο https://github.com (δωρεάν)
2. Φτιάξε νέο repository → όνομα: `576budget`
3. Ανέβασε ΟΛΑ τα αρχεία του φακέλου (index.html, sw.js, manifest.json, icon-192.png, icon-512.png)
4. Πήγαινε Settings → Pages → Source: "main" → Save
5. Σε 1 λεπτό θα είναι live στο: https://ΟΝΟΜΑ-ΣΟΥ.github.io/576budget

### Επιλογή Β: Netlify (drag & drop)
1. Πήγαινε στο https://app.netlify.com/drop
2. Σύρε ολόκληρο τον φάκελο 576budget-pwa μέσα
3. Αυτόματα παίρνεις URL (π.χ. amazing-name-123.netlify.app)

### Επιλογή Γ: Τοπική χρήση (μόνο στο ίδιο WiFi)
Αν έχεις Python εγκατεστημένο:
```
cd 576budget-pwa
python3 -m http.server 8080
```
Μετά ανοίγεις στο κινητό: http://IP-ΥΠΟΛΟΓΙΣΤΗ:8080

---

## ΒΗΜΑ 2: Εγκατάσταση στο κινητό/tablet

### 📱 Android (Chrome):
1. Άνοιξε τo URL στο Chrome
2. Θα εμφανιστεί banner "Προσθήκη στην αρχική οθόνη"
3. Αν δεν εμφανιστεί: πάτα ⋮ (3 τελείες) → "Προσθήκη στην αρχική οθόνη"
4. Πάτα "Προσθήκη"
5. Θα εμφανιστεί icon "576Budget" στην αρχική οθόνη σου

### 🍎 iPhone / iPad (Safari):
1. Άνοιξε τo URL στο Safari (ΟΧΙ Chrome!)
2. Πάτα το κουμπί Share (τετράγωνο με βέλος ↑)
3. Σκρόλαρε κάτω → "Προσθήκη στην οθόνη Αφετηρίας"
4. Πάτα "Προσθήκη"
5. Θα εμφανιστεί icon "576Budget" στην αρχική οθόνη σου

---

## Τι κερδίζεις;
✅ Ανοίγει σαν κανονικό app (fullscreen, χωρίς μπάρα browser)
✅ Δουλεύει offline (μετά το πρώτο άνοιγμα)
✅ Icon στην αρχική οθόνη
✅ Δωρεάν, χωρίς App Store
✅ Ελληνικά & Αγγλικά
✅ Αποθήκευση / φόρτωση projects
✅ ΙΚΑ & ΦΠΑ ρυθμιζόμενα

---

## Περιεχόμενα φακέλου
```
576budget-pwa/
├── index.html      ← Η εφαρμογή
├── manifest.json   ← Ρυθμίσεις PWA (όνομα, icon, χρώματα)
├── sw.js           ← Service Worker (offline support)
├── icon-192.png    ← Icon μικρό
├── icon-512.png    ← Icon μεγάλο
└── ΟΔΗΓΙΕΣ_PWA.md  ← Αυτό το αρχείο
```
