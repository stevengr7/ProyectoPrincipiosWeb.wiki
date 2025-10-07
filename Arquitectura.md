# 🧱 Arquitectura del Sistema

## 🗄️ Backend (API REST)
<img width="1133" height="764" alt="diagrama_conceptual" src="https://github.com/user-attachments/assets/f92665bc-4184-4f12-ba95-e3d0335596b4" />

El backend utilizado en el proyecto **CineWebAPP** corresponde a un servicio REST previamente desarrollado y provisto por el curso.

| Elemento | Herramienta |
|-----------|--------------|
| **Base de datos** | PostgreSQL |
| **Framework** | NestJS |
| **Lenguaje** | TypeScript |
| **Repositorio** | [MISW-4104-Web/BackArte7](https://github.com/MISW-4104-Web/BackArte7) |

**Documentación de la API:**  
- Actor  
- Director  
- Genre  
- Movie  
- Review  
- Platform  
- YouTubeTrailer  

---

## 💻 Frontend

El frontend es desarrollado con **Angular** y **TypeScript**, integrando librerías de estilo y notificaciones:

- **Bootstrap** para diseño responsivo  
- **Toastr** para notificaciones interactivas  

**Repositorio del frontend:**  
[Proyecto CineWebAPP - Frontend](https://github.com/stevengr7/ProyectoPrincipiosWeb)

---

## 🧩 Diagrama Conceptual del Sistema

El siguiente diagrama representa las entidades principales del dominio de **CineWebAPP**,  
así como sus relaciones y cardinalidades entre películas, personas, géneros, reseñas y plataformas.


![Diagrama Conceptual CineWebAPP](https://github.com/stevengr7/ProyectoPrincipiosWeb/docs/images/diagrama_conceptual.png)


---

### 📘 Descripción de las entidades

| Entidad | Descripción |
|----------|--------------|
| **Movie** | Representa una película con título, duración, país, fecha de estreno y popularidad. |
| **Person** | Clase abstracta base para actores y directores. |
| **Actor** | Especialización de `Person` que representa a los intérpretes de las películas. |
| **Director** | Especialización de `Person` que representa a los directores de las películas. |
| **Genre** | Define el género cinematográfico (comedia, drama, etc.). |
| **Review** | Contiene las reseñas asociadas a una película. |
| **Platform** | Plataforma donde está disponible la película. |
| **YouTubeTrailer** | Información sobre el tráiler en YouTube (nombre, canal, duración, URL). |

---

📘 *Última actualización: Octubre 2025*
