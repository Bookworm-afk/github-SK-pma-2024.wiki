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
```
# HomeActivity

**HomeActivity** slouží jako hlavní rozcestník aplikace po přihlášení.

## Funkce:
- Nabízí tlačítka pro přechod na:
  - **DogWalkingActivity** (zaznamenávání procházek).
  - **StatisticsActivity** (zobrazení statistik).
  - Tlačítko pro ukončení aplikace.

## Kódové detaily:
- Použití tří tlačítek s různými akcemi:
  - Přechod na jiné aktivity pomocí `Intent`.
  - Ukončení aplikace pomocí `finish()`.

### Ukázka kódu:
```kotlin
Button(
    onClick = {
        val intent = Intent(context, StatisticsActivity::class.java)
        context.startActivity(intent)
    },
    modifier = Modifier.fillMaxWidth().padding(bottom = 16.dp)
) {
    Text(text = "Statistics")
}
```
# DogWalkingActivity

**DogWalkingActivity** umožňuje zaznamenávat údaje o procházkách psa, včetně data, délky procházky a dalších parametrů.

## Funkce:
- Výběr data pomocí **CalendarDialog**.
- Ukládání dat do **Firebase Firestore** (`saveWalkingDataToFirestore`).
- Načítání uložených dat z Firestore (`fetchWalkingDataFromFirestore`).
- Zobrazení seznamu záznamů pomocí **LazyColumn**.

## Kódové detaily:
- Data jsou reprezentována třídou `DogWalkingData`.
- Použití **Firebase Firestore** k ukládání a načítání záznamů.

### Ukázka struktury dokumentu ve Firestore:
```kotlin
fun saveWalkingDataToFirestore(selectedDate: LocalDate, context: Context) {
    val auth = FirebaseAuth.getInstance()
    val userEmail = auth.currentUser?.email

    if (userEmail != null) {
        val db = FirebaseFirestore.getInstance()
        val walkingData = hashMapOf(
            "email" to userEmail,
            "date" to selectedDate.toString(),
            "length" to "30 minutes",
            "pee" to false,
            "poo" to false,
            "done" to true
        )

        db.collection("dogWalking")
            .add(walkingData)
            .addOnSuccessListener {
                Toast.makeText(context, "Walking data saved successfully!", Toast.LENGTH_SHORT).show()
            }
            .addOnFailureListener { e ->
                Toast.makeText(context, "Failed to save data: ${e.message}", Toast.LENGTH_SHORT).show()
            }
    } else {
        Toast.makeText(context, "User not authenticated.", Toast.LENGTH_SHORT).show()
    }
}
```

### Ukázka struktury předávání dat do Firestore:
```kotlin
fun saveWalkingDataToFirestore(selectedDate: LocalDate, context: Context) {
    val auth = FirebaseAuth.getInstance()
    val userEmail = auth.currentUser?.email

    if (userEmail != null) {
        val db = FirebaseFirestore.getInstance()
        val walkingData = hashMapOf(
            "email" to userEmail,
            "date" to selectedDate.toString(),
            "length" to "30 minutes",
            "pee" to false,
            "poo" to false,
            "done" to true
        )

        db.collection("dogWalking")
            .add(walkingData)
            .addOnSuccessListener {
                Toast.makeText(context, "Walking data saved successfully!", Toast.LENGTH_SHORT).show()
            }
            .addOnFailureListener { e ->
                Toast.makeText(context, "Failed to save data: ${e.message}", Toast.LENGTH_SHORT).show()
            }
    } else {
        Toast.makeText(context, "User not authenticated.", Toast.LENGTH_SHORT).show()
    }
}
```

# StatisticsActivity

**StatisticsActivity** zobrazuje statistiky o aktivitách psa. Tato aktivita je zatím jednoduchá a obsahuje základní UI.

## Funkce:
- Zobrazení uvítací zprávy.
- Tlačítko pro spuštění další aktivity (zatím neimplementováno).

## Kódové detaily:
- Použití `Scaffold` pro základní rozvržení UI.
- Možnost rozšíření o grafy a další vizualizace statistik.

### Ukázka kódu:
```kotlin
Scaffold(
    modifier = Modifier.fillMaxSize(),
    content = { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
                .padding(16.dp),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(
                text = "Welcome to Statistics!",
                style = MaterialTheme.typography.headlineMedium,
                modifier = Modifier.padding(bottom = 16.dp)
            )

            Button(
                onClick = { /* Future implementation */ },
                modifier = Modifier.fillMaxWidth()
            ) {
                Text(text = "View Graphs")
            }
        }
    }
)
```
# Bezpečnostní pravidla Firestore

Pro zjednodušení přístupu k datům byla nastavena pravidla, která umožňují čtení i zápis všem uživatelům. Tato pravidla jsou vhodná pouze pro aplikace, které nebudou veřejně distribuovány, ale sdíleny pouze s důvěryhodnými osobami.

## Pravidla Firestore:
```jkotlin
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```
# Implementace Firebase do Android Studia
Přidání Firebase do Android Studia jsem dělal přes tools > Firebase a dále postupoval podle návodu.

### Závislosti v `build.gradle` (modul app):
```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.google.gms.google.services)
}

dependencies {
    implementation(libs.firebase.auth.ktx)
    implementation(libs.firebase.firestore)
    implementation(libs.firebase.database)
}
```

## Konfigurace AndroidManifest
Firebase vyžaduje správné nastavení v souboru `AndroidManifest.xml`.

### Ukázka konfigurace v `AndroidManifest.xml`:
```xml
<application
    android:allowBackup="true"
    android:dataExtractionRules="@xml/data_extraction_rules"
    android:fullBackupContent="@xml/backup_rules"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:supportsRtl="true"
    android:theme="@style/Theme.Ginnapp"
    tools:targetApi="31">
    
    <!-- Hlavní aktivita -->
    <activity
        android:name=".MainActivity"
        android:exported="true"
        android:label="@string/app_name"
        android:theme="@style/Theme.Ginnapp">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>

    <!-- Další aktivity -->
    <activity android:name=".HomeActivity" />
    <activity android:name=".DogWalkingActivity" />
    <activity android:name=".StatisticsActivity" />
</application>
```