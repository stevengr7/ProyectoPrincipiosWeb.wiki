#  Arquitectura del Sistema

##  Backend (API REST)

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

##  Frontend

El frontend será desarrollado con **Angular** y **TypeScript**, integrando librerías de estilo y notificaciones:

- **Bootstrap** para diseño responsivo  
- **Toastr** para notificaciones interactivas  

**Repositorio del frontend:**  
[Proyecto CineWebAPP - Frontend](https://github.com/stevengr7/ProyectoPrincipiosWeb)

---

##  Modelo conceptual

El sistema está basado en las siguientes entidades principales:

- **Movie**
- **Person (Actor / Director)**
- **Genre**
- **Review**
- **Platform**
- **YouTubeTrailer**
