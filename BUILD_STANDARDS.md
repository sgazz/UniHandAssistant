# Build Standards za UniHand Projekte

## Pregled

Ovaj dokument definiše standardne verzije i build konfiguraciju za sve UniHand projekte. Cilj je da se izbegnu konflikti verzija i da se održi konzistentnost kroz sve projekte.

## Standardne Verzije

### Gradle i Plugin-i
- **Gradle**: 8.5
- **Kotlin**: 1.9.20
- **Android Gradle Plugin**: 8.2.0

### Android SDK
- **compileSdk**: 34
- **targetSdk**: 34
- **minSdk**: 24

### Dependencies
- **AndroidX Core**: 1.12.0
- **Material Design**: 1.11.0
- **Lifecycle**: 2.7.0
- **Activity**: 1.8.2
- **Fragment**: 1.6.2

## Korišćenje Centralizovane Konfiguracije

### 1. Uključivanje u build.gradle
```gradle
// Učitaj centralizovanu konfiguraciju
apply from: '../../build-config.gradle'
```

### 2. Korišćenje verzija
```gradle
android {
    compileSdk compileSdkVersion
    // ...
    defaultConfig {
        minSdk minSdkVersion
        targetSdk targetSdkVersion
    }
}
```

### 3. Korišćenje dependencies
```gradle
dependencies {
    // Standardne Android dependencies
    androidDependencies.each { implementation it }
    
    // Utility dependencies
    utilityDependencies.each { implementation it }
    
    // Test dependencies
    testDependencies.each { testImplementation it }
}
```

## Upgrade Proces

### Kada ažurirati verzije?
- Kada se pojave sigurnosne patcheve
- Kada se pojave značajne nove funkcionalnosti
- Kada se završe LTS verzije

### Kako ažurirati?
1. Ažuriraj verzije u `build-config.gradle`
2. Testiraj build na svim projektima
3. Ažuriraj dokumentaciju
4. Commit-uj promene

## Troubleshooting

### Problem: "Call requires API level X"
- Proveri da li koristiš `commit()` umesto `apply()` za SharedPreferences
- Proveri da li je minSdk postavljen ispravno

### Problem: Gradle sync greške
- Proveri da li su verzije kompatibilne
- Proveri da li je gradle wrapper ažuriran

### Problem: Dependency konflikti
- Proveri da li koristiš centralizovane dependencies
- Proveri da li su verzije kompatibilne

## Template za Novi Projekt

```gradle
// build.gradle (Project level)
plugins {
    id 'com.android.application' version '8.2.0' apply false
    id 'org.jetbrains.kotlin.android' version '1.9.20' apply false
}

// build.gradle (Module level)
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}

apply from: '../../build-config.gradle'

android {
    namespace 'com.example.app'
    compileSdk compileSdkVersion

    defaultConfig {
        applicationId "com.example.app"
        minSdk minSdkVersion
        targetSdk targetSdkVersion
        // ...
    }
}

dependencies {
    androidDependencies.each { implementation it }
    utilityDependencies.each { implementation it }
    testDependencies.each { testImplementation it }
    androidTestDependencies.each { androidTestImplementation it }
}
```

## Kompatibilnost Tabela

| Gradle | Kotlin | Android Plugin | Status |
|--------|--------|----------------|--------|
| 8.5    | 1.9.20 | 8.2.0         | ✅ Tested |
| 8.4    | 1.9.10 | 8.1.4         | ⚠️ Legacy |
| 8.3    | 1.9.0  | 8.1.0         | ❌ Deprecated |

## Kontakt

Za pitanja o build standards, kontaktiraj development tim.
