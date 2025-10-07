# 🎬 Enunciado del Proyecto CineWebAPP

Este proyecto corresponde al trabajo práctico del curso **Conceptos básicos de ingeniería de software para la web**.  
Los estudiantes desarrollarán una aplicación web que integre un **frontend (Angular)** con un **backend REST (NestJS + PostgreSQL)**, bajo un esquema colaborativo en equipo.

---

## 🧾 Descripción general

Un grupo de cinéfilos desea desarrollar una aplicación web que permita a los amantes del séptimo arte explorar las principales producciones cinematográficas.

La vista principal de la aplicación mostrará un listado de películas organizadas por popularidad.  
De cada película se mostrará la siguiente información:

- Título  
- Póster  
- Género  
- Duración  
- Director  
- País  
- Protagonistas  
- Fecha de estreno  
- Enlace al tráiler en YouTube  

---

## 👨‍🎬 Información adicional

- Se deberá mencionar, si es el caso, en cuáles plataformas está disponible para ser vista.  
- De los **directores y actores** se podrá consultar:  
  - Nombre  
  - Fotografía  
  - Nacionalidad  
  - Fecha de nacimiento  
  - Breve biografía  
- Al hacer clic sobre la fotografía, se deben desplegar las películas que ha dirigido o en las que ha actuado.

---

## ⭐ Reseñas de las películas

Cada película podrá tener múltiples reseñas, que incluirán:
- Texto (máximo 1000 caracteres)  
- Clasificación en estrellas (de 1 a 5)  
- Nombre del autor de la reseña  

---

## 📐 Modelo conceptual

El modelo base del sistema está compuesto por las siguientes entidades:

| Concepto | Descripción |
|-----------|--------------|
| **Movie** | Película |
| **Person** | Clase abstracta para representar información de una persona |
| **Actor** | Especialización de la clase Persona para un actor |
| **Director** | Especialización de la clase Persona para un director |
| **Genre** | Género de la película |
| **Review** | Reseña asociada a una película |
| **Platform** | Plataforma donde está disponible |
| **YouTubeTrailer** | Tráiler de la película en YouTube |

---

📘 *Referencia:*  
Backend del curso disponible en [MISW-4104-Web/BackArte7](https://github.com/MISW-4104-Web/BackArte7)
