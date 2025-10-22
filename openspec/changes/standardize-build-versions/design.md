## Context

Trenutno imamo problem sa nekonzistentnim verzijama u Android projektu što dovodi do build grešaka. Potrebna je standardizacija verzija i centralizovana build konfiguracija.

## Goals / Non-Goals

### Goals:
- Standardizovane verzije za sve build komponente
- Centralizovana build konfiguracija
- Jasna dokumentacija build procesa
- Lakše održavanje i upgrade proces

### Non-Goals:
- Automatsko ažuriranje verzija (manual kontrolisano)
- Podrška za sve moguće kombinacije verzija

## Decisions

### Decision: Standardne verzije
- **Gradle**: 8.5 (stabilna verzija sa dobrom podrškom)
- **Kotlin**: 1.9.20 (kompatibilna sa Gradle 8.5)
- **Android Gradle Plugin**: 8.2.0 (kompatibilna sa Gradle 8.5)
- **Android SDK**: compileSdk 34, targetSdk 34, minSdk 24

### Decision: Centralizovana konfiguracija
- Kreirati `build-config.gradle` fajl sa standardnim verzijama
- Koristiti `ext` properties za verzije
- Template za nove projekte

### Decision: Dependency verzije
- Material Design: 1.11.0
- AndroidX Core: 1.12.0
- Lifecycle: 2.7.0
- Activity/Fragment: najnovije stabilne verzije

## Risks / Trade-offs

### Risk: Kompatibilnost problema
- **Mitigation**: Testiranje svih kombinacija verzija pre implementacije

### Risk: Zastarele verzije
- **Mitigation**: Redovni review i ažuriranje verzija

## Migration Plan

1. **Faza 1**: Definisanje standardnih verzija
2. **Faza 2**: Kreiranje centralizovane konfiguracije
3. **Faza 3**: Ažuriranje postojećih projekata
4. **Faza 4**: Testiranje i dokumentacija

## Open Questions

- Da li koristiti Gradle Version Catalogs?
- Kako handle-ovati legacy projekte?
- Kada ažurirati verzije?
