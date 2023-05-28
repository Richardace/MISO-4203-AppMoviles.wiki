# Instalador aplicación vinilo APK.
[Link Descarga Aplicacion APK](https://drive.google.com/file/d/1Ys4Kgm0ytSgGLpSN7qINm9R6eLkKrkC5/view?usp=sharing)
# Estrategia de pruebas
Pruebas Realizadas:
- Manuales
- E2E Usando Express
- Monkey ADB
- Ripper USANDO TestLab de Firebase 

[Link Descarga Estrategia de Pruebas con el resultado de todas las pruebas realizadas](https://drive.google.com/file/d/1ZC0zTs_aiTwtV4zF_WQ6x-UBhdtNoFYx/view?usp=sharing)
# Diagramas arquitectonicos
* Diagrama de Contexto.

![image](https://user-images.githubusercontent.com/32427075/235372452-43fb3bee-48bc-46df-93d1-11ea5273f43c.png)

* Diagrama de datos.

![image](https://user-images.githubusercontent.com/32427075/235372425-98bcad71-0374-40f0-9fcd-2d23d3687334.png)

# Diagrama de componentes.

![image](https://user-images.githubusercontent.com/32427075/235372349-ed830f21-9a30-4892-83ed-b9f57bd7e6b9.png)

* Diagrama GUI

![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/99389a69-2440-4e30-8c39-d179be505e26)

# Micro-Optimizaciones.
Se realizaron ajuste a nivel de evitar bloqueos del hilo principal usando Corrutinas.

![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/8076dcff-802f-4c9c-a400-5643bf4c53c0)
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/4e06e62c-75b0-4685-8323-7cdb3033678a)
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/7150c15e-530e-43b7-b9dd-47fccd683116)

También se implementaron optimización bajo cache
## Cache estructuras
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/38609008-3125-4ad1-b67b-f1c726ee09d2)
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/79e2b590-76ea-448a-89d5-0b36836d61e0)

## Cache imágenes.
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/f01bbf39-5f84-4b05-bb79-2b9a22b18700)

# Reporte Perfilamiento App
## Ejecución de perfilamiento general
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/d96c963f-ef8c-4523-8282-a6b82b386da6)
## Reporte Uso CPU
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/d2285998-6f8c-4097-a794-7c501209a19e)
## Reporte Uso Memoria
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/14d0c57e-96d7-45c4-970a-47ac1c942df9)
## Reporte Uso Energía
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/407c5f8d-86cb-440b-9998-7175bb98f334)
#  Accessibility Scanner
## Antes
**Inicio**
<br>
<img alt="Inicio" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/bb5f3800-a6f9-4d0b-a459-c5524f8139c2"  width="200" >

*Hallazgos*

|*Ajuste de texto*|
|-----------------|
|com.moviles.vinilos:id/visitorButton|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/SaveArtistbutton|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

**Visitante**
<br>
<img alt="Inicio" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/598dd672-068b-4695-9de3-f141394f0451"  width="200" >

*Hallazgos*

|*Elemento táctil*|
|---------------|
|com.moviles.vinilos:id/backButton|
|El tamaño de este elemento es 34dp x 34dp. ¿Por qué no aumentas la anchura del elemento táctil a 48dp y la altura a 48dp, o un valor superior?|

|Etiqueta del elemento|
|---------------------|
|com.moviles.vinilos:id/backButton|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

|*Ajuste de texto*|
|---------------|
|com.moviles.vinilos:id/artistButton|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|*Ajuste de texto*|
|------------------|
|com.moviles.vinilos:id/AlbumButton|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|*Ajuste de texto*|
|-----------------|
|com.moviles.vinilos:id/collectorButton|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

**Artistas**
<br>
<img alt="Inicio" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/c7368e31-7863-406d-8c6f-614cfeb163b6"  width="200" >

*Hallazgos*
|Elemento táctil|
|----------------|
|com.moviles.vinilos:id/backButton|
|El tamaño de este elemento es 34dp x 34dp. ¿Por qué no aumentas la anchura del elemento táctil a 48dp y la altura a 48dp, o un valor superior?|

|Etiqueta del elemento|
----------------------|
|com.moviles.vinilos:id/backButton|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

