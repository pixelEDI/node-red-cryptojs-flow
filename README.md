# Node-RED CryptoJS Verschlüsselung Flow

Wiederverwendbarer Verschlüsselungs- und Entschlüsselungs-Flow für Node-RED mit CryptoJS (AES).

YT-Video: <https://youtu.be/UGEzhNPdM7U>

## Vorteile dieser Methode

Dieser Ansatz ist besonders praktisch, wenn du:
- 🔐 **Individuelle Verschlüsselung** für verschiedene API-Calls brauchst
- 📦 **npm-Module direkt in Functions** laden möchtest (ohne separate Node-RED-Nodes)
- 🔄 **Wiederverwendbare Verschlüsselung** im gesamten Flow nutzen willst
- 🎯 **Flexibel verschiedene Passwörter** pro Aufruf verwenden möchtest

## Voraussetzungen

- Das Modul `crypto-js` wird beim ersten Aufruf automatisch installiert
- In der `settings.js` muss `functionExternalModules: true` gesetzt sein (ist standardmäßig aktiviert)

## Installation

1. Flow-JSON kopieren
2. In Node-RED: **Menü → Import → Clipboard**
3. JSON einfügen und importieren
4. **⚠️ WICHTIG:** In jeder Function-Node zum **Tab "Setup"** wechseln und manuell eintragen:
   - **Variable:** `cryptojs`
   - **Module:** `crypto-js`
   
   *(Das Modul wird beim Import NICHT automatisch mitgeladen und muss manuell im Setup-Tab eingetragen werden!)*
5. Deploy drücken - Node-RED lädt das Modul automatisch im Hintergrund


## Verwendung

### Verschlüsseln
Verwende einen **Link Call** Node, der auf `encrypt` verweist:
```javascript
msg.payload = "Mein geheimer Text";
msg.key = "MeinPasswort123";  // Optional, sonst Default
// → Link Call zu "encrypt"
```

### Entschlüsseln
Verwende einen **Link Call** Node, der auf `decrypt` verweist:
```javascript
msg.payload = "U2FsdGVkX1...";  // Verschlüsselter Text
msg.key = "MeinPasswort123";    // Gleiches Passwort wie beim Verschlüsseln
// → Link Call zu "decrypt"
```

## Beispiel

Der Flow enthält Test-Inject-Nodes:
1. **Encrypt-Test:** Verschlüsselt "hallo cryptojs modul"
2. **Decrypt-Test:** Entschlüsselt den verschlüsselten String wieder

## Standard-Passwort

Falls kein `msg.key` angegeben wird:
```
"MeinPasswort123"
```

