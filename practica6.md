# Práctica Semana 6
# Implementación de WordPress con MySQL y phpMyAdmin usando Docker Compose

---

# 1. Objetivo

Implementar un entorno multicontenedor utilizando Docker Compose mediante un archivo YML, configurando los servicios de WordPress, MySQL y phpMyAdmin, además de redes y volúmenes para garantizar la comunicación y persistencia de datos.

---

# 2. Fundamentación Teórica

## Docker

Docker es una plataforma de virtualización basada en contenedores que permite desarrollar, ejecutar y administrar aplicaciones de forma aislada. Facilita la implementación de aplicaciones mediante imágenes y contenedores, optimizando el uso de recursos del sistema.

## Docker Compose

Docker Compose es una herramienta que permite definir y administrar aplicaciones multicontenedor utilizando archivos YAML. Gracias a Docker Compose es posible ejecutar varios servicios con un solo comando.

## WordPress

WordPress es un sistema de gestión de contenidos (CMS) utilizado para la creación de sitios web y blogs. Se caracteriza por su facilidad de uso y compatibilidad con diferentes bases de datos.

## MySQL

MySQL es un sistema de gestión de bases de datos relacional ampliamente utilizado en aplicaciones web para almacenar información de manera estructurada y segura.

## phpMyAdmin

phpMyAdmin es una herramienta web desarrollada en PHP que permite administrar bases de datos MySQL mediante una interfaz gráfica amigable.

---

# 3. Desarrollo de la práctica

## Creación del archivo docker-compose.yml

Se creó un archivo denominado `docker-compose.yml` que contiene la configuración de los servicios de WordPress, MySQL y phpMyAdmin, además de la definición de redes y volúmenes.

Para crear el archivo de configuración se utilizó el editor nano desde la terminal de Ubuntu mediante el siguiente comando:

```bash
nano docker-compose.yml
```

![Creación del archivo YML](semana6/nano-docker-compose.png)

---

El archivo `docker-compose.yml` utilizado en la práctica fue el siguiente:

```yml
version: '3.9'

services:

  wordpress:
    image: wordpress:latest
    container_name: wordpress_practica
    restart: always

    ports:
      - "8085:80"

    environment:
      WORDPRESS_DB_HOST: mysql_practica
      WORDPRESS_DB_USER: wordpress_user
      WORDPRESS_DB_PASSWORD: wordpress_pass
      WORDPRESS_DB_NAME: wordpress_db

    volumes:
      - wordpress_data:/var/www/html

    networks:
      - wordpress_network

    depends_on:
      - mysql

  mysql:
    image: mysql:5.7
    container_name: mysql_practica
    restart: always

    environment:
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: wordpress_user
      MYSQL_PASSWORD: wordpress_pass
      MYSQL_ROOT_PASSWORD: root_pass

    volumes:
      - mysql_data:/var/lib/mysql

    networks:
      - wordpress_network

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin_practica
    restart: always

    ports:
      - "8086:80"

    environment:
      PMA_HOST: mysql_practica
      MYSQL_ROOT_PASSWORD: root_pass

    networks:
      - wordpress_network

    depends_on:
      - mysql

volumes:
  wordpress_data:
  mysql_data:

networks:
  wordpress_network:
```

---

## Ejecución de Docker Compose

Una vez creado el archivo `docker-compose.yml`, se ejecutó el siguiente comando para iniciar los servicios definidos en Docker Compose:

```bash
docker compose up -d
```

La opción `-d` permite ejecutar los contenedores en segundo plano.

![Ejecución Docker Compose](semana6/docker-compose-up.png)

---

Posteriormente se verificó la correcta creación y ejecución de los contenedores correspondientes a WordPress, MySQL y phpMyAdmin.

![Servicios ejecutándose](semana6/docker-compose-ejecucion.png)

---

## Verificación de contenedores

Para comprobar que los contenedores se encontraban funcionando correctamente se utilizó el siguiente comando:

```bash
docker ps
```

Este comando permite visualizar los contenedores activos, sus puertos y estado de funcionamiento.

![Docker PS](semana6/docker-ps.png)

---

## Instalación de WordPress

Posteriormente se accedió desde el navegador a la siguiente dirección:

http://localhost:8085

En esta sección se configuró el sitio web mediante el ingreso del título del sitio, usuario administrador, contraseña y correo electrónico.

![Instalación WordPress](semana6/wordpress-instalacion.png)

---

## Dashboard de WordPress

Una vez finalizada la instalación se accedió correctamente al panel de administración de WordPress, desde donde se pueden administrar páginas, usuarios y configuraciones del sitio.

![Dashboard](semana6/dashboard.png)

---

## Administración de la base de datos con phpMyAdmin

Para administrar la base de datos se utilizó phpMyAdmin accediendo a la siguiente dirección:

http://localhost:8086

Credenciales utilizadas:

- Usuario: root
- Contraseña: root_pass

Desde phpMyAdmin se verificó la creación de la base de datos correspondiente a WordPress.

![phpMyAdmin](semana6/phpmyadmin.png)

---

# 4. Resultados obtenidos

- Se implementó correctamente un entorno multicontenedor utilizando Docker Compose.
- Los servicios de WordPress, MySQL y phpMyAdmin lograron comunicarse mediante la red configurada.
- Los volúmenes permitieron mantener la persistencia de los datos almacenados.
- Se verificó el correcto funcionamiento del sitio WordPress y la administración de la base de datos desde phpMyAdmin.
- Los contenedores pudieron ejecutarse simultáneamente sin conflictos de puertos.

---

# 5. Conclusiones

- Docker Compose facilita la implementación y administración de aplicaciones multicontenedor.
- La utilización de redes en Docker permite la comunicación entre servicios de manera eficiente.
- Los volúmenes son fundamentales para conservar la información incluso si los contenedores son eliminados.
- WordPress y MySQL pueden integrarse correctamente dentro de un entorno Dockerizado.
- phpMyAdmin simplifica la administración de bases de datos mediante una interfaz gráfica accesible.

---

# 6. Referencias APA

Docker Inc. (2024). *Docker Documentation*. Recuperado de https://docs.docker.com/

Oracle Corporation. (2024). *MySQL Documentation*. Recuperado de https://dev.mysql.com/doc/

phpMyAdmin. (2024). *phpMyAdmin Documentation*. Recuperado de https://www.phpmyadmin.net/docs/

WordPress.org. (2024). *WordPress Documentation*. Recuperado de https://wordpress.org/documentation/