|Etiqueta del elemento|
|---------------------|
|com.moviles.vinilos:id/addartistbutton|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

|Ajuste de texto|
|-------------------------------|
|com.moviles.vinilos:id/textView|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|Contraste de la imagen|
|----------------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 2.34. Esta relación se basa en un color de primer plano estimado de #A9A9AC y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|--------------------------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 2.34. Esta relación se basa en un color de primer plano estimado de #A9A9AC y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|--------------------------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 2.34. Esta relación se basa en un color de primer plano estimado de #A9A9AC y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|-----------------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 2.34. Esta relación se basa en un color de primer plano estimado de #A9A9AC y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|-----------------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 2.34. Esta relación se basa en un color de primer plano estimado de #A9A9AC y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Descripciones de elementos|
|--------------------------|
|[0,634][1080,671]|
|El texto hablado de este elemento en el que se puede hacer clic: "a" es idéntico al de otros 1 elementos.|

**Crear Artista**
<br>
<img alt="Inicio" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/fdf66c85-b1cd-4265-94d7-9210cae52950"  width="200" >

*Hallazgos*

|Elemento táctil|
|---------------|
|com.moviles.vinilos:id/backButton|
|El tamaño de este elemento es 34dp x 34dp. ¿Por qué no aumentas la anchura del elemento táctil a 48dp y la altura a 48dp, o un valor superior?|

|Etiqueta del elemento|
|---------------------|
|com.moviles.vinilos:id/backButton|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

|Contraste del texto|
|-------------------|
|com.moviles.vinilos:id/nombreArtista|
|La relación de contraste del texto del elemento es 2.65. Esta cifra se basa en un color de primer plano estimado de #9A9A9A y un color de fondo estimado de #F8F8F8. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 4.50 o a un valor superior.|

|Contraste del texto|
|-------------------|
|com.moviles.vinilos:id/imagenArtista|
|La relación de contraste del texto del elemento es 2.65. Esta cifra se basa en un color de primer plano estimado de #9A9A9A y un color de fondo estimado de #F8F8F8. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 4.50 o a un valor superior.|

|Contraste del texto|
|-------------------|
|com.moviles.vinilos:id/descripcionArtista|
|La relación de contraste del texto del elemento es 2.65. Esta cifra se basa en un color de primer plano estimado de #9A9A9A y un color de fondo estimado de #F8F8F8. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 4.50 o a un valor superior.|

|Contraste del texto|
|-------------------|
|com.moviles.vinilos:id/birthDateArtista|
|La relación de contraste del texto del elemento es 2.65. Esta cifra se basa en un color de primer plano estimado de #9A9A9A y un color de fondo estimado de #F8F8F8. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 4.50 o a un valor superior.|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/nombreArtista|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/imagenArtista|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/descripcionArtista|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/birthDateArtista|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/SaveArtistbutton|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

**Listado Albunes**
<br>
<img alt="Añadir Álbum a Coleccionista" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/56a92df8-1a7b-44d3-97c5-e28db85f34a8"  width="200" >

*Hallazgos*

|Elemento táctil|
|---------------|
|com.moviles.vinilos:id/backButton|
|El tamaño de este elemento es 34dp x 34dp. ¿Por qué no aumentas la anchura del elemento táctil a 48dp y la altura a 48dp, o un valor superior?|

|Etiqueta del elemento|
|---------------|
|com.moviles.vinilos:id/backButton|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

|Etiqueta del elemento|
|---------------|
|com.moviles.vinilos:id/addartistbutton|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

Contraste de la imagen|
|---------------|
|com.moviles.vinilos:id/albumImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|---------------|
|com.moviles.vinilos:id/albumImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|---------------|
|com.moviles.vinilos:id/albumImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/band_recycler_view|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|



**Listado Coleccionistas**
<br>
<img alt="Listado Coleccionistas" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/2b63a7e5-065c-4039-af5e-24552fbaf99c"  width="200" >

*Hallazgos*

|Elemento táctil|
|---------------|
|com.moviles.vinilos:id/backButton|
|El tamaño de este elemento es 34dp x 34dp. ¿Por qué no aumentas la anchura del elemento táctil a 48dp y la altura a 48dp, o un valor superior?|

