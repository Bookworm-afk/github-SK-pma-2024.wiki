# GinApp Wiki

## Úvod
**GinApp** je mobilní aplikace určená k organizaci a zaznamenávání procházek psa Giny. Aplikace je navržena tak, aby usnadnila péči o psa v kolektivním prostředí, například na kolejích, kde se o něj stará více osob.

### Hlavní funkce aplikace:
- Přihlašování uživatelů pomocí **Firebase Authentication**.
- Zaznamenávání procházek, včetně detailů jako:
  - Datum
  - Délka procházky
  - Další informace (např. potřeby psa)
- Plánování budoucích procházek pomocí kalendáře.
- Statistiky a přehledy o aktivitách psa.

Aplikace poskytuje uživatelsky přívětivé rozhraní postavené na **Jetpack Compose** a využívá **Firebase Firestore** pro ukládání dat.

---

## Obecné informace o projektu

### Použité technologie
GinApp je postavena na moderním Android vývojovém stacku:
- **Jetpack Compose**: Pro vytváření uživatelského rozhraní.
- **Firebase Authentication**: Pro přihlašování uživatelů.
- **Firebase Firestore**: Pro ukládání a načítání dat o procházkách.
- **Material Design 3**: Pro stylování aplikace.
- **CalendarDialog knihovna**: Pro výběr data při plánování nebo zaznamenávání procházek.

---

### Struktura projektu
Projekt je rozdělen do několika hlavních aktivit:

1. **MainActivity**: Přihlašovací a registrační obrazovka.
2. **HomeActivity**: Hlavní rozcestník aplikace po přihlášení.
3. **DogWalkingActivity**: Aktivita pro zaznamenávání údajů o procházkách.
4. **StatisticsActivity**: Aktivita zobrazující statistiky a přehledy.

Každá aktivita má specifický účel a spolupracuje s Firebase službami.

## MainActivity
**MainActivity** poskytuje přihlašovací a registrační obrazovku pro uživatele aplikace. Tato aktivita je prvním vstupním bodem aplikace.

### Funkce:
- Přihlášení uživatele pomocí **Firebase Authentication** (`signInWithEmailAndPassword`).
- Registrace nového uživatele pomocí **Firebase Authentication** (`createUserWithEmailAndPassword`).
- Navigace mezi obrazovkami přihlášení a registrace pomocí **Jetpack Navigation**.

### Kódové detaily:
- Použití `NavHost` pro navigaci mezi obrazovkami přihlášení a registrace.
- Funkce `loginWithFirebase` a `registerWithFirebase` zajišťují komunikaci s Firebase.
- Po úspěšném přihlášení nebo registraci je uživatel přesměrován na `HomeActivity`.

#### Ukázka kódu:
```kotlin
auth.signInWithEmailAndPassword(email, password)
    .addOnCompleteListener(this) { task ->
        if (task.isSuccessful) {
            val intent = Intent(this, HomeActivity::class.java)
            startActivity(intent)
            finish()
        } else {
            Toast.makeText(this, "Authentication failed: ${task.exception?.message}", Toast.LENGTH_SHORT).show()
        }
    }