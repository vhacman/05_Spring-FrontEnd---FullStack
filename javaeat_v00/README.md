<div align="center">

# JavaEat v00 — Food Delivery (bozza iniziale)

**Java 21 | Spring Boot | MySQL**

</div>

Bozza iniziale della piattaforma food delivery JavaEat. Contiene la struttura di base delle entita e dei repository prima del refactoring e dell'introduzione del DTO Pattern.

## Funzionalita

- Struttura iniziale delle entita JPA (ristoranti, ordini, rider)
- Repository base con Spring Data JPA
- Prima implementazione delle REST API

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
  (qui)          (originale)   (DTO Pattern)    (M:N · analytics)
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
