<div align="center">

# JavaEat — Food Delivery (versione originale)

**Java 21 | Spring Boot | MySQL**

</div>

Versione originale della piattaforma food delivery. Gestisce ordini, rider e ristoranti tramite REST API Spring Boot. E il punto di partenza della serie JavaEat, poi evoluta in v01 e v02.

## Funzionalita

- Gestione ristoranti e menu
- Gestione rider e ordini di consegna
- REST API per operazioni CRUD
- Logica di base per assegnazione ordini

## Stack

| Tecnologia | Ruolo |
|------------|-------|
| Java 21 | Linguaggio |
| Spring Boot | Framework principale |
| Spring Data JPA | Persistenza dati (Hibernate) |
| MySQL | Database relazionale |
| Maven | Build automation |

## Progressione JavaEat

```
javaeat_v00  ──►  javaeat  ──►  javaeat_v01  ──►  javaeat_v02
 (bozza)        (qui)          (DTO Pattern)    (M:N · analytics)
```

## Nota — Solo artifact Maven

Questa cartella contiene l'output di compilazione (`target/`).
Per le versioni successive con sorgente completo vedere:
- [`javaeat_v01/`](../javaeat_v01/) — DTO Pattern manuale
- [`javaeat_v02/`](../javaeat_v02/) — relazioni M:N e analytics

---

<div align="center">

**Hacman Viorica Gabriela** | Generation Italy — Java Full Stack Developer

[Torna a Spring & FrontEnd](../README.md)

</div>
