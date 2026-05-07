# Práctica de Laboratorio: Despliegue de WordPress con Docker

## 1. Título

**Despliegue de un sistema de gestión de contenidos (WordPress) mediante orquestación básica de contenedores Docker, volúmenes de persistencia y redes aisladas.**

---

## 2. Tiempo de duración

60 minutos.

---

## 3. Fundamentos Teóricos

El despliegue de aplicaciones web modernas se basa en la containerización, una tecnología que permite empaquetar aplicaciones junto con todas sus dependencias. Docker utiliza el kernel de Linux para aislar procesos, garantizando que el software funcione de forma consistente en cualquier entorno.

En esta práctica se utilizan tres componentes fundamentales:

- **Redes Docker (Bridge Networks)**  
  Permiten la comunicación entre contenedores mediante resolución DNS interna. Esto facilita que WordPress pueda conectarse con MySQL utilizando el nombre del contenedor.
  ![alt text](<Captura de pantalla 2026-05-07 143137.png>)

- **Volúmenes Docker**  
  Los contenedores son efímeros; al eliminarse, también desaparecen sus datos internos. Los volúmenes permiten mantener la persistencia de información como bases de datos y archivos del sitio web.
![alt text](<Captura de pantalla 2026-05-07 143154.png>)
![alt text](<Captura de pantalla 2026-05-07 143116.png>)
- **Variables de entorno**  
  Son parámetros de configuración utilizados para definir credenciales, nombres de bases de datos y otros valores necesarios durante la ejecución del contenedor.

La arquitectura implementada corresponde a un modelo de tres capas:

1. Capa de presentación → WordPress  
2. Capa de administración → phpMyAdmin  
3. Capa de datos → MySQL  

---

## 4. Conocimientos Previos

Para desarrollar esta práctica se requiere conocimiento en:

- Comandos básicos de Linux (`cd`, `ls`, `mkdir`)
- Redes básicas (HTTP, puertos y DNS)
- Manejo de terminal CLI
- Arquitectura cliente-servidor

---

## 5. Objetivos

### Objetivo General

Implementar un entorno web funcional utilizando Docker y contenedores interconectados.

### Objetivos Específicos

- Implementar contenedores de WordPress y MySQL.
- Gestionar redes y volúmenes Docker.
- Administrar bases de datos mediante phpMyAdmin.
- Verificar la persistencia de datos entre contenedores.

---

## 6. Equipo Necesario

- Computador con acceso a Internet
- Navegador web actualizado
- Entorno Killercoda (Ubuntu 22.04 LTS)
- Docker Engine 20.10 o superior

---

## 7. Material de Apoyo

- Documentación oficial de Docker
- Docker Hub
- Cheat Sheet de comandos Docker CLI

---

# 8. Procedimiento

## Paso 1: Crear la red virtual Docker

Esta red permitirá la comunicación entre los contenedores.

```bash
docker network create wordpress_net
```

---

## Paso 2: Crear volúmenes persistentes

Se crearán volúmenes para almacenar la información de MySQL y WordPress.

```bash
docker volume create mysql_data
docker volume create wordpress_data
```

---

## Paso 3: Desplegar el contenedor MySQL

```bash
docker run -d \
--name mysql_db \
--network wordpress_net \
-v mysql_data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=root_password \
-e MYSQL_DATABASE=wordpress_db \
-e MYSQL_USER=wp_user \
-e MYSQL_PASSWORD=wp_password \
mysql:8.0
```

---

## Paso 4: Desplegar phpMyAdmin

```bash
docker run -d \
--name phpmyadmin \
--network wordpress_net \
-e PMA_HOST=mysql_db \
-p 8080:80 \
phpmyadmin:latest
```

---

## Paso 5: Desplegar WordPress

```bash
docker run -d \
--name wordpress_site \
--network wordpress_net \
-v wordpress_data:/var/www/html \
-e WORDPRESS_DB_HOST=mysql_db \
-e WORDPRESS_DB_USER=wp_user \
-e WORDPRESS_DB_PASSWORD=wp_password \
-e WORDPRESS_DB_NAME=wordpress_db \
-p 80:80 \
wordpress:latest
```

---

## 9. Resultados Esperados

Al finalizar la práctica:

- Los contenedores deben aparecer en estado **Running**.
- WordPress debe estar accesible desde el puerto 80.
- phpMyAdmin debe estar disponible desde el puerto 8080.
![alt text](<Captura de pantalla 2026-05-07 143452.png>)
![alt text](<Captura de pantalla 2026-05-07 144549.png>)
![alt text](<Captura de pantalla 2026-05-07 144812.png>)
![alt text](<Captura de pantalla 2026-05-07 144909.png>)
- La conexión entre WordPress y MySQL debe funcionar correctamente.

Para verificar los contenedores activos:

```bash
docker ps
```

---

## 10. Conclusiones

Docker permite desplegar aplicaciones web de forma rápida, portable y escalable mediante el uso de contenedores. La implementación de redes y volúmenes facilita la comunicación interna y la persistencia de datos, aspectos fundamentales en ambientes productivos modernos.

---

# 11. Bibliografía

Docker. (s.f.). *Docker run reference*. Docker Documentation.  
https://docs.docker.com/engine/reference/run/

Docker. (s.f.). *Networking with standalone containers*. Docker Documentation.  
https://docs.docker.com/network/network-tutorial-standalone/

Kane, S. P., & Matthias, K. (2018). *Docker: Up & Running: Shipping Reliable Containers in Production* (2da ed.). O'Reilly Media.

Mouat, A. (2015). *Using Docker: Developing and Deploying Software with Containers*. O'Reilly Media.