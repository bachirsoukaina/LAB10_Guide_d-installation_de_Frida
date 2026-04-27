# Laboratoire Frida - Instrumentation Android

**Réalisé par :** Soukaina Bachir
**Date :** 27/04/2026  
**Plateforme :** Windows 10 / PowerShell  
**Appareil :** Émulateur Android (x86_64) 

---

## Vérification de l'environnement

| Capture | Description |
|---------|-------------|
| `<img width="438" height="131" alt="1" src="https://github.com/user-attachments/assets/ddfb279d-9800-4bc7-a14b-8050af63905e" />
` | Vérification des versions : Frida 17.9.1 ✅ |

**Contenu vérifié :**
frida --version : 17.9.1
frida-ps --version : 17.9.1
frida library : 17.9.1

text

L'environnement Frida est correctement installé sur le poste de travail.

## Objectif du laboratoire

Mise en place de l'environnement Frida pour l'injection dynamique de scripts JavaScript dans des applications Android.

---

## Prérequis vérifiés

| Prérequis | Statut |
|-----------|--------|
| Python 3.14 | ✅ |
| Pip | ✅ |
| Frida 17.9.1 | ✅ |
| ADB Platform Tools | ✅ |
| Émulateur Android (x86_64) | ✅ |
| Débogage USB activé | ✅ |

---

## Procédure et preuves

### Étape 1 : Vérification de la connexion ADB

| Description | Commande | Capture |
|-------------|----------|---------|
| Connexion émulateur | `adb devices` | `<img width="328" height="52" alt="adb_devices" src="https://github.com/user-attachments/assets/8db11374-6d50-456b-8269-a09bb446a1c6" />
` |

**Résultat :** 
- Appareil physique : `RZ8R90L3DMB - device` ✅
- Émulateur : `emulator-5554 - device` ✅

---

### Étape 2 : Identification de l'architecture CPU

| Description | Commande | Capture |
|-------------|----------|---------|
| Architecture de l'émulateur | `adb shell getprop ro.product.cpu.abi` | `<img width="555" height="40" alt="cpu_architecture" src="https://github.com/user-attachments/assets/7a83dd97-7b70-424d-aefc-204f9d816f2b" />
` |

**Résultat :** `x86_64` ✅

---

### Étape 3 : Déploiement de frida-server

| Description | Commande | Capture |
|-------------|----------|---------|
| Vérification processus frida-server | `adb shell ps \| findstr frida` | `<img width="490" height="28" alt="frida-server_running" src="https://github.com/user-attachments/assets/2a3c2af9-b8d0-46cf-9e6a-fd06d9e61b24" />
` |

**Résultat :** Processus frida-server actif (PID: 5758) ✅

---

### Étape 4 : Redirection des ports ADB

| Description | Commande | Capture |
|-------------|----------|---------|
| Vérification ports forwardés | `adb forward --list` | `<img width="278" height="59" alt="adb_forward" src="https://github.com/user-attachments/assets/437291a0-a56c-403f-abf4-b2a16b29038d" />
` |

**Résultat :** Ports 27042 et 27043 correctement redirigés vers l'émulateur ✅

---

### Étape 5 : Test de connexion Frida

| Description | Commande | Capture |
|-------------|----------|---------|
| Liste des processus Android | `frida-ps -U` | `<img width="533" height="212" alt="frida-ps_-U" src="https://github.com/user-attachments/assets/1437195b-45ed-414e-974b-2651577b213f" />
` |

**Résultat :** Liste complète des processus (Camera, Chrome, Settings, etc.) ✅

---

### Étape 6 : Création du script d'injection

| Description | Fichier | Capture |
|-------------|---------|---------|
| Script JavaScript de test | `hello.js` | `<img width="333" height="137" alt="hello_js_content" src="https://github.com/user-attachments/assets/5d41606d-6cf8-448c-b7f8-8c5db72fccc9" />
` |

**Contenu du script :**
```javascript
Java.perform(function () {
  console.log("[+] Frida Java.perform OK");
});<img width="425" height="78" alt="Capture d’écran 2026-04-26 224243" src="https://github.com/user-attachments/assets/6c7f7ed5-0f42-4d4c-84c6-c18bfb73eeef" />
