# Guía de Arquetipos Maven - Proyecto MediFlow

Este documento sirve como guía técnica para que cualquier desarrollador del equipo de MediFlow pueda generar nuevos microservicios estandarizados utilizando los arquetipos Maven base del proyecto.

## 1. Arquetipo Base Utilizado
Para asegurar la coherencia en la estructura de paquetes y la gestión de dependencias en toda la arquitectura, el sistema utiliza como base el arquetipo estándar `maven-archetype-quickstart` integrado con **Spring Boot**.

## 2. Instrucciones para generar un nuevo Microservicio

Si el equipo necesita crear un nuevo componente (por ejemplo, un `servicio-farmacia`), debe seguir estos pasos en su terminal:

### Paso 1: Generar la estructura base
Ejecutar el siguiente comando Maven para instanciar el arquetipo. Asegúrese de cambiar el `artifactId` por el nombre del nuevo servicio:

```bash
mvn archetype:generate \
  -DgroupId=com.mediflow.farmacia \
  -DartifactId=servicio-farmacia \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false

Cuando se cree el springboot colocar esto en el pom

<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.x.x</version>
</parent>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>

Cree el archivo src/main/resources/application.properties y defina el puerto y nombre de la aplicación:

Properties
server.port=8083
spring.application.name=servicio-farmacia

comandos la final mvn clean install
mvn spring-boot:run