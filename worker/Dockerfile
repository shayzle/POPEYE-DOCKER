
# build it

FROM maven:3.9.6-eclipse-temurin-21-alpine AS builder
    # etre nommée builder

WORKDIR /app

COPY pom.xml .

RUN mvn dependency:resolve
    # run mvn depedency:resolve from the directory containing pom.xml

COPY src ./src

RUN mvn package
    # then mvn package from the directory containing the "src" file



# runtime here

FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

COPY --from=builder /app/target/worker-jar-with-dependencies.jar .

CMD ["java", "-jar", "worker-jar-with-dependencies.jar"]