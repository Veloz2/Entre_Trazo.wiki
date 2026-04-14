# Instalación y configuración

## Requisitos
- Java 21
- Maven 3.9+
- MySQL 8.0
- Git 2.x+

## Pasos
1. Clonar el repositorio
- git clone https://github.com/Veloz2/Entre_Trazo.git

2. Crear la base de datos
- mysql -u root -p < docs/schema.sql

3. Configurar variables de entorno
- DB_URL=jdbc:mysql://localhost:3306/entretrazo
- DB_USER=root
- DB_PASSWORD=password

4. Ejecutar el proyecto
./mvnw spring-boot:run