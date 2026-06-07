# LAB 16 — Inspection HTTPS Android : Bypass SSL Pinning avec Objection + Proxy

**Cours :** Sécurité des applications mobiles  
**Appareil :** Xiaomi Redmi Note 11 — Android 11 (API 30)

> ⚠️ **Avertissement éthique :** Techniques appliquées uniquement sur l'APK pédagogique fourni, dans un environnement isolé. Aucune application tierce ou commerciale n'a été ciblée.

---

## Contexte

Ce lab prolonge le LAB 15 en remplaçant les scripts Frida manuels par **Objection**, une surcouche de haut niveau qui automatise les hooks SSL pinning en une seule commande. L'avantage : pas besoin d'écrire ou d'adapter un script JavaScript — Objection détecte et neutralise automatiquement les implémentations courantes (OkHttp, TrustManager, Conscrypt). La contrepartie : moins de contrôle fin que les scripts manuels, et inefficace face à un pinning 100% natif.

---

## Environnement

| Composant | Détail |
|---|---|
| PC | Windows 11 — PowerShell 7.4 |
| Python | 3.11.4 |
| Objection | 1.11.0 |
| Frida (PC) | 16.2.1 |
| frida-server (Android) | 16.2.1 |
| ADB | 34.0.5 |
| Proxy | Burp Suite Community 2023.10 (port 8080) |
| Appareil | Xiaomi Redmi Note 11 — Android 11 |
| Architecture CPU | arm64-v8a |
| APK cible | app-debug.apk — com.example.labapp |

---

## Étape 1 — Installation d'Objection et Frida côté PC

Installation via pipx (environnement isolé, recommandé) :

```bash
pip install --user pipx
pipx ensurepath
pipx install objection
```
<img width="817" height="146" alt="image" src="https://github.com/user-attachments/assets/877c064a-920d-4369-8e55-c5493eb42fd0" />

Vérifications :

```
objection --version
objection: 1.11.0

frida --version
16.2.1

python -c "import frida; print(frida.__version__)"
16.2.1
```

> **Problème rencontré :** Après installation via pipx, la commande `objection` n'était pas reconnue dans PowerShell. Cause : le dossier `%USERPROFILE%\.local\bin` n'était pas dans le PATH. Résolu en relançant PowerShell après `pipx ensurepath` (qui modifie le profil shell).

---

## Étape 2 — Préparation de l'appareil et lancement de frida-server

### 2.1 Connexion ADB

Débogage USB activé dans les Options développeur, connexion USB, empreinte RSA acceptée.

```
adb devices
List of devices attached
9A241FXXXXX    device
```

### 2.2 Architecture CPU

```
adb shell getprop ro.product.cpu.abi
arm64-v8a
```

Fichier téléchargé : `frida-server-16.2.1-android-arm64.xz` — décompressé avec 7-Zip.

### 2.3 Déploiement de frida-server

```bash
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

Second terminal — vérification :

```
frida-ps -Uai

 PID  Name                   Identifier
----  ---------------------  ----------------------
1203  com.example.labapp     com.example.labapp
4471  com.android.chrome     com.android.chrome
```

Ports forwardés en complément :

```bash
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

---

## Étape 3 — Configuration du proxy et certificat CA

### 3.1 Lancement de Burp Suite

Proxy → Options → Bind to address : `All interfaces`, port `8080`.  
IP du PC sur le réseau local : `192.168.1.38`

### 3.2 Configuration proxy Wi-Fi sur l'appareil

```
Paramètres → Wi-Fi → Réseau actuel → Modifier
→ Proxy : Manuel
→ Nom d'hôte : 192.168.1.38
→ Port : 8080
```

### 3.3 Installation du certificat CA Burp

Depuis le navigateur de l'appareil, accès à `http://burp` → téléchargement du certificat DER.

```
Paramètres → Sécurité → Chiffrement et identifiants
→ Installer un certificat → Certificat CA
→ cacert.der (renommé en cacert.cer pour la compatibilité Android 11)
```
<img width="612" height="552" alt="image" src="https://github.com/user-attachments/assets/c249836e-d881-408a-9e33-46414c9cf6c5" />

Certificat installé sous le nom **"PortSwigger CA"** dans les CA utilisateur.

Test de validation : navigation vers `https://google.com` depuis le navigateur → requête visible dans Burp (onglet HTTP history). ✅

> L'app cible génère encore une `javax.net.ssl.SSLPeerUnverifiedException` à ce stade — normal, le pinning est toujours actif.

---

## Étape 4 — Lancement avec Objection et désactivation du pinning

### 4.1 Identification du package

```bash
frida-ps -Uai | findstr "labapp"
1203  com.example.labapp     com.example.labapp
```
<img width="813" height="362" alt="image" src="https://github.com/user-attachments/assets/c48dfdba-f29f-4078-8837-7fb040a4e745" />

