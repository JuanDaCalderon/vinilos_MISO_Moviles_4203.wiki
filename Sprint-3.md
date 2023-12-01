## APK
[debug.zip](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13519610/debug.zip)

## Evidencias de reuniones semanas 7 y 8
### Semana 7
https://youtu.be/XJELbj47WhM
### Semana 8
https://youtu.be/eF5XIDidDI0

## Retrospectiva Sprint 2
![Copy of Moviles - Retro sprint 2](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/124101392/6b56e1b0-892e-400c-9596-4d70774aabec)

## Burndown chart y reflexión de la estimación del Sprint 2
[Burndown chart y reflexion estimacion sprint 2.pdf](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13465658/Burndown.chart.y.reflexion.estimacion.sprint.2.pdf)

## Estrategia de Pruebas Automatizadas
[Estrategia pruebas sprint 3.pdf](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13519785/Estrategia.pruebas.sprint.3.pdf)

Se greneraron pruebas automatizadas con la herramienta Espresso  en los cuales se abarcaron 4 escenarios diferentes y se probaron las Historias de usuarios HU01, HU02, HU03, HU04, HU05, HU06, HU07 y HU08, las cuales fueron exitosas.

### Funcionalidades cubiertas
 - Crear Album
 - Listar Albumes
 - Detallar Album
 - Listar artistas
 - Detallar artista
 - Listar coleccionistas
 - Detallar coleccionista
 - Asociar track con un album

### Escenarios de pruebas automatizadas
 - Crear album
 - Listar Albumes
 - Detallar Album
 - Listar artistas
 - Detallar artista
 - Listar coleccionistas
 - Flujo completo sprint 1
 - Flujo completo sprint 2
 - Flujo completo sprint 3

## Diseños arquitectónicos del sistema
[Diseño arquitectónico del sistema sprint 3.pdf](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13482388/Diseno.arquitectonico.del.sistema.sprint.3.pdf)

## Reporte accesibilidad
### Inicial
https://youtu.be/OMDzfiUgXgE?si=6qPyry95JupIYvHe
### Despues de ajustes de accesibilidad
https://youtu.be/34hi1Acsqo0

## Micro-optimizaciones

Se inspeccionó el código con la herramienta de code inspector y lint, lo que nos permitió identificar cosas a mejorar que afectan el performance de la aplicación. Algunos de los recursos que están sin usar se dejaron ya que en el futuro se utilizarán.
Para el caso de estas micro-optimizaciones, el enfoque estuvo en mejorar el performance.

* Cache Manager: Cuando se consultan los detalles de un Album y de un Artistas; la primera vez este hace una petición al backend para traer la información de dicho Album y/o Artista, sin embargo la segunda vez este ya no hace la petición ya que el objeto que tiene la información de estos esta guardado en Cache con un Hash Map
* Se removieron las definiciones de variables dentro de los ciclos para que así estas no sean re-definidas nuevamente cada iteración del ciclo

_Antes de las micro-optimizaciones_
![Antes de micro](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/39b7763f-5537-428b-86b1-46cc80460562)

_Despues de las micro-optimizaciones_
![Despues de micro](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/cef32c20-443d-4c21-bd5d-eba5fcb2c029)

## Prueba automatizada ripper
Prueba generada a partir de TestLab de firebase (Pruebas Robo)
- Galaxy s22 Ultra / API 33
- Galaxy z Fold 2 / API 30

### SiteMap Galaxy s22 Ultra / API 33
![sitemap_s22](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/da93fab9-6173-4a06-b99b-0a41a9fb2961)

### Video Galaxy s22 Ultra / API 33
https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/22bbe1fd-4cb2-4c75-aca1-b9e54eae3720

### Performance Galaxy s22 Ultra / API 33
![image](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/2ea05fc2-2e02-4254-bead-2a6c930cfd12)

-----------------------------------------------------------------------------------------------------------------------------------------

### SiteMap Galaxy z Fold 2 / API 30
![sitemap_zfold](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/6bd11ddc-1459-4067-9263-7894be38bbcc)

### Video Galaxy z Fold 2 / API 30
https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/347cdfa9-37c2-4357-9430-88301fcd02e3

### Performance Galaxy z Fold 2 / API 30
![image](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/a2c3ac91-02a3-4ade-b3b6-3d3181a238ee)

## Perfilamiento en dispositivos fisicos
### Poco M4 PRO
https://youtu.be/i2VMhAYW4E8

### Xiaomi Redmi 9A
https://youtu.be/4dKN-yVzZH4

### Xiami Redmi A1
https://youtu.be/DzxgmpPE1Gg

## Prueba monkey
### Video
https://youtu.be/cAf64SIN32c
### Log resultado
[Resultado monkey.txt](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13495078/Resultado.monkey.txt)

## Pruebas con Espresso

### Videos con evidencia