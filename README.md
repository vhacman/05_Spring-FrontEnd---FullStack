<div align="center">

# 05 — Spring Boot & FrontEnd · FullStack

**Generation Italy — Java Full Stack Developer**

</div>

Raccolta dei progetti Spring Boot sviluppati durante il corso. La cartella include sia progetti con sorgente completo sia versioni con i soli artifact Maven (`target/`); in quest'ultimo caso il codice sorgente si trova nella cartella [`05_SpringBoot-Backend/`](../05_SpringBoot-Backend/).

---

## Progetti

| Progetto | Descrizione | Sorgente | Stack |
|----------|-------------|----------|-------|
| [Dinner](./Dinner/) | Gestionale ordinazioni ristorante | `target/` → [Backend](../05_SpringBoot-Backend/Dinner/) | Java 21 · Spring Boot · Thymeleaf · MySQL |
| [Emergency](./Emergency/) | Pronto soccorso ospedaliero | `target/` → [Backend](../05_SpringBoot-Backend/Emergency/) | Java 21 · Spring Boot · Thymeleaf · MySQL |
| [GenSchool](./GenSchool/) | Gestionale lezioni scolastiche | `target/` → [Backend](../05_SpringBoot-Backend/GenSchool/) | Java 21 · Spring Boot · MySQL |
| [hotelboolking](./hotelboolking/) | Prenotazioni alberghiere | `target/` → [Backend](../05_SpringBoot-Backend/hotelboolking/) | Java 21 · Spring Boot · Thymeleaf · MySQL |
| [pcconfigurator](./pcconfigurator/) | Configuratore PC personalizzati | `target/` → [Backend](../05_SpringBoot-Backend/pcconfigurator/) | Java 21 · Spring Boot · MySQL |
| [product](./product/) | Catalogo prodotti con recensioni | `target/` → [Backend](../05_SpringBoot-Backend/product/) | Java 21 · Spring Boot · Validation · MySQL |
| [sanction](./sanction/) | Gestione sanzioni amministrative | `target/` → [Backend](../05_SpringBoot-Backend/sanction/) | Java 21 · Spring Boot · DTO Pattern · MySQL |
| [Ticket](./Ticket/) | Sistema di ticket/segnalazioni | `target/` → [Backend](../05_SpringBoot-Backend/Ticket/) | Java 21 · Spring Boot · Thymeleaf · MySQL |
| [vault](./vault/) | Membership Vault-Tec (tema Fallout) | `target/` → [Backend](../05_SpringBoot-Backend/vault/) | Java 21 · Spring Boot · MySQL |
| [webclinic](./webclinic/) | Gestionale clinica medica | `target/` → [Backend](../05_SpringBoot-Backend/webclinic/) | Java 21 · Spring Boot · MySQL |
| [javaeat\_v00](./javaeat_v00/) | JavaEat — bozza iniziale | `target/` | Java 21 · Spring Boot · MySQL |
| [javaeat](./javaeat/) | JavaEat — versione originale | `target/` | Java 21 · Spring Boot · MySQL |
| [javaeat\_v01](./javaeat_v01/) | JavaEat — DTO Pattern manuale | Sorgente completo | Spring Boot 4.0.2 · DTO · MySQL |
| [javaeat\_v02](./javaeat_v02/) | JavaEat — relazioni M:N e analytics | Sorgente completo | Spring Boot 4.0.2 · JPA · MySQL |
| [fooddelivery](./fooddelivery/) | Food delivery con MapStruct | Sorgente completo | Spring Boot 4.0.2 · MapStruct · MySQL |

---

## Progressione JavaEat

La serie `javaeat` documenta l'evoluzione incrementale del progetto durante il corso:

```
javaeat_v00  ──►  javaeat  ──►  javaeat_v01  ──►  javaeat_v02
 (bozza)        (originale)    (DTO Pattern)    (M:N · analytics)
```

| Versione | Novità introdotta |
|----------|-------------------|
| `javaeat_v00` | Struttura base entità e repository |
| `javaeat` | REST API funzionante, logica di business |
| `javaeat_v01` | DTO Pattern con mapper manuali, validazioni avanzate |
| `javaeat_v02` | Relazioni Many-to-Many, entità Dish, endpoint analytics, Rider stateful |

---

## Concetti sviluppati

| Concetto | Progetti di riferimento |
|----------|------------------------|
| REST API con Spring Boot | Tutti i progetti |
| Spring Data JPA / Hibernate | Tutti i progetti |
| Thymeleaf (frontend server-side) | Dinner · Emergency · HotelBooking · Ticket |
| DTO Pattern (mapper manuali) | javaeat\_v01 · javaeat\_v02 · sanction |
| MapStruct (mapping automatico) | fooddelivery · javaeat\_v02 |
| Bean Validation (`@Valid`) | product |
| Relazioni Many-to-Many | javaeat\_v02 |
| Endpoint di analytics / conteggio | javaeat\_v02 |
| Rider stateful (posizione, disponibilità) | javaeat\_v02 · fooddelivery |

---

## Note

- I progetti con **sorgente completo** (`javaeat_v01`, `javaeat_v02`, `fooddelivery`) possono essere avviati direttamente con `mvn spring-boot:run`.
- I progetti con **solo `target/`** contengono l'output di compilazione Maven; per il codice sorgente fare riferimento a [`05_SpringBoot-Backend/`](../05_SpringBoot-Backend/).

---

<div align="center">

**Hacman Viorica Gabriela** | Generation Italy — Java Full Stack Developer

</div>
