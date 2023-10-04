# RSS Reader using Spring Boot 2.x and jOOQ

This repo is an exercise in creating a non-trivial GraalVM image. It is intended as a model implementation of a microservice with very short startup times.

## Application Requirements

The application is a simple RSS reader. It must

- accept a list of RSS feeds via an OPML document (and/or simple web interface)
- periodically scan those feeds and record any new entries
- provide a way to retrieve the results (TBD)
 
## Software Choices

**Spring Boot 2.x**. I know that Spring Boot 3.x adds native support ('spring-native') but I'm limiting myself to Spring Boot 2.x since it's still widely used.

**jOOQ**. jOOQ is a popular alternative to JPA, and due to its design it can quietly optimize queries and even implement missing functionality (e.g., merges), so I wanted to play with it a bit.

**ROME**. This is a standard RSS library. I'm only concerned about the RSS reader.

## OS Choices

My dev platform is Ubuntu 22.04 (LTS). This is significant since the most recent versions of 'quarkus' require a newer version of maven.
