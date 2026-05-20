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

![Creación del archivo YML](semena6/nano-docker-compose.png)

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

```bash
docker compose up -d
```

![Ejecución Docker Compose](semena6/docker-compose-up.png)

---

![Servicios ejecutándose](semena6/docker-compose-ejecucion.png)

---

## Verificación de contenedores

```bash
docker ps
```

![Docker PS](semena6/docker-ps.png)

---

## Instalación de WordPress

```plaintext
http://localhost:8085
```

![Instalación WordPress](semena6/wordpress-instalacion.png)

---

## Dashboard de WordPress

![Dashboard](semena6/dashboard.png)

---

## Administración de la base de datos con phpMyAdmin

```plaintext
http://localhost:8086
```

Usuario: root

Contraseña: root_pass

![phpMyAdmin](semena6/phpmyadmin.png)

---

# 4. Resultados obtenidos

- Se implementó correctamente un entorno multicontenedor utilizando Docker Compose.
- Los servicios lograron comunicarse mediante la red configurada.
- Los volúmenes permitieron mantener persistencia de datos.
- WordPress y phpMyAdmin funcionaron correctamente.

---

# 5. Conclusiones

- Docker Compose facilita la administración de múltiples contenedores.
- WordPress puede integrarse correctamente con MySQL utilizando Docker.
- Los volúmenes permiten conservar la información.
- phpMyAdmin facilita la administración de bases de datos.

---

# 6. Referencias APA

Docker Inc. (2024). Docker Documentation. Recuperado de https://docs.docker.com/

Oracle Corporation. (2024). MySQL Documentation. Recuperado de https://dev.mysql.com/doc/

phpMyAdmin. (2024). phpMyAdmin Documentation. Recuperado de https://www.phpmyadmin.net/docs/

WordPress.org. (2024). WordPress Documentation. Recuperado de https://wordpress.org/documentation/
