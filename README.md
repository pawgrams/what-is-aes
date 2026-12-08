# 🔒 AES
## Advanced Encryption Standard

---

- ***Problem:*** *Daten müssen so verschlüsselt sein, dass sie ohne Schlüssel unlesbar sind*
- ***Ansatz:*** *Klartext in mehreren Runden so vermischen, dass kein Muster erkennbar ist*
- ***Zweck:*** *Symmetrische Verschlüsselung → Wer Schlüssel hat kann ver/entschlüsseln*

---

<h3><details><summary>&nbsp;<b>📺 Videos</b></summary><h6>
   
- &nbsp; (02:45) [AES Algorithmus (im Detail & visuell)](https://www.youtube.com/watch?v=mlzxpkdXP58)
- &nbsp; (14:13) [AES erklärt (by Computerphile)](https://www.youtube.com/watch?v=O4xNJsjtN6E)
- &nbsp; (15:36) [AES (visually explained)](https://www.youtube.com/watch?v=C4ATDMIz5wc)
- &nbsp; (12:49) [How does AES work?](https://www.youtube.com/watch?v=lnKPoWZnNNM)
- &nbsp; (01:33:18) [AES Vorlesung (by Christof Paar)](https://www.youtube.com/watch?v=NHuibtoL_qk)
- &nbsp; (18:01) [AES in GCM Mode](https://www.youtube.com/watch?v=-fpVv_T4xwA)
- &nbsp; (46:24) [Rijndael MixColumns & Matrix Multiplication](https://www.youtube.com/watch?v=bERjYzLqAfw)

</h6></details></h3>
<h3><details><summary>&nbsp;<b>🖼️ Abbildungen</b></summary><h6>

- **Symmetrische Kryptografie**
<img width="1024" height="430" alt="01_concept" src="assets/96373b36-a1ea-4f6b-834d-ee37a54ed5fb.png" />
   
---
   
- **Rundenstruktur**
<img width="492" height="763" alt="02_simple" src="assets/9f919015-2b3f-4dfc-9c6f-bba591133e70.png" />

---

- **Algorithmus**
<img width="453" height="398" alt="03_simple" src="assets/8a3a42bc-1cc7-425d-8de8-7e663d60e35d.png" />

---

- **Datenverarbeitung (abstrakt)**
<img width="356" height="485" alt="04_matrix" src="assets/b2cb67f9-eed5-47d3-8db9-01786c4b2c1b.png" />

---
   
- **Byte-Ebene (mit Beispiel)**
<img width="1290" height="1185" alt="05_matrix" src="assets/40c54d7d-09e8-4671-a0a1-9227591b040a.png" />

---
   
- **The Full Picture**
<img width="1200" height="1050" alt="06_matrix" src="assets/fa506bb8-2e29-47fc-937e-f13ace7a5f17.png" />
   
   
</h6></details></h3>
<h3><details><summary>&nbsp;<b>📒 Weitere Quellen</b></summary><h6>

- [NIST FIPS 197 (Original Standard)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197-upd1.pdf)
- [NIST SP 800-38A (CBC & andere Modi)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf)
- [AES (Wikipedia)](https://de.wikipedia.org/wiki/Advanced_Encryption_Standard)
- [Rijndael MixColumns (Wikipedia)](https://en.wikipedia.org/wiki/Rijndael_MixColumns)
- [AES Step-by-Step (Geeks4Geeks)](https://www.geeksforgeeks.org/advanced-encryption-standard-aes/)
- [Blockciphers](https://www.geeksforgeeks.org/ethical-hacking/block-cipher-modes-of-operation/)
- [CBC Mode erklärt (Crypto StackExchange)](https://crypto.stackexchange.com/questions/22958/how-does-cbc-mode-work)
- [AES Online Tool](https://www.devglan.com/online-tools/aes-encryption-decryption)

</h6></details></h3>

---

> **Merksatz:** AES zerhackt Daten in Blöcke und vermischt sie in mehreren Runden so gründlich,  
> dass ohne Schlüssel kein Rückschluss auf den Klartext möglich ist.

---

<h3><details><summary>&nbsp;<b>⚙️ Input & Output</b></summary><h6>

```
┌───────────────────────────────────────────────────────────┐─────────────────────────────────┐
│ Parameter Name   │ Beschreibung                           │ Python: Fernet                  │
│                  │                                        │ cryptography.fernet             │
├──────────────────┬────────────────────────────────────────┤─────────────────────────────────┤
│ Klartext         │ Die zu verschlüsselnden Daten:         │ Fernet(key).encrypt(data)       │
│                  │ Wird in 128-Bit-Blöcke aufgeteilt      │                                 │
│                  │ Letzter Block wird gepaddet (PKCS7)    │                                 │
├──────────────────┼────────────────────────────────────────┤─────────────────────────────────┤
│ Schlüssel (K)    │ Geheimer symmetrischer Schlüssel:      │ Fernet.generate_key()           │
│                  │ AES-128: 16 Bytes                      │ → session_key                   │
│                  │ (Fernet nutzt immer AES-128)           │ oder derive_key() → pw_key      │
├──────────────────┼────────────────────────────────────────┤─────────────────────────────────┤
│ IV               │ Initialization Vector:                 │ intern: os.urandom(16)          │
│                  │ Zufällig, 16 Bytes                     │ (automatisch, nicht sichtbar    │
│                  │ Nie wiederverwenden mit gleichem K     │ im Fernet-Token enthalten)      │
├──────────────────┼────────────────────────────────────────┤─────────────────────────────────┤
│ Modus            │ Wie Blöcke verkettet werden:           │ intern: CBC                     │
│                  │ Fernet nutzt immer CBC                 │ (fix, nicht wählbar)            │
├──────────────────┼────────────────────────────────────────┤─────────────────────────────────┤
│ Padding          │ Auffüllen auf Blockgröße:              │ intern: PKCS7                   │
│                  │ Nur bei CBC nötig                      │ (automatisch)                   │
├──────────────────┼────────────────────────────────────────┤─────────────────────────────────┤
│ Authentication   │ Manipulationsschutz:                   │ intern: HMAC-SHA256             │
│                  │ Fernet hängt HMAC automatisch an       │ (automatisch, immer dabei)      │
└──────────────────┴────────────────────────────────────────┘─────────────────────────────────┘
   │
   ▼
Fernet-Token -> Base64-kodierter String, z.B.:
gAAAAABk...
Enthält intern: Version(1) + Timestamp(8) + IV(16) + Ciphertext + HMAC(32)
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>🔄 Der Prozess</b></summary><h6>

- ***AES verarbeitet einen 128-Bit-Block als 4×4-Matrix aus Bytes (State)***

```
SCHRITT 1 – SubBytes (Substitution):
──────────────────────────────────────────────────────────────────────────────
→ Jedes Byte wird durch ein anderes aus der S-Box ersetzt
→ S-Box ist eine feste Lookup-Tabelle (basiert auf GF(2⁸)-Invertierung)
→ Zerstört lineare Zusammenhänge im Klartext (Confusion)

SCHRITT 2 – ShiftRows (Zeilen verschieben):
──────────────────────────────────────────────────────────────────────────────
→ Zeile 0: keine Verschiebung
→ Zeile 1: 1 Byte nach links
→ Zeile 2: 2 Bytes nach links
→ Zeile 3: 3 Bytes nach links
→ Vermischt Bytes aus verschiedenen Spalten (beginnt Diffusion)

SCHRITT 3 – MixColumns (Spalten mischen):
──────────────────────────────────────────────────────────────────────────────
→ Jede Spalte wird als Polynom über GF(2⁸) multipliziert
→ Jedes Ausgabe-Byte hängt von allen 4 Eingabe-Bytes der Spalte ab
→ Maximale Diffusion: 1 Bit Änderung → halber Block ändert sich

SCHRITT 4 – AddRoundKey (Schlüssel einmischen):
──────────────────────────────────────────────────────────────────────────────
→ Block XOR Rundenschlüssel (aus Key Schedule abgeleitet)
→ Ohne Schlüssel sind alle anderen Schritte umkehrbar
→ Einziger Schritt der den Schlüssel einbringt

──────────────────────────────────────────────────────────────────────────────
→ Diese 4 Schritte werden wiederholt:
  AES-128: 10 Runden
  AES-192: 12 Runden
  AES-256: 14 Runden
→ Letzte Runde: kein MixColumns
```

```
Confusion & Diffusion (Shannon, 1949): 
→AES erfüllt beide Prinzipien maximal
──────────────────────────────────────────────────────────────────────────────
Confusion:
→ Zusammenhang zw. Schlüssel und Ciphertext verschleiern (SubBytes)
Diffusion:
→ Jedes Klartextbit beeinflusst viele Ciphertextbits (ShiftRows + MixColumns)
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>🔑 Key Schedule</b></summary><h6>

```
AES nutzt nicht denselben Schlüssel in jeder Runde:
──────────────────────────────────────────────────────────────────────────────
→ Aus dem originalen Schlüssel (K) werden Rundenschlüssel abgeleitet
→ Jede Runde bekommt einen eigenen 128-Bit-Rundenschlüssel
→ AES-128: 11 Rundenschlüssel (1 Initial + 10 Runden)
→ AES-256: 15 Rundenschlüssel (1 Initial + 14 Runden)

Ableitung per Runde (vereinfacht):
──────────────────────────────────────────────────────────────────────────────
→ RotWord:    letzte Spalte des vorherigen Schlüssels rotieren
→ SubWord:    S-Box auf jedes Byte anwenden
→ Rcon XOR:  Rundenkonstante einmischen (verhindert Symmetrie)
→ XOR:        mit erster Spalte des vorherigen Schlüssels

──────────────────────────────────────────────────────────────────────────────
→ Jeder Rundenschlüssel hängt von allen vorherigen ab
→ Kein einzelner Rundenschlüssel verrät den Hauptschlüssel
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>🔷 Betriebsmodi</b></summary><h6>

- ***AES selbst verschlüsselt nur genau einen 128-Bit-Block.***
- ***Ein Modus definiert, wie mehrere Blöcke verkettet werden.***

```
ECB – Electronic Codebook (veraltet, unsicher):
──────────────────────────────────────────────────────────────────────────────
Block₁ = AES(K, Klartext₁)
Block₂ = AES(K, Klartext₂)
→ Gleiche Klartextblöcke → gleiche Ciphertextblöcke
→ Muster im Klartext bleiben sichtbar (berühmtes ECB-Pinguin-Bild)
→ Nie verwenden

CBC – Cipher Block Chaining (Fernet, klassisch):
──────────────────────────────────────────────────────────────────────────────
Block₁ = AES(K, Klartext₁ XOR IV)
Block₂ = AES(K, Klartext₂ XOR Block₁)
Block₃ = AES(K, Klartext₃ XOR Block₂)  
...
──────────────────────────────────────────────────────────────────────────────
→ Jeder Block hängt von allen vorherigen ab
→ IV muss zufällig und einmalig sein
→ Kein Authenticated Encryption → braucht separates HMAC (wie Fernet)
→ Entschlüsselung parallelisierbar, Verschlüsselung nicht

CTR – Counter Mode (Streamcipher-artig):
──────────────────────────────────────────────────────────────────────────────
Keystream₁ = AES(K, Nonce || Counter₁)
Keystream₂ = AES(K, Nonce || Counter₂)
Ciphertext  = Klartext XOR Keystream
→ Kein Padding nötig (kein Blockzwang)
→ Voll parallelisierbar (Ver- und Entschlüsselung)
→ Ebenfalls kein Authenticated Encryption

GCM – Galois/Counter Mode (moderner Standard):
──────────────────────────────────────────────────────────────────────────────
= CTR-Verschlüsselung + GHASH-Authentifizierung in einem
→ Authenticated Encryption: liefert Ciphertext + Auth-Tag in einem Schritt
→ Auth-Tag deckt auch unverschlüsselte Header ab (AAD)
→ Nonce darf NIE wiederholt werden (sonst bricht gesamte Sicherheit)
→ Empfohlen für neue Systeme (TLS 1.3, Signal, SSH)
```

| Modus     | Padding      | Auth    | Parallelisierbar    | Empfehlung            |
|:----------|:------------|:---------|:--------------------|:----------------------|
| ECB       | ✅ Ja       | ❌      | ✅                  | ❌ Nie verwenden     |
| CBC       | ✅ Ja       | ❌      | 🟡 Nur Entschl.     | 🟡 + HMAC nötig      |
| CTR       | ❌ Nein     | ❌      | ✅                  | 🟡 + HMAC nötig      |
| GCM       | ❌ Nein     | ✅      | ✅                  | ✅ Empfohlen         |

</h6></details></h3>

---

> **Merksatz:** AES allein reicht nicht – erst der richtige Modus (GCM) oder ein zusätzliches HMAC (CBC)  
> machen die Verschlüsselung auch manipulationssicher.

---

<h3><details><summary>&nbsp;<b>📋 Use Cases</b></summary><h6>

| Anwendung                          | Modus   | Zweck                                          |
|:-----------------------------------|:----------|:-----------------------------------------------|
| Fernet (Python)                    | CBC       | Symmetrische Verschlüsselung + HMAC in einem   |
| TLS 1.3 / HTTPS                    | GCM       | Verschlüsselung des Datenverkehrs              |
| WPA2 / WPA3                        | CCM/GCM   | WLAN-Verschlüsselung                           |
| Festplatten (BitLocker, FileVault) | XTS       | Speicherverschlüsselung                        |
| ZIP / 7-Zip                        | CTR       | Datei-Verschlüsselung mit Passwort             |
| SSH                                | CTR/GCM   | Verschlüsselte Terminal-Verbindungen           |
| Signal / WhatsApp                  | GCM       | Ende-zu-Ende-Verschlüsselung                   |

</h6></details></h3>
<h3><details><summary>&nbsp;<b>⏱️ Performance & Sicherheitsniveau</b></summary><h6>

```
Variante    Schlüssel   Runden   Sicherheit            Typischer Einsatz
──────────  ──────────  ───────  ────────────────────  ──────────────────────────
AES-128     128 Bit     10       ✅ sicher (2¹²⁸)      TLS, WPA2, Fernet
AES-192     192 Bit     12       ✅ sehr sicher        Selten genutzt
AES-256     256 Bit     14       ✅ maximum (2²⁵⁶)     High-Security, NSA
──────────  ──────────  ───────  ────────────────────  ──────────────────────────

→ AES-128 ist für praktisch alle Anwendungen sicher genug
→ AES-256 für Zukunftssicherheit (Post-Quantum-Puffer)
→ AES-NI: Hardware-Beschleunigung in fast allen modernen CPUs
   → AES-256-GCM: ~1–4 GB/s auf moderner CPU (mit AES-NI)
   → Ohne AES-NI: ~100–300 MB/s (Software)
```

```
Bekannte Angriffe (alle praktisch irrelevant):
────────────────────────────────────────────────────────────────────────
Biclique-Angriff (2011): AES-128 auf 2¹²⁶·² reduziert → noch unmöglich
Related-Key-Angriff: nur theoretisch, erfordert kontrollierten Schlüssel
Timing-Angriff: bei Software-Impl. ohne Constant-Time → mitigierbar
→ Kein praktischer Angriff auf korrekt implementiertes AES bekannt
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>⚖️ Stärken vs. Schwächen</b></summary><h6>

```
✅ Stärken                                 ⚠️ Schwächen
──────────────────────────────             ──────────────────────────────────────────
Seit 2001 ungebrochen (NIST-Standard)      Symmetrisch: Schlüssel muss geteilt werden
Hardware-Beschleunigung (AES-NI)           Schlüsselverteilung muss sicher erfolgen
Extrem schnell (GB/s mit AES-NI)           Falscher Modus (ECB) macht AES unsicher
Flexibel: 128/192/256-Bit Schlüssel        CBC ohne HMAC: keine Authentifizierung
Gut analysiert, keine prakt. Angriffe      GCM: Nonce-Wiederholung bricht alles
Basis für viele Protokolle (TLS, Fernet)   Kein Schlüsselaustausch (braucht z.B. ECDH)
Post-Quantum: AES-256 gilt als sicher      Padding-Oracle bei CBC (bei Impl.-Fehler)
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>⛔ Falsche Implementierung</b></summary><h6>

```
❌ Fehler 1: ECB-Modus verwenden
────────────────────────────────────────────────────────────────────────
→ Gleiche Klartextblöcke → gleiche Ciphertextblöcke → Muster erkennbar
→ Immer CBC, CTR oder GCM verwenden

❌ Fehler 2: IV / Nonce wiederverwenden
────────────────────────────────────────────────────────────────────────
→ CBC + gleicher IV: erstes Block-Muster bleibt erkennbar
→ GCM + gleiche Nonce: Angreifer kann Schlüssel algebraisch berechnen
→ IV/Nonce immer kryptografisch zufällig und einmalig (os.urandom(16))

❌ Fehler 3: CBC ohne Authentifizierung
────────────────────────────────────────────────────────────────────────
→ Ciphertext kann unbemerkt manipuliert werden (Bit-Flipping-Angriff)
→ Padding-Oracle-Angriff möglich wenn Padding-Fehler zurückgemeldet wird
→ Immer HMAC hinzufügen (Encrypt-then-MAC) oder GCM verwenden

❌ Fehler 4: Schwachen Schlüssel verwenden
────────────────────────────────────────────────────────────────────────
→ AES(key="passwort123") → viel zu kurz und vorhersehbar
→ Schlüssel immer aus CSPRNG (os.urandom(32)) oder KDF (Argon2, PBKDF2)

❌ Fehler 5: IV nicht übertragen
────────────────────────────────────────────────────────────────────────
→ Ohne IV ist Entschlüsselung des ersten Blocks unmöglich
→ IV ist kein Geheimnis – darf unverschlüsselt übertragen werden
→ Typisch: IV wird dem Ciphertext vorangestellt (erste 16 Bytes)
```

</h6></details></h3>

---
