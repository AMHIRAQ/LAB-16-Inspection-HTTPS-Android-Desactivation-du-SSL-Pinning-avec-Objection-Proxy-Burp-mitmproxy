# LAB 16 – Inspection HTTPS Android : Désactivation du SSL Pinning avec Objection + Proxy

## 📖 Description

Ce laboratoire présente l'utilisation d'**Objection**, une surcouche de **Frida**, pour contourner les mécanismes de **SSL Pinning** sur Android et permettre l'inspection du trafic HTTPS via un proxy tel que **Burp Suite** ou **mitmproxy**.

L'objectif est de comprendre le fonctionnement des contrôles TLS dans les applications Android et d'apprendre à analyser leur trafic réseau dans un environnement de test autorisé.

> ⚠️ **Avertissement éthique**
>
> Les techniques décrites dans ce laboratoire doivent être utilisées uniquement sur des appareils et applications dont vous êtes propriétaire ou dans le cadre d'un audit autorisé.

---

## 🎯 Objectifs

À la fin de ce laboratoire, vous serez capable de :

- Installer et configurer Objection.
- Configurer Frida et frida-server.
- Mettre en place un proxy HTTPS.
- Installer un certificat CA sur Android.
- Désactiver le SSL Pinning avec Objection.
- Capturer et analyser le trafic HTTPS d'une application Android.
- Diagnostiquer les problèmes courants liés au SSL Pinning.

---

## 🛠️ Prérequis

### Logiciels

- Python 3.8+
- Frida
- Frida Tools
- Objection
- Android Platform Tools (ADB)
- Burp Suite ou mitmproxy

### Matériel

- Appareil Android 8+ ou émulateur
- Câble USB
- Débogage USB activé

---

## 📚 Technologies utilisées

| Technologie | Description |
|------------|------------|
| Frida | Instrumentation dynamique |
| Objection | Interface simplifiée basée sur Frida |
| ADB | Communication avec Android |
| Burp Suite | Proxy d'interception HTTPS |
| mitmproxy | Proxy TLS open-source |
| SSL/TLS | Sécurisation des communications |
| OkHttp | Bibliothèque réseau Android |
| Conscrypt | Implémentation TLS Android |

---

## 📂 Contenu du laboratoire

### 1. Installation d'Objection

- Installation via pipx
- Installation via pip
- Vérification des versions
- Configuration de l'environnement

### 2. Préparation de l'appareil Android

- Activation du Débogage USB
- Installation de frida-server
- Vérification de la connexion Frida
- Configuration des ports

### 3. Mise en place du proxy HTTPS

#### Burp Suite

- Configuration du proxy
- Installation du certificat CA
- Vérification des requêtes HTTPS

#### mitmproxy

- Configuration du service
- Installation du certificat
- Validation du trafic

### 4. Désactivation du SSL Pinning

Deux modes sont étudiés :

#### Spawn (recommandé)

Injection avant le démarrage de l'application afin de contourner les vérifications exécutées très tôt.

#### Attach

Connexion à une application déjà ouverte lorsque le mode Spawn provoque des instabilités.

### 5. Validation

- Génération de trafic HTTPS
- Vérification dans Burp ou mitmproxy
- Contrôle des hooks Objection

### 6. Dépannage

- Problèmes Frida
- Erreurs de connexion
- Crashs au démarrage
- Applications utilisant Cronet
- SSL Pinning natif
- Applications obfusquées

---

## 🔍 Cas étudiés

### Applications utilisant OkHttp

- Désactivation des vérifications de certificats
- Capture du trafic HTTPS

### Applications utilisant Conscrypt

- Neutralisation des TrustManagers Android

### Applications utilisant Cronet

- Identification des limites d'Objection
- Introduction aux techniques complémentaires

### SSL Pinning natif

- Compréhension des limites des hooks Java
- Orientation vers Frida natif

---

## 📋 Checklist de validation

- [ ] Frida installé
- [ ] Objection installé
- [ ] frida-server opérationnel
- [ ] ADB détecte l'appareil
- [ ] Proxy HTTPS configuré
- [ ] Certificat CA installé
- [ ] Application lancée avec Objection
- [ ] SSL Pinning désactivé
- [ ] Trafic HTTPS visible dans le proxy

---

## 🐞 Dépannage rapide

### Impossible de se connecter à frida-server

- Vérifier `adb devices`
- Vérifier que `frida-server` est lancé
- Contrôler les versions Frida

### Aucun trafic visible

- Vérifier le proxy
- Vérifier le certificat CA
- Vérifier la configuration réseau

### L'application plante au lancement

- Utiliser le mode Attach
- Réduire les modules chargés au démarrage

### SSL Pinning toujours actif

- Vérifier l'utilisation de Cronet
- Vérifier un éventuel pinning natif
- Utiliser des hooks Frida complémentaires

---

## 🎓 Compétences acquises

- Analyse dynamique Android
- Utilisation avancée d'Objection
- Instrumentation avec Frida
- Inspection TLS/HTTPS
- Compréhension du SSL Pinning
- Débogage réseau mobile

---

## 📁 Livrables recommandés

- Capture de la configuration Frida
- Capture de la configuration Objection
- Journal d'exécution
- Capture du trafic HTTPS intercepté
- Rapport d'analyse

---

## ⚖️ Cadre légal

Ce laboratoire est destiné :

- À la formation en cybersécurité.
- À la recherche académique.
- Aux audits autorisés.
- Aux environnements de test contrôlés.

Toute utilisation non autorisée sur des systèmes tiers est interdite.

---

## 👨‍💻 Auteur

Laboratoire de cybersécurité Android – Inspection HTTPS et contournement du SSL Pinning avec Objection.
