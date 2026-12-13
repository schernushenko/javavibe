post: localhost:8080/api/load-test

просмотр логов
kubectl logs -f deployment/java-vibe-app

token k8s
kubectl -n kubernetes-dashboard create token admin-user

run dashboard in gitbush
kubectl proxy


Теперь Dashboard доступен по адресу: http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/

Шаг 1: Пересобрать Docker-образ
docker build -t java-vibe-app:local .

Шаг 2: Загрузить образ в kind
kind load docker-image java-vibe-app:local --name javavibe

Шаг 3: Перезапустить поды в Kubernetes
kubectl rollout restart deployment/java-vibe-app


* сборка внутри докер
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests   # <-- Сборка внутри Docker

FROM eclipse-temurin:17-jre
COPY --from=build /app/target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]

* сборка без докер

FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests   # <-- Сборка внутри Docker

FROM eclipse-temurin:17-jre
COPY --from=build /app/target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]