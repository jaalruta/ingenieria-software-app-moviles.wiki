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

Con base en la experiencia pasada y teniendo en cuenta la buena experiencia de velocidad del sprint 1 y del sprint 2, con el fin de cumplir los requerimientos y ajustados a la velocidad del equipo, para el sprint 3 se desarrollarán las historias de usuario HU06, HU07 y HU08

| Identificador          | Nombre       | Descripción     | PHU | 
|------------------------|--------------|-----------------|-------------|
| [HU06](HU06) | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales  | 4 |
| [HU07](HU07) | Crear álbum | Como coleccionista quiero agregar un álbum al listado  | 3 |
| [HU08](HU08) | Comentar un álbum | Como coleccionista quiero comentar un álbum para dar a conocer mi opinión | 3 |

## Velocidad
![Velocidad](https://user-images.githubusercontent.com/98656539/205462275-32911e49-e324-4e06-8ca6-7aafd0ad9495.png)

# Apk Generado para la iteración

El APK generado podrá ser descargado en el siguiente link
[Apk iteración](https://drive.google.com/file/d/1AgBaG3xSi6NmT5EmhkxYO8fwW2lPkVfN/view?usp=share_link)

# Diseño arquitectónico

A continuación se presentan los diagramas y diseños arquitectónicos usados para el desarrollo de las historias del Sprint 2. Para estos se tuvieron en cuenta las clases "Álbumes", "Artistas", y "Coleccionistas" con sus diferentes métodos, atributos y asociaciones con componentes como la API, UI y base de datos.

## Diagrama de clases
![clases](https://user-images.githubusercontent.com/98656539/204159976-2ebde3be-efe2-4f7b-be20-0da82ba97d2c.png)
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

Los resultados de la estrategia de pruebas correspondientes a la iteración 3 podrá ser descargada del siguiente link

[Resultado estrategia](https://drive.google.com/file/d/1bKqqqI5QZ8Euk8uHx4QFxwS-Nc_IaDJq/view?usp=sharing)

# Reporte Accesibilidad

## Reporte Lint

Antes

![imagen](https://user-images.githubusercontent.com/98671337/205507169-4fed7f9d-20cc-40ac-868d-4eaa8c2aadba.png)

Despues
Se realizan las correcciones indicadas de accesibilidad de lint
![imagen](https://user-images.githubusercontent.com/98671337/205507396-85b09b65-d92b-45f1-9813-eaa89ce83c53.png)

## Reporte de aplicacion de prueba de accesibilidad

![screen1](https://user-images.githubusercontent.com/98671337/205508846-b9d28e48-cbf4-494b-ac36-463ba4893f3c.png)

Descripciones de elementos
com.miso.vinilos:id/albumMenu
El texto hablado de este elemento en el que se puede hacer clic: "Albumes" es idéntico al de otros 2 elementos.

![screen11](https://user-images.githubusercontent.com/98671337/205508862-6efee702-64f6-478c-93b4-684f5ff43cba.png)
Contraste del texto

android:id/text1
La relación de contraste del texto del elemento es 1,24. Esta cifra se basa en una estimación del color #040404 del primer plano y del color #1F1F1F del segundo plano. Te recomendamos que uses colores que aumenten la relación de contraste más de 4,50 para textos de pequeño tamaño o a 3,00 para textos de gran tamaño. Es posible que este elemento quede oculto por el contenido que aparece en pantalla. Comprueba el contraste del elemento manualmente.

Contraste del texto
android:id/text1
La relación de contraste del texto del elemento es 1,24. Esta cifra se basa en una estimación del color #040404 del primer plano y del color #1F1F1F del segundo plano. Te recomendamos que uses colores que aumenten la relación de contraste más de 4,50 para textos de pequeño tamaño o a 3,00 para textos de gran tamaño. Es posible que este elemento quede oculto por el contenido que aparece en pantalla. Comprueba el contraste del elemento manualmente.

Descripciones de elementos
com.miso.vinilos:id/empresaAlbum
El texto hablado de este elemento en el que se puede hacer clic: "Ingrese Empresa Discografica" es idéntico al de otros 1 elementos.

Se ajusta lo reportado como error de accesibilidad

![Screenshot_20221204_135307_com miso vinilos](https://user-images.githubusercontent.com/98671337/205509776-bc5d6c24-0a47-4dc6-8db0-960e009b1e33.jpg)


# Micro Optimizaciones Realizadas

AlbumCreateFragment (Se eliminan imports no usados)

Antes
![imagen](https://user-images.githubusercontent.com/98671337/205510012-db51d536-661a-4855-97a9-052428f94708.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/205510023-83d05f41-2d02-41e4-a765-460744bfeba4.png)

ColeccionistaDetailFragment (Se eliminan imports no usados)

Antes

![imagen](https://user-images.githubusercontent.com/98671337/205510047-b0a83432-e5fd-4ad2-b71c-eaac73dd0a11.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/205510066-a4b11fba-5c44-4b95-b259-b789d9b65903.png)

AlbumDetailFragment (Se eliminan imports no usados)

Antes

![imagen](https://user-images.githubusercontent.com/98671337/205510097-4bf92149-af8e-43c1-b7b9-1ae54d07ecd6.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/205510111-8797e2a6-e6c4-4e57-bf26-912f088ddc86.png)

# Perfilamiento

Dispositivo Huawei Y9 prime 2019

* Version android : 12
* RAM : 4 GB
* Procesador : Hisilicon Kirin 710F

Resultado perfilamiento


Maximo consumo de memoria : 204 MB

![imagen](https://user-images.githubusercontent.com/98671337/205511663-e7ee7393-256a-41d5-b210-479b0b0a9408.png)


Maximo consumo de cpu: 15%
![imagen](https://user-images.githubusercontent.com/98671337/205511636-999487b2-5f26-442c-9602-8202f746fd2b.png)



Consumo de energia : 

Consumo de energia bajo durante la ejecucion de la app

![imagen](https://user-images.githubusercontent.com/98671337/205511685-23534f5a-2169-412c-9f08-bb371feccc65.png)


Dispositivo 2 Xiaomi Redmi 9A

* Versión Android: 10
* RAM: 2GB
* Procesador: Mediatek Helio G25 Octa Core

Resultado perfilamiento

![RESULTADO_PERFILAMIENTO](https://user-images.githubusercontent.com/98680143/205522010-d47a11c9-49ed-420e-855b-2fa600dde147.png)

Maximo consumo de memoria : 109.7 MB

![MEMORIA](https://user-images.githubusercontent.com/98680143/205522050-2d31c72d-78e5-463a-8c00-c258bfaab70c.png)

Máximo consumo de cpu : 20%

![CPU](https://user-images.githubusercontent.com/98680143/205522080-1efc1afe-c1ec-4bad-b99f-126362c4d322.png)

Consumo de energia medio durante la ejecucion de la app:

![ENERGIA](https://user-images.githubusercontent.com/98680143/205522105-c5ecc91f-09aa-4747-bf97-07c351343868.png)






