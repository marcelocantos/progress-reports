# [marcelocantos/jago](https://github.com/marcelocantos/jago)

jago is a Spring Boot to Go transpiler: it converts Spring's abstractions onto a Go runtime rather than translating the framework, and holds converted operations to an oracle that replays recorded JVM behaviour.

## The journey

jago began in the week ending 13 December 2026, going from research notes to a working transpiler in four days: a Java front end, a Go runtime for Spring's configuration, web, JSON, JDBC, transactions and security, a Java-faithful `rt/java`, and an oracle that compares converted code with the JVM over a PostgreSQL wire proxy. Its first oracle verdict on converted PetClinic code was FAIL, with 4 of 17 cases passing.

In its second week it shipped ten releases, v0.1.0 through v0.10.0. The twelve PetClinic REST operations were converted, `rt/view` rendered all 12 PetClinic templates, and `rt/form` bound and validated PetClinic's forms as Spring does. Conversion widened to Temporal clients, activity workers and workflow workers whose histories match the JVM's, and to spring-kafka listeners. Oracle verdicts were tightened so that a PASS needs positive evidence, and the PetClinic seeds run caught 140 of 140 seeded faults.

## Highlights

- **From research to a first oracle verdict in four days** — a javac front end, Spring runtime packages in Go, a Java-faithful runtime and an oracle comparing against the JVM. ([12-07](../../reports/weekly-report-2026-12-13.md))
- **Ten releases, v0.1.0–v0.10.0** — assessment verdicts require positive evidence, and reads resolve against Hibernate 6.6 and Spring Data JPA 3.5. ([12-14](../../reports/weekly-report-2026-12-20.md))
- **PetClinic views and forms** — all 12 templates rendered, 24 seeded faults committed as tests, and forms bound and validated as Spring does. ([12-14](../../reports/weekly-report-2026-12-20.md))
- **Temporal and Kafka workers** — Go Temporal clients, activity workers and workflow workers whose histories match the JVM's, and a spring-kafka listener that matches the JVM. ([12-14](../../reports/weekly-report-2026-12-20.md))

## Standouts

- **Convert the seam, not the framework** — Spring's abstractions are mapped onto a Go runtime while application code is translated faithfully.
- **Record the JVM, then replay it** — an oracle replays recorded JVM behaviour, and a Go Temporal workflow worker replays the JVM's history.
- **Seal a pass only on positive evidence** — an oracle case is sealed as PASS only when positive evidence supports it.

## Metrics

| Metric | Value |
|--------|-------|
| Weeks active | 2 |
| Commits | 993 |
| Human attention | ~16–26 h |
| Traditional equivalent | ~7.7–12.0 months |
| Multiplier | ~51–132× |

## Weekly reports

[12-07](../../reports/weekly-report-2026-12-13.md), [12-14](../../reports/weekly-report-2026-12-20.md)