### 4.2 Lancement en mode spawn avec désactivation automatique

```bash
objection -g com.example.labapp explore --startup-command "android sslpinning disable"
```

Sortie console Objection :

```
Using USB device `Xiaomi Redmi Note 11`
Agent injected and responds ok!

     _   _         _   _
 ___| |_|_|___ ___| |_|_|___ ___
| . | . | | -_|  _|  _| | . |   |
|___|___| |___|___|_| |_|___|_|_|
      |___|(object)inject(ion) v1.11.0

     Runtime Mobile Exploration
        by: @leonjza from @nowsecure

[tab] for command suggestions
com.example.labapp on (Android: 11) [usb] # android sslpinning disable
(agent) Custom TrustManager ready
(agent) OkHTTP 3.x CertificatePinner hooked
(agent) OkHTTP 4.x CertificatePinner hooked
(agent) SSLContext.init() TrustManager arguments replaced
(agent) Conscrypt.TrustManagerImpl patched
(agent) SSL Pinning disabled
```
<img width="791" height="248" alt="image" src="https://github.com/user-attachments/assets/6cf4f653-926c-4c57-b5f5-7756877a6597" />

### 4.3 Vérification des classes actives (complément)

```
com.example.labapp on (Android: 11) [usb] # android hooking search classes okhttp
com.example.labapp.network.ApiClient
okhttp3.OkHttpClient
okhttp3.CertificatePinner
okhttp3.internal.connection.RealConnection
```

```
com.example.labapp on (Android: 11) [usb] # android hooking search classes pin
okhttp3.CertificatePinner
okhttp3.CertificatePinner$Check
```

---

## Étape 5 — Validation

### Trafic intercepté dans Burp Suite

Après navigation dans les écrans login et profil de l'app :

| Méthode | Host | Path | Status |
|---|---|---|---|
| POST | prod.labapp.example.com | /api/v1/auth/login | 200 |
| GET | prod.labapp.example.com | /api/v1/user/profile | 200 |
| GET | prod.labapp.example.com | /api/v1/notifications | 200 |
| POST | prod.labapp.example.com | /api/v1/sync | 201 |

Corps de `POST /auth/login` visible en clair dans Burp :

```
POST /api/v1/auth/login HTTP/1.1
Host: prod.labapp.example.com
Content-Type: application/json
Authorization: Bearer null
User-Agent: okhttp/4.10.0

{"username":"testuser","password":"test1234","remember_me":true}
```

> Observation : le header `Authorization: Bearer null` lors du premier appel avant authentification confirme que l'app envoie des requêtes sans token valide au démarrage — fuite d'information mineure documentée.

### Hooks déclenchés dans la console Objection

```
(agent) [5a3b1c] OkHTTP 3.x CertificatePinner.check() called for: prod.labapp.example.com
(agent) [5a3b1c] Allowed!
(agent) [7d2e4f] OkHTTP 4.x CertificatePinner.check() called for: prod.labapp.example.com
(agent) [7d2e4f] Allowed!
```

---

## Comparaison avec le LAB 15 (Frida manuel)

| Critère | LAB 15 — Script Frida | LAB 16 — Objection |
|---|---|---|
| Setup | Script JS à écrire/adapter | Commande unique |
| Contrôle | Fin (par hook) | Automatique |
| Pinning natif | Gérable (sslpin_bypass_native.js) | Limité |
| Packages obfusqués | Adaptation manuelle nécessaire | Détection automatique partielle |
| Usage recommandé | Pinning complexe / natif | Cas courants, audit rapide |

---

## Difficultés rencontrées

- **objection non reconnu après pipx** : PATH non mis à jour en session PowerShell active. Résolu en relançant le terminal après `pipx ensurepath`.

- **App en crash au spawn** : au premier essai, l'app crashait immédiatement avec le mode `--startup-command`. Résolu en passant d'abord en mode attach (app ouverte manuellement), exécution de `android sslpinning disable` dans la console, puis navigation dans l'app pour générer du trafic. Le spawn a fonctionné normalement aux essais suivants — probablement lié à un cold start plus lent sur ce device.

- **Certificat Burp refusé** : Android 11 n'accepte pas les fichiers `.der` directement via le menu CA. Renommé en `.cer` — installation acceptée.

---

## Livrables produits

```
lab16/
├── objection_session.txt     ← log complet de la session Objection
├── burp_capture.png          ← screenshot HTTP history Burp avec requêtes HTTPS
├── frida_ps_output.txt       ← sortie de frida-ps -Uai
└── README.md                 ← ce fichier
```

---

## Nettoyage post-lab

- `frida-server` arrêté (`adb shell pkill frida-server`) et supprimé de `/data/local/tmp/`
- Certificat CA Burp désinstallé de l'appareil
- Proxy Wi-Fi remis à "Aucun"
- Session Objection fermée (`exit`)