|Etiqueta del elemento|
|---------------|
|com.moviles.vinilos:id/backButton|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/band_recycler_view|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|Contraste de la imagen|
|---------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|---------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|---------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|---------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|---------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|---------------|
|com.moviles.vinilos:id/bandImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Descripciones de elementos|
|---------------|
|[0,634][1080,855]|
|El texto hablado de este elemento en el que se puede hacer clic: "Mario Casallas" es idéntico al de otros 3 elementos.|

**Menu Coleccionista**
<br>
<img alt="Menu Coleccionista" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/607e8e02-5471-4e21-ac59-1d9adfc97fca"  width="200" >

*Hallazgos*

|Elemento táctil|
|---------------|
|com.moviles.vinilos:id/backButton|
|El tamaño de este elemento es 34dp x 34dp. ¿Por qué no aumentas la anchura del elemento táctil a 48dp y la altura a 48dp, o un valor superior?|

|Etiqueta del elemento|
|---------------|
|com.moviles.vinilos:id/backButton|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

|Etiqueta del elemento|
|---------------|
|com.moviles.vinilos:id/addalbumcoleccion|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/textView|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

|Descripciones de elementos|
|---------------|
|[0,1297][1080,1441]|
|El texto hablado de este elemento en el que se puede hacer clic: "A Night at the Opera" es idéntico al de otros 1 elementos.|

|Descripciones de elementos|
|---------------|
|[0,778][1080,865]|
|El texto hablado de este elemento en el que se puede hacer clic: "Ocean" es idéntico al de otros 2 elementos.|

|Descripciones de elementos|
|---------------|
|[0,865][1080,1009]|
|El texto hablado de este elemento en el que se puede hacer clic: "Sueño" es idéntico al de otros 4 elementos.|

**Añadir Álbum a Coleccionista**
<br>
<img alt="Listado Albunes" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/6d552b44-3d75-4d5f-ba88-e041090f34d4"  width="200" >

*Hallazgos*
|Elemento táctil|
|---------------|
|com.moviles.vinilos:id/backButton|
|El tamaño de este elemento es 34dp x 34dp. ¿Por qué no aumentas la anchura del elemento táctil a 48dp y la altura a 48dp, o un valor superior?|

|Etiqueta del elemento|
|---------------------|
|com.moviles.vinilos:id/backButton|
|Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.|

|Contraste de la imagen|
|----------------------|
|com.moviles.vinilos:id/albumImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|----------------------|
|com.moviles.vinilos:id/albumImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Contraste de la imagen|
|----------------------|
|com.moviles.vinilos:id/albumImage|
|La relación de contraste de la imagen es 1.21. Esta relación se basa en un color de primer plano estimado de #83E9B1 y un color de fondo estimado de #3DDC84. ¿Por qué no aumentas esta relación a 3.00 o a un valor superior?|

|Ajuste de texto|
|---------------|
|com.moviles.vinilos:id/band_recycler_view|
|Prueba a modificar los LayoutParams para permitir que el texto se amplíe.|

## Después
Los fríame que están marcados con algún hallazgo corresponde a una imagen por defecto que muestra y esta contiene unas líneas blancas para efecto no procede como un hallazgo valido.
<br>
<img alt="Listado Albunes" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/902d57c6-6c8a-423d-8ff2-928041f37241"  width="350" >
<br>
<img alt="Listado Albunes" src="https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/0c76d11e-472a-4edb-b341-044e0a6c541f"  width="300" >

# Lint
Verificación hecha con Android Studio.

## Antes
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/e0f3039b-3624-4f79-9bf2-0d45bdfde948)

## Después
Ya no aparecen las advertencias de accesibilidad.
![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/2ce00619-0c64-4dc0-bf12-e04788a2719f)

## Mejoras Accesibilidad
Las siguientes fueron las practicas usadas para revolver algunos problemas de accesibilidad antes mencionados.

![image](https://github.com/Richardace/MISO-4203-AppMoviles/assets/111307672/170006ac-3b66-405d-b65c-9d6a2ffa6955)

* Tamaño de layout con dimensiones mínimas para poder interactuar con los controles.
* Los controles implementan un contentDescription o una descripción de los elementos.
* Los colores de los textos cumplen con el criterio de contraste con el color de fondo.



