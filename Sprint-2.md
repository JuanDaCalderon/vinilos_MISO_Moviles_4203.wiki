## APK

[debug.zip](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13401656/debug.zip)


## Evidencias de reuniones semanas 5 y 6

### Semana 5

https://youtu.be/-hcmLehbpTc?si=AsYCQPSwglFPYpxd

### Semana 6

https://youtu.be/ycSpxnKaZSY

## Retrospectiva Sprint 1

![Moviles - Retro sprint 1 (1)](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/124101392/8c5d4c25-1a49-4c44-ba58-1f6c60c350b4)

## Burndown chart y reflexión de la estimación del Sprint 1
[Burndown chart sprint 1.pdf](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13358830/Burndown.chart.sprint.1.pdf)

## Estrategia de Pruebas Automatizadas
[Estrategia pruebas sprint 2.pdf](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13401718/Estrategia.pruebas.sprint.2.pdf)

Se greneraron pruebas automatizadas con la herramienta Espresso  en los cuales se abarcaron 4 escenarios diferente y se probaron las Historias de usuarios HU01, HU02, HU03, HU04, HU05 y HU07 , las cuales fueron exitosas.

### Funcionalidades cubiertas
 - Crear Album
 - Listar Albumes
 - Detallar Album
 - Listar artistas
 - Detallar artista
 - Listar coleccionistas

### Escenarios de pruebas automatizadas
 - Crear album
 - Listar Albumes
 - Detallar Album
 - Listar artistas
 - Detallar artista
 - Listar coleccionistas
 - Flujo completo sprint 1
 - Flujo completo sprint 2

## Diseños arquitectónicos del sistema
[Diseño arquitectónico del sistema sprint 2.pdf](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13401719/Diseno.arquitectonico.del.sistema.sprint.2.pdf)

## Micro-optimizaciones

Se inspeccionó el código con la herramienta de code inspector y lint, lo que nos permitió identificar cosas a mejorar que afectan el performance de la aplicación. Algunos de los recursos que están sin usar se dejaron ya que en el futuro se utilizarán.
Para el caso de estas micro-optimizaciones, el enfoque estuvo en mejorar el performance.

* Cache Manager: Cuando se consultan los detalles de un Album y de un Artistas; la primera vez este hace una petición al backend para traer la información de dicho Album y/o Artista, sin embargo la segunda vez este ya no hace la petición ya que el objeto que tiene la información de estos esta guardado en Cache con un Hash Map
* Se removieron las definiciones de variables dentro de los ciclos para que así estas no sean re-definidas nuevamente cada iteración del ciclo

![Micro-optimizaciones](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/a7eac627-2cb6-448c-94f8-31dd7e633380)

## Perfilamiento en dispositivos fisicos

### Poco M4 Pro
https://youtu.be/Y23oxa585Jo

### Samsung A10S
https://youtu.be/eyVsB9prUFg

### Xiamoi Redmi A1
https://youtu.be/SAu9QQd5ems

## Prueba automatizada ripper
Prueba generada a partir de TestLab de firebase (Pruebas Robo) Pixel 5, nivel de API 30
### SiteMap
![sitemap](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/68a0f5f8-5dba-4bfe-922d-3babf860a9c7)

### Video
https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/8ee9a885-b761-4303-8855-3eb5b2df1562

### Performance
![image](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/71572762/3a470670-aaca-4e22-bb2a-eb040c8a4a80)

## Prueba monkey
### Video
https://youtube.com/shorts/lyEFW5_4CVk?feature=share
### Log resultado
[Log pruebas monkey.txt](https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/files/13371305/Log.pruebas.monkey.txt)

## Pruebas con Espresso

### Videos con evidencia

https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/7d7b4ffa-0fc5-40a2-bb09-8ea81eee5e18


https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/9ca3f16d-893f-40ad-bb74-82c4e78a90fe


https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/7cd2b451-0dd6-455d-a3fe-bd3936deb968


https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/6f187ce0-d179-45f5-9e01-f87aebb2a151


https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/9bc7af46-adcf-47a9-8aaf-be4e486d00e2


https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/71b56155-15dc-461a-afda-5b51eac5bb5e


https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/f3ed4cc2-2659-419f-9217-03cb903421c9


https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/b93bb1a5-b133-41d6-ab22-04100db0af95


https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/edbfbb09-429c-4fc9-be2d-5c68de263018


https://github.com/JuanDaCalderon/vinilos_MISO_Moviles_4203/assets/120527122/5fbcc6fb-276b-4ad0-82f7-6dcebc68c521

