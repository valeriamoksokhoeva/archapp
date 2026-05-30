FROM bellsoft/liberica-openjre-alpine:17
VOLUME /tmp
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} notification-service.jar
ENTRYPOINT ["java","-jar","/notification-service.jar"]