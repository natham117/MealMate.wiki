# Passwordrichtlinien:
Mindestanforderungen an Passwortstärke: Mindestens 8 Zeichen

Das Passwort muss mindestens 8 Zeichen, eine Zahl und einen Großbuchstaben enthalten.

Keine Leerzeichen oder Unicode-Steuerzeichen

Hashing mit modernen Algorithmen

Optional: Salting pro Benutzer


# Emailrichtlinien:

Format: local-part@domain

## local-part

### Erlaubte Zeichen: 
Buchstaben (a–z A–Z), Ziffern (0–9) und diese Sonderzeichen: .!#$%&'*+/=?^_{|}~-`

Darf nicht mit . beginnen oder enden.

Keine aufeinanderfolgenden Punkte (..) erlaubt.

### Maximale Länge:  64 Zeichen.

## domain

Besteht aus Labels getrennt durch . (z. B. example.com → example und com).

Jedes Label muss mit Buchstabe oder Zahl beginnen und enden (Bindestriche - in der Mitte sind erlaubt).

Kein Label länger als 63 Zeichen.

Gesamtlänge der Adresse ≤ 254 Zeichen (empfohlen).

TLD / Endung

Letztes Label (TLD) mindestens 2 Zeichen (z. B. de, com, museum).

Nur Buchstaben (für einfache Validierung). Wenn du IDN/Unicode unterstützen willst, siehe Hinweis unten.

## Verwerfen: 
leere Teile, @ mehrfach, Leerzeichen, Steuerzeichen.