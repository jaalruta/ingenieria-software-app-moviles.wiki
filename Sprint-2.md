# Inception
## Cálculo de velocidad

HISTORIA DE USUARIO BASE
| ID                                                    | HU02                                                                                          |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Titulo                                                | CONSULTAR LA INFORMACION DETALLADA DE UN ÁLBUM                                                |
| Descripción                                           | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre el |
| Puntos de Historia de Usuario asignados a la historia | 4                                                                                             |
| Sumatoria de Horas                                    | 18                                                                                            |

ACTIVIDADES HISTORIA DE USUARIO BASE
| ID | Descripción                                   | Estimación de Horas |
| -- | --------------------------------------------- | ------------------- |
| 1  | Implementar la capa ViewModel del patron MVVM | 2                   |
| 2  | Crear el componente ArtistViewModel           | 2,5                 |
| 3  | Implementar la capa Model del patron MVVM     | 2                   |
| 4  | Crear el componente ArtistData                | 2,5                 |
| 5  | Ajustar el consumo al API Rest                | 2                   |
| 6  | Implementar la estrategia de pruebas          | 4                   |
| 7  | Desplegar la solución                         | 1,5                 |
| 8  | Generar el APK                                | 1,5                 |

DETALLE VELOCIDAD SPRINT DEL EQUIPO
| Equipo                               | Ingeniería de software para app móviles                         |
| ------------------------------------ | --------------------------------------------------------------- |
| Nº Horas por Semana                  | 7,2                                                             |
| Nº Semanas                           | 2                                                               |
| Nº de Desarrolladores                | 4                                                               |
| Tareas transversales al proyecto     | Hacer el diseño arquitectonico (dos horas por semana)           2 horas |
|                                      | Hacer la la estrategia de pruebas (3 horas por semana)          3 horas |
|                                      | Reunion semanal (15 minutos por reunion , 2 reuniones x semana) 2 horas |
|                                      | retrospectiva(2 hora por reunion , 1 reunion x sprint)          2 horas |
| Total Horas Asignadas para el Sprint | 48,6                                                            |
| Velocidad del Sprint                 | 10 PHU/SPRINT                                                   |


## Historias de usuario a desarrollar

Con base en la experiencia pasada y teniendo en cuenta la buena experiencia de velocidad del sprint 1, con el fin de cumplir los requerimientos y ajustados a la velocidad del equipo, para el sprint 2 se desarrollarán las historias de usuario HU03, HU04 Y HU05

| Identificador          | Nombre       | Descripción     | PHU | 
|------------------------|--------------|-----------------|-------------|
| [HU03](HU03) | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesen  | 3 |
| [HU04](HU04) | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.  | 4 |
| [HU05](HU05) | Consultar listado de coleccionistas | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese | 3 |


# Apk Generado para la iteración

El APK generado podrá ser descargado en el siguiente link



# Diseño arquitectónico

A continuación se presentan los diagramas y diseños arquitectónicos usados para el desarrollo de las historias del Sprint 2. Para estos se tuvieron en cuenta las clases "Álbumes", "Artistas", y "Coleccionistas" con sus diferentes métodos, atributos y asociaciones con componentes como la API, UI y base de datos.

## Diagrama de clases
![clases](https://user-images.githubusercontent.com/98656539/201496435-86022a28-b7ad-4a28-9059-022ef7ccd87e.png)
## Diagrama de componentes
![componentes](https://user-images.githubusercontent.com/98656539/201496442-fcfbcc5c-769e-4250-81db-128e018b600a.png)
## Diagrama de paquetes
![Paquetes](https://user-images.githubusercontent.com/98656539/200142778-7079024a-5424-44fe-b681-c6c201710f57.png)
## Diagrama de contexto
![diagrama de contexto](https://user-images.githubusercontent.com/98671337/198906493-f86e6319-40ef-4c96-be7b-f202f947a3f8.jpg)
## Diagrama de arquitectura
![Diagrama arquitectura](https://user-images.githubusercontent.com/98671337/198906504-46de6744-4465-4852-9e17-960f3024ba46.jpg)

# Estrategia de pruebas

La estrategia de pruebas podrá ser descargada del siguiente link

[Estrategia de pruebas](https://docs.google.com/document/d/1JPWsYtaiAu_7lqoWx0BvUn3ZYZeRoUUz/edit?usp=share_link&ouid=117230139036233446434&rtpof=true&sd=true)

# Resultados estrategia de pruebas

Los resultados de la estrategia de pruebas correspondientes a la iteración 2 podrá ser descargada del siguiente link


# Micro Optimizaciones realizadas


