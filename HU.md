#  Historias de Usuario

##  Descripción general
Durante la sesión de planeación del equipo **UniandinosCinéfilos**, se discutió el alcance de las historias y se realizó la **distribución equilibrada de responsabilidades**. Cada miembro asumió la documentación detallada y la revisión de historias distintas.

---

##  Iteración 1 

| ID  | Nombre                                                     | Resumen                                                                                                   | Detalla         | Revisa          |
|-----|------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-----------------|-----------------|
| HU01| Consultar el listado de actores                           | Listar actores con búsqueda/orden y acceso al detalle.                                                   | **Carlos Ortiz**| **Steven Garzón** |
| HU02| Consultar la información detallada de un actor            | Ver ficha de actor: foto, nacionalidad, nacimiento, biografía y filmografía.                             | **Steven Garzón**| **Andrés Rey**   |
| HU03| Consultar el listado de directores                        | Listar directores con filtro/orden y enlace a detalle.                                                   | **Andrés Rey**  | **Carlos Ortiz** |
| HU04| Consultar la información detallada de un director         | Ver ficha de director con bio y películas dirigidas.                                                     | **Carlos Ortiz**| **Andrés Rey**   |
| HU05| Consultar listado de géneros                              | Mostrar géneros disponibles y permitir filtrar navegación por género.                                    | **Steven Garzón**| **Carlos Ortiz** |
| HU06| Consultar la información detallada de un género           | Ver detalle del género con listado/contador de películas asociadas.                                      | **Andrés Rey**  | **Steven Garzón**|
| HU07| Consultar el listado de películas                         | Listar películas por popularidad con póster, título y género.                                            | **Carlos Ortiz**| **Steven Garzón**|
| HU08| Consultar la información detallada de una película        | Ver ficha: título, póster, duración, director, país, reparto, estreno y enlace a tráiler.               | **Steven Garzón**| **Andrés Rey**   |
| HU09| Consultar el listado de plataformas                       | Listar plataformas disponibles donde hay películas.                                                       | **Andrés Rey**  | **Carlos Ortiz** |
| HU10| Consultar la información detallada de una plataforma      | Ver detalle de plataforma con películas disponibles en ella.                                             | **Carlos Ortiz**| **Andrés Rey**   |

> Se repartieron las historias de consulta alternando dominios (actores, directores, géneros, películas y plataformas) para balancear la complejidad.

---

##  Iteración 2 

| ID  | Nombre                                     | Resumen                                                                                      | Detalla           | Revisa            |
|-----|--------------------------------------------|----------------------------------------------------------------------------------------------|-------------------|-------------------|
| HU11| Crear un actor                              | Formulario para crear actor (nombre, foto, nacionalidad, nacimiento, bio) con validaciones. | **Steven Garzón** | **Carlos Ortiz**  |
| HU12| Crear un director                           | Crear director con campos y validaciones equivalentes a actor.                               | **Andrés Rey**    | **Steven Garzón** |
| HU13| Crear un género                             | Crear género (tipo) evitando duplicados.                                                     | **Carlos Ortiz**  | **Andrés Rey**    |
| HU14| Crear una película                          | Crear película (título, póster, duración, país, estreno, popularidad, género, director).
