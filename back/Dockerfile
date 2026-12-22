# ---- Build ----
FROM eclipse-temurin:17.0.21.1_2-jdk-jammy AS build
WORKDIR /src

# Cache des dépendances Gradle
COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew \
    && (./gradlew --no-daemon dependencies > /dev/null 2>&1 || true)

COPY src ./src
RUN ./gradlew --no-daemon bootJar -x test

# ---- Runtime ----
FROM eclipse-temurin:17.0.21.1_2-jre-jammy
WORKDIR /app

RUN groupadd --system app && useradd --system --gid app --no-create-home app
COPY --from=build /src/build/libs/microcrm-0.0.1-SNAPSHOT.jar /app/microcrm.jar
USER app

EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=30s --retries=5 \
  CMD bash -c 'exec 3<>/dev/tcp/localhost/8080' || exit 1

ENTRYPOINT ["java", "-jar", "/app/microcrm.jar"]