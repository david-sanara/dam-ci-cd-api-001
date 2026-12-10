# Java & Maven CI exercise

**David Sánchez (David Sanara)** · Historical DAM coursework / Ejercicio académico de DAM.

A minimal Java 17 console application used to practise a Maven build and continuous integration with GitHub Actions. Despite the historical repository name, this project does not implement a REST API, Spring Boot or production deployment.

## Technology

- Java 17
- Maven Wrapper
- GitHub Actions: checkout, Temurin JDK 17, Maven build/test lifecycle

## Run locally

```sh
./mvnw -B clean package
java -cp target/classes com.dam.cicd.Main
```

The workflow invokes `./mvnw -B clean test` on pushes and pull requests to main. There are currently no application test classes. The current workflow/build has not been independently verified in this documentation review.

Preserved as a learning milestone rather than a representation of current backend experience.

[Professional portfolio / Portfolio profesional](https://david-sanara.web.app/)
