# LAB5-SECURITE
# OWASP UnCrackable Level 2 — Write-up

Analyse statique d'une application Android qui cache sa logique de vérification dans une bibliothèque native via JNI.

---

## Objectif

Retrouver la chaîne secrète attendue par l'application en analysant le code Java et le binaire natif `libfoo.so`.

---

## Outils utilisés

| Outil | Usage |
|-------|-------|
| ADB | Installation de l'APK sur l'émulateur |
| Android Studio | Gestion de l'émulateur (API 30, x86_64, AOSP) |
| JADX | Décompilation du code Java |
| Ghidra | Analyse statique du binaire natif |
| Frida | Bypass de la détection root au runtime |
| Python 3 | Décodage de valeurs hexadécimales |

---

## Étapes

### 1. Installation

```bash
adb install UnCrackable-Level2.apk
```

> L'application détecte le root de l'émulateur et se ferme immédiatement. Un bypass runtime est nécessaire pour interagir avec l'interface.

---

### 2. Analyse Java avec JADX

Ouverture de l'APK dans JADX. Points clés identifiés dans `MainActivity` :

```java
static {
    System.loadLibrary("foo"); // charge libfoo.so
}
```

```java
// La vérification passe par CodeCheck
if (this.m.a(string)) { /* succès */ }
```

Dans `CodeCheck` :

```java
private native boolean bar(byte[] bArr); // implémentée dans le natif

public boolean a(String str) {
    return bar(str.getBytes());
}
```

Le mot-clé `native` indique que `bar()` est implémentée en C dans `libfoo.so`.

---

### 3. Extraction de libfoo.so

Un APK est une archive ZIP. On l'extrait pour récupérer la bibliothèque :

```bash
unzip UnCrackable-Level2.apk -d uncrackable_l2
ls uncrackable_l2/lib/
# arm64-v8a  armeabi-v7a  x86  x86_64
```

On prend la version `x86_64` qui correspond à notre émulateur :

```
uncrackable_l2/lib/x86_64/libfoo.so
```

---

### 4. Analyse avec Ghidra

Import de `libfoo.so` dans Ghidra (format ELF x86_64 reconnu automatiquement).

Dans la liste des **Exports**, on localise la fonction JNI :

```
Java_sg_vantagepoint_uncrackable2_CodeCheck_bar
```

Le pseudo-code décompilé révèle :

```c
builtin_strncpy(local_38, "Thanks for all the fish", 0x18);
iVar1 = strncmp(__s1, local_38, 0x17);
```

La chaîne secrète est stockée **en clair** dans le binaire et comparée à l'entrée utilisateur via `strncmp`.

---

### 5. Validation

La chaîne retrouvée est :

```
Thanks for all the fish
```

Saisie dans l'application → message **"This is the correct secret."** ✅

---

## Flux de l'application

```
Utilisateur
    ↓
MainActivity.verify()
    ↓
CodeCheck.a(String)
    ↓
CodeCheck.bar(byte[])   ← méthode native
    ↓
libfoo.so
    ↓
strncmp(input, "Thanks for all the fish", 23)
    ↓
succès / échec
```

---

## Ce qu'on retient

- Déplacer la logique dans du code natif **ne protège pas** le secret — un binaire `.so` reste analysable statiquement avec Ghidra
- Les fonctions JNI sont exportées avec un nom dérivé du package Java : `Java_<package>_<classe>_<méthode>`
- `strncmp` en C est facilement repérable par décompilation
- L'OWASP MASTG recommande de traiter le code natif avec la même rigueur que le code Java lors d'un audit de sécurité mobile

---

