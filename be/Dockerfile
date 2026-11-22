FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn -B -DskipTests package \
    && cp target/roms-api-0.0.1-SNAPSHOT.jar /app/app.jar

FROM eclipse-temurin:21-jre

WORKDIR /app

ENV SPRING_PROFILES_ACTIVE=prod

RUN useradd --system --uid 10001 appuser
COPY --from=build --chown=appuser:appuser /app/app.jar ./app.jar

USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
