## Resultados de las pruebas E2E con Espresso:

* Para AlbumsTest:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/88d72f5e-b348-4aff-8c03-155e2209dfd3)

* Para ListCollectorsEspressoTests:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/9cd684d3-715d-4f25-9a43-392f080a7d07)

* Para PerformerTest:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/4f9ed56f-a1ad-463b-878a-4ab79aef6bd3)

* Para TracksTest:
 
![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/516f4f69-40b8-4b96-8a68-1271e3f7d26a)

## Resultados de las pruebas de reconocimiento - Monkey

* Se ejecutaron 100 eventos aleatorios:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/3a1d3c17-a045-4fbd-bfe4-18f6a7c7de52)

https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/c2171b46-3d65-4366-abe6-998914a1374b

* Se ejecutaron 500 eventos aleatorios:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/d4c8bbe8-f162-4a44-a665-682f3a49d2bc)

https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/e5255059-96b3-4c04-a2f3-192050e6e22d

* Se ejecutaron 1000 eventos aleatorios:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/9086a823-62d3-468e-bb16-8c57f595d06c)

https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/a59154f5-8d3a-42fc-ba6f-aee1c7856b8b

* Se ejecutaron 1500 eventos aleatorios:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/3c3630c0-761f-4c55-9e5a-172bf3ee89e4)

https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/007fb241-2132-4ab9-b331-1a50077049d0

* Se ejecutaron 2000 eventos aleatorios:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/d63f5afa-ef63-4592-8c0a-979de5ac8312)

https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/f4451f1e-bc2b-43b8-9098-73761a2659b9

* Se ejecutaron 6000 eventos aleatorios:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/fc66fd3d-a316-44ae-888a-adad4fe6ae8d)

https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/32d5b6fd-8dee-4070-9868-03cbf6af188f

**Análisis:** Después de ejecutar las pruebas aleatorias, la aplicación se comportó según lo esperado y no se generó ningún crash en la aplicación. Del monkey podemos concluir que en ocasiones se queda atrapado en una sola actividad y vuelve a realizar las mismas acciones una y otra vez sobre la misma pantalla, por lo que llega a un punto en el que no hace sentido seguir haciendo lo mismo sobre la misma actividad. Es por esto que sería bueno agregarle memoria para evitar que se quede atrapado y así pueda continuar explorando diferentes pantallas.

## Resultados de las pruebas de reconocimiento - Firebase

Para realizar las pruebas se creó una nueva app en la consola de Firebase y se ejecutó el test inicial en el dispositivo por defecto: Pixel 5, nivel de API 30.

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/326db142-bde1-47cd-872b-349c42ce7e1d)

La prueba tomó 5 minutos y 8 segundos en ejecutarse y descubrió 3 actividades y 49 pantallas:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/e37344ec-0a2f-4c59-a694-c5423d9b55e6)

Además, tomo screenshots de las 49 pantallas que encontró:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/82c521bb-cd3a-4af1-9cc6-102098813367)

Y almacenó el video de la ejecución de la prueba:

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/f6b15f6e-6fad-406d-a931-f53b906a9a7e)

Finalmente, graficó el consumo de recursos de la aplicación a lo largo de la prueba, se puede observar que el consumo de CPU no supera el 20% y la mayor parte de la prueba, es menor al 10%, por lo que se puede concluir que el uso de CPU en nuestra app es óptimo.

![image](https://github.com/kevin96uniandes/MISO2023-aplicaciones-moviles/assets/123951967/ee1b638d-7986-4245-b789-9d3fddffc7cc)

