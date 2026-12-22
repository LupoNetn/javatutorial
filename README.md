# javatutorial

Java learning exercises — small console programs practising input, loops, conditionals, and classes, plus a freshly generated Spring Boot scaffold.

## Overview

This is a practice repository, not a single application. Each folder is an independent exercise written while learning Java fundamentals, ending with a generated Spring Boot project that has no custom code yet.

## Exercises

| Folder | What it does | Concepts practised |
|---|---|---|
| `001_javatut/` | Reads a number, prints FizzBuzz-style output, then a counting loop | `Scanner` input, modulo conditionals, `while` loops |
| `project001/` | Number-guessing game: guess 1–100 with too-low/too-high hints and an attempt counter | `Random`, loops, conditionals, console input |
| `project002/` | Prints each name in a string array | Arrays, `for` loops |
| `project003/` | Console banking menu — create an account (name, currency, 4-digit BVN), list all accounts, exit | Classes/objects, constructors, static collections, menu loops |
| `creatorStore/creatorstore/` | Generated Spring Boot app (web MVC + JPA + PostgreSQL + OpenAPI deps) with only the default application class and context-load test | Spring Boot project setup with Maven |

In `project003`, `BankAccount` generates an account number from the BVN and tracks all accounts in a static list. The menu shows "Check Balance" and "Deposit Money" options, but those branches are not implemented yet, and `sendCash` is an empty method — the exercise currently covers account creation and listing.

```mermaid
flowchart LR
    A[001_javatut<br/>FizzBuzz + loops] --> B[project001<br/>guessing game]
    B --> C[project002<br/>arrays]
    C --> D[project003<br/>BankAccount class + menu]
    D --> E[creatorStore<br/>Spring Boot scaffold]
```

## Running the exercises

Each console exercise is a standalone `Main` class:

```bash
cd project001
javac Main.java
java Main
```

`project003` needs both files compiled together:

```bash
cd project003
javac Main.java BankAccount.java
java Main
```

The Spring Boot scaffold (Java 17, Maven wrapper included) runs with:

```bash
cd creatorStore/creatorstore
./mvnw spring-boot:run
```

Note it declares JPA/PostgreSQL dependencies but has no datasource configuration in `application.properties` yet, so it is a starting scaffold rather than a working store.

## What was practised

- Console input/output with `Scanner`
- Conditionals, `while`/`for` loops, arrays, and `Random`
- Classes, constructors, encapsulation (`private` balance/account number), and static state
- Generating a Spring Boot + Maven project and reading its `pom.xml`

## Status

Learning code, kept as-is (including compiled `.class` files). No tests beyond the generated Spring Boot context-load test.
