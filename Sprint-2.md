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

[Vinilos](https://drive.google.com/file/d/1gWsh71NCoMWBONG3Nb5uyNh0q5uElGiF/view?usp=share_link)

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

[Resultado estrategia](https://drive.google.com/file/d/1Ku-X8kmpuwQNyGqFuVdVck8C281RNaCE/view?usp=sharing)

# Micro Optimizaciones realizadas

##  Eliminar los recursos no utilizados

* Network - NetworkServiceAdapter

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201528594-4685f6f3-706a-491c-8504-534469c22669.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201528619-4c05bbed-f947-4e11-a6ee-eb6e4fd7e3be.png)

* Repositories- AlbumDetailRepository

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529333-c77f3bbc-ef8c-4c40-a58c-704047deb48e.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529344-1a7e88d7-9af7-4699-ac1d-39287963bde7.png)

* Repositories- AlbumRepository

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529376-227b5806-771c-472d-9e15-cdbea397c505.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529396-dbbe3a3b-37c0-4d5f-9276-b4e8721a5be4.png)

* Repositories- ArtistaDetailRepository

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529420-5fe6a03a-3653-4bf1-8c84-3960b453a1f0.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529437-65371bb0-0858-4868-9421-8b2deaa566f2.png)

* Repositories- ArtistaRepository

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529460-5444b74e-7af6-4922-9c7a-4ce319d0944b.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529473-44a099f8-df5c-4252-9881-cb82a23cbe88.png)


* Repositories- ColeccionistaRepository

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529489-7923ee7c-9854-48e4-939c-30354df6e30e.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529510-fa6e8c4b-bf4d-437e-82e1-5c3f8f08a2cd.png)

* Ui- adapters - AlbumsAdapter

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529567-fc0ca3bc-dcac-4881-a109-275f4d6577fc.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529575-e8dfb1af-edd9-486a-9fe3-53b5255c1f7c.png)

* Ui- adapters - ArtistaAdapter

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529599-f7963897-45c1-4316-8dd1-6de68fed6fd9.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529610-fd945df2-1f74-46d0-a5ee-a5a5c3d10dce.png)

* Ui- adapters - ArtistaDetailAdapter

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529641-3585e462-bd7b-4de9-9035-032472a020d9.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529653-505b783f-831e-44c8-9b8e-d8e35b98993a.png)


* Ui- adapters - ColeccionistaAdapter

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529679-7af5295b-23cb-44e4-a379-7b295d7e3a70.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529704-a7178af6-fd5d-48e5-ad5d-460b635054fa.png)

* Ui - ArtistaDetailFragment

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529764-5e03e1bd-4bbb-4933-8fde-127a94399b7c.png)

Depues

![imagen](https://user-images.githubusercontent.com/98671337/201529778-2fb27679-af55-4840-a224-02a5e5b33995.png)

* Ui - ArtistaFragment

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529808-355a04d0-2d02-464b-93e3-fc938341a046.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529822-7b5e7b6e-d959-41a0-82a1-634178bcbc33.png)

* Viewmodels- ArtistaDetailViewModel

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201529894-b9b99c31-5459-4e6e-be61-9583eb1173af.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201529916-7ff34cab-543a-4a0d-a6ce-e28294b02875.png)

##  Modificación variables en for

* Network - NetworkServiceAdapter

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201530120-728a85a8-8cb1-4f25-8410-e572971c3a7e.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201530166-d49e3c90-7a7d-439f-8f71-e1b528a5208f.png)

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201530266-b09b0714-c9a8-4059-ba82-95cbe559eecd.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201530363-aed12578-55f8-4b00-b6dd-d243073e0b7c.png)

Antes

![imagen](https://user-images.githubusercontent.com/98671337/201530382-9589cd26-2097-4afc-995d-e075e78e0875.png)

Despues

![imagen](https://user-images.githubusercontent.com/98671337/201530409-063bf394-ecb0-43cb-a602-c18c6f4aa1bd.png)

# Perfilamiento

Dispositivo 1 Huawei Y9 prime 2019

* Version android : 12
* RAM : 4 GB
* Procesador : Hisilicon Kirin 710F

Resultado perfilamiento

![imagen](https://user-images.githubusercontent.com/98671337/201532898-3a39844d-ff13-4361-a84d-a93d118e0e36.png)

Maximo consumo de memoria : 197 MB

![imagen](https://user-images.githubusercontent.com/98671337/201533084-6cf9d5ac-029d-4c46-a6c1-5a0c5d0fcdd6.png)

Maximo consumo de cpu: 24%

![imagen](https://user-images.githubusercontent.com/98671337/201533505-c51bd96c-254e-4308-982e-42616e2ce133.png)

Consumo de red : 

![imagen](https://user-images.githubusercontent.com/98671337/201533608-54d3b7a0-8e84-44bb-97b9-efc2b9870722.png)

Dispositivo 2 Xiaomi Redmi 9A

* Versión Android: 10
* RAM: 2GB
* Procesador: Mediatek Helio G25 Octa Core

Resultado perfilamiento

![perfilamiento](https://user-images.githubusercontent.com/98680143/202910864-d7505afb-82ea-46c3-a128-ec537a8fb0bf.png)

Maximo consumo de memoria : 109 MB

![MEMORIA](https://user-images.githubusercontent.com/98680143/202910910-7695a508-a28b-48da-9cbd-543249340d7f.png)

Máximo consumo de cpu : 29%

![CPU](https://user-images.githubusercontent.com/98680143/202910941-113c81c5-04d8-4cee-b4ee-635fe81fcba0.png)

Consumo de red :

![CONSUMO_RED](https://user-images.githubusercontent.com/98680143/202910958-2c2ad41e-d3f5-47ad-ae55-ec8c5a7bf340.png)

Dispositivo 3 Moto e(6) plus

* Versión Android: 9
* RAM: 2GB
* Procesador: Octa-Core Helio P22 

Resultado perfilamiento

![Resultado](https://user-images.githubusercontent.com/98656539/202915476-d0185381-97a8-4cf5-9eb1-9348bea4a3bb.png)

Maximo consumo de memoria : 108 MB

![MEMORIA](https://user-images.githubusercontent.com/98680143/202910910-7695a508-a28b-48da-9cbd-543249340d7f.png)

Maximo consumo de cpu: 24%

![imagen](https://user-images.githubusercontent.com/98671337/201533505-c51bd96c-254e-4308-982e-42616e2ce133.png)

Consumo de red 

![red](https://user-images.githubusercontent.com/98656539/202915566-cbb7b27b-930f-47eb-a1e7-56e641577c47.png)

# Velocidad
![Velocidad](https://user-images.githubusercontent.com/98656539/203878440-db1697f1-0dcf-4185-8e8f-93ca3a8cc42f.png)

# Retrospectiva
[Retrospectiva](https://miro.com/app/board/uXjVPZOuXIg=/?share_link_id=629788441143)

