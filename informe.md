# Practica servidor web con Docker y Nginx

## 1. Titulo
Implementación de dos servidores web con Nginx usando Docker

## 2. Tiempo de duración
60 minutos

## 3. Fundamentos

Docker es una herramienta que permite crear contenedores, los cuales son entornos aislados donde se pueden ejecutar aplicaciones sin necesidad de instalar dependencias directamente en el sistema operativo. Esto facilita la portabilidad y el despliegue de aplicaciones.

Nginx es un servidor web ligero y de alto rendimiento, ampliamente utilizado para servir páginas web. Funciona mediante el protocolo HTTP y permite mostrar contenido estático como archivos HTML.

En esta práctica se utilizan contenedores Docker para desplegar dos servidores Nginx independientes. Cada contenedor expone un puerto distinto, lo que permite acceder a cada servidor desde el navegador.

El comando docker run permite crear contenedores, mientras que docker cp permite copiar archivos entre el contenedor y el sistema anfitrión.

Esta práctica ayuda a comprender cómo funcionan los servidores web dentro de contenedores y cómo personalizar su contenido.

## 4. Conocimientos previos

- Comandos básicos de Linux
- Uso de terminal
- Navegación web
- Conceptos básicos de Docker

## 5. Objetivos a alcanzar

- Implementar contenedores con Nginx
- Manipular archivos dentro de contenedores
- Personalizar contenido web

## 6. Equipo necesario

- Computador con Ubuntu
- Docker instalado
- Navegador web

## 7. Material de apoyo

- Documentación de Docker
- Guía de la asignatura

## 8. Procedimiento

### Paso 1: Crear contenedores
Se crean dos contenedores nginx1 y nginx2.

### Paso 2: Copiar archivos
Se copia el archivo index.html desde el contenedor al sistema.

### Paso 3: Editar archivos
Se modifica el contenido HTML.

### Paso 4: Subir cambios
Se copia el archivo nuevamente al contenedor.

## 9. Resultados esperados

Se obtienen dos servidores web funcionando:

- Servidor 1: Información institucional
- Servidor 2: Información personal de Rogier Padilla

## 10. Bibliografía

- Docker Documentation. https://docs.docker.com/
- Nginx Documentation. https://nginx.org/
