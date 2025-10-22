## Why

Trenutno imamo problem sa nekonzistentnim verzijama Gradle, Kotlin i Android plugin-a što dovodi do build grešaka i konflikata. Svaki put kada pokušavamo da rešimo greške, verzije se mešaju i stvaraju nove probleme. Potrebna je standardizacija verzija i build konfiguracije.

## What Changes

- **BREAKING**: Standardizovane verzije za sve build komponente
- Definisanje centralizovane build konfiguracije
- Kreiranje template-a za nove projekte
- Dokumentovanje build procesa i verzija

## Impact

- Affected specs: build-config (nova specifikacija)
- Affected code: build.gradle fajlovi, gradle-wrapper.properties
- Benefits: Konzistentni build proces, lakše održavanje, manje grešaka
