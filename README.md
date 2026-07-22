# TP OpenSSL — Chiffrement asymétrique avec un fichier volumineux

## Objectif

Ce TP illustre une **limite fondamentale du chiffrement asymétrique (RSA)** : il ne peut chiffrer que de très petites quantités de données (limitées par la taille de la clé), et devient donc inutilisable tel quel sur un gros fichier. On explore ensuite deux solutions pour contourner ce problème.

## Fichiers du TP

| Fichier | Description |
|---|---|
| `Private.key` | Clé privée RSA générée avec le certificat |
| `cert` | Certificat auto-signé (contient la clé publique) |
| `Public.key` | Clé publique extraite du certificat |
| `LargeFile` | Fichier volumineux de test (créé avec `dd`) |
| `LargeFile2` | Fichier volumineux de test (créé avec `fallocate`) |
| `LargeFile2.enc` | `LargeFile2` chiffré via `openssl smime` (Solution 1) |
| `LargeFile3.enc` | Résultat du déchiffrement de `LargeFile2.enc` (fichier en clair, malgré le nom) |
| `KEY` | Clé symétrique aléatoire générée pour la Solution 2 |
| `LargeFile2.enc2` | `LargeFile2` chiffré avec la clé `KEY` (Solution 2) |
| `LargeFile4` | Résultat du déchiffrement de `LargeFile2.enc2`, vérifié identique à `LargeFile2` |

## 1. Création d'un fichier volumineux (pour le test)

```bash
dd if=/dev/zero of=LargeFile bs=1024 count=0 seek=$[300*2]
```
Crée un fichier "creux" (sparse) de 600 Mo rempli de zéros, rapidement, sans écrire réellement tous les blocs sur le disque.

**Ou plus simple :**
```bash
fallocate -l 600M LargeFile2
```
Alloue directement 600 Mo d'espace disque pour le fichier.

## 2. Générer une clé privée et un certificat

```bash
openssl req -x509 -nodes -days 100000 -newkey rsa:2048 -keyout Private.key -out cert
```
- `-newkey rsa:2048` : génère une nouvelle clé RSA de 2048 bits en même temps que la demande
- `-x509` : produit directement un certificat auto-signé
- `-nodes` : clé privée non chiffrée par mot de passe

## 3. Extraire la clé publique du certificat

```bash
openssl x509 -in cert -pubkey -noout > Public.key
```

## 4. Tentative de chiffrement RSA direct — ÉCHEC ATTENDU

```bash
openssl rsautl -encrypt -pubin -inkey Public.key -in LargeFile2 -out LargeFile2.enc
```
Ou directement avec le certificat :
```bash
openssl rsautl -encrypt -pubin -inkey cert -in LargeFile2 -out LargeFile2.enc
```

⚠️ **Ces deux commandes échouent sur un fichier volumineux.** RSA ne peut chiffrer qu'un bloc de données **plus petit que la taille de la clé** (pour une clé 2048 bits, environ 245 octets max avec le padding par défaut) — largement insuffisant pour un fichier de plusieurs centaines de Mo.

---

## Solution 1 — Chiffrement hybride avec `openssl smime`

C'est l'approche standard utilisée en pratique (c'est ce que fait S/MIME, et similaire au principe utilisé par TLS/HTTPS) : RSA ne chiffre pas directement le fichier, mais **une clé symétrique aléatoire**, qui elle-seule chiffre les données (rapide, sans limite de taille).

### Chiffrement
```bash
openssl smime -encrypt -aes256 -in LargeFile2 -binary -outform PEM -out LargeFile2.enc cert
```
- Une clé AES-256 aléatoire est générée en interne pour chiffrer le fichier
- Cette clé AES est elle-même chiffrée avec la clé **publique** RSA (contenue dans `cert`) — comme elle est petite, RSA peut la chiffrer sans problème
- Le résultat final combine les deux dans un seul fichier

### Déchiffrement
```bash
openssl smime -decrypt -aes256 -in LargeFile2.enc -binary -inform PEM -inkey Private.key -out LargeFile3.enc
```
- La clé privée RSA déchiffre d'abord la clé AES, qui déchiffre ensuite le fichier

---

## Solution 2 — Générer sa propre clé symétrique manuellement

Une approche plus artisanale mais qui illustre le même principe : séparer la clé de chiffrement du fichier chiffré lui-même.

### Génération d'une clé aléatoire
```bash
openssl rand -base64 32 > KEY
```
Génère 32 octets aléatoires (256 bits), encodés en Base64, stockés dans le fichier `KEY`.

### Chiffrement avec cette clé
```bash
openssl enc -aes-256-cbc -salt -in LargeFile2 -out LargeFile2.enc2 -pass file:./KEY -iter 2
```
- `-pass file:./KEY` : utilise le contenu du fichier `KEY` comme passphrase, au lieu d'une saisie manuelle

### Déchiffrement
```bash
openssl enc -aes-256-cbc -salt -in LargeFile2.enc2 -out LargeFile4 -pass file:./KEY -iter 2 -d
```

### Vérification — le fichier déchiffré est-il identique à l'original ?
```bash
diff LargeFile4 LargeFile2
```
Aucune sortie = les deux fichiers sont **identiques**, le chiffrement/déchiffrement a fonctionné sans perte.

---

## Ce qu'on retient

| | RSA seul | Solution hybride (smime) | AES + clé fichier |
|---|---|---|---|
| Taille de données supportée | Quelques centaines d'octets max | Illimitée | Illimitée |
| Vitesse sur gros fichier | Impossible | Rapide (AES fait le gros du travail) | Rapide |
| Partage de la clé | N/A | Clé publique du destinataire suffit | Le fichier `KEY` doit être transmis de façon sécurisée |

C'est exactement le principe utilisé par HTTPS/TLS : l'asymétrique sert à échanger une clé de session, et le symétrique chiffre ensuite le trafic réel — combinant sécurité de l'asymétrique et rapidité du symétrique.

## Démo

[![asciicast](https://asciinema.org/a/XXXXXX.svg)](https://asciinema.org/a/XXXXXX)
