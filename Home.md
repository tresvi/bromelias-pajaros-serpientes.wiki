
# Bromelias, pájaros y serpientes 

Este proyecto se trata de una instalación interactiva que mezcla bioarte con videojuegos experimentales. El proyecto incorpora plantas, una pantalla, una PC, un programa hecho en Construct 3 y modulos de sensado via Arduino y APIs web. Una interfaz basada en Arduino conectará el videojuego con la o las plantas mediante el uso de sensores y las APIs web conectarán el programa con información geolocalizada sobre fluctuaciones térmicas y polución. A partir de la hipótesis de Gaia (de James Lovelock y Lynn Margulis) y los conceptos de holobionte, superorganismo, hiperorganismo y futuro ancestral, el proyecto indagará en el monitoreo ambiental y la descripción visual de criaturas y plantas interconectadas. Las criaturas serán entendidas como sucesiones de prolongaciones de otros organismos, que serán generados en tiempo real en la pantalla del videojuego y cuyo entorno será modificado a partir del muestreo de las condiciones ambientales en las que se encuentren las plantas. Me interesa experimentar con estilos visuales con poca definición (pixel art de 8 bit  y fauvismo), lo lúdico y el procesamiento de señales electrónicas generadas a partir del sensado de índices de humidificación y luz de los sustratos en los que se enraizan las plantas nativas. El objetivo será generar una experiencia lúdica en la que las plantas puedan jugar (por si solas y con  los seres humanos) sin necesidad de interferir en sus signos vitales. Asimismo, retomaré el concepto de futuro ancestral (de Ailton Krenak) y el perspectivismo amerindio (de Eduardo Viveiros de Castro) para generar una obra en tanto espacio que permita vernos adentro de la naturaleza y que fomente “la paciencia del mirar las cosas (...) estar adentro de la tierra, adentro de la naturaleza” y “entendiendo que ecología no es adaptar la naturaleza a tu gusto [sino] ubicarte dentro del gusto de la naturaleza” (Krenak, 2021).

## Conceptos principales

Este proyecto recuperará la hipótesis de Gaia de Lynn Margulis y James Lovelock a partir de la cual se considera que todos los seres vivos tienen un efecto regulador y modificador sobre la vida y el contexto que les rodea. Siguiendo el enfoque de Margulis y Lovelock, el proyecto a desarrollar presentará un videojuego cuyo escenario reunirá el macrobioma del  bosque atlántico (o “Mata Atlântica”, del que es parte Rio de Janeiro) y el Delta e islas del río Paraná, del que soy oriunda en Buenos Aires. Este gesto de comunión visual de biomas tiene como objetivo resaltar los parentescos interespecies que unen ambos territorios. En el videojuego se mostrarán plantas exuberantes, restos tecnológicos y vestigios de culturas antiguas, propios de los biomas representados que serán modificados en tiempo real a partir de los registros de sensores humedad y luz en plantas (la instalación podra desarrollarse con plantas naturales o artificiales) y registros geolocalizados provenientes de la plataforma FIRMS y Open-Meteo Air Quality . El proyecto tendrá como intención relevar colaborativamente junto a otros investigadores a las numerosas especies nativas y en peligro de extinción pertenecientes al Bosque Atlántico. El Bosque Atlántico ha sufrido un drástico declive en su extensión debido a la deforestación, la expansión de la agricultura y la urbanización descontrolada. Estos ecosistemas ocupaban una extensión territorial de 1,315,000 kilómetros cuadrados a lo largo de la costa este de Brasil, pero su área original ha sido reducida a fragmentos dispersos. Actualmente, quedan menos de 100,000 kilómetros cuadrados de Bosque Atlántico intacto, lo que representa una pérdida considerable de su extensión original. El proyecto se hará eco de esta problemática y buscará traer al presente su flora y fauna nativa mediante representaciones coloridas y minimalistas. La flora y fauna constituirán el escenario y componentes del juego que conforme a las interacciones lúdicas, pasarán a formar parte de un superorganismo gigante: la serpiente Bothrops insularis (o serpiente cabeza de lanza dorada). Este ofidio es una especie de serpiente endémica de la Ilha de Queimada Grande (conocida como La isla de las Cobras, en Río de Janeiro), uno de los lugares más peligrosos para el ser humano. Esta serpiente será el avatar de juego, que mediante el control de las personas, deambulará a través del espacio de juego. En el videojuego (con una jugabilidad similar a los de tipo “snake” o “worm” https://snake.io/ ) cada vez que la serpiente toque un personaje humano o no-humano, este pasará a formar parte de su cuerpo, hasta que la serpiente sea tan grande como el escenario en sí. La idea es generar, a través del juego, un espacio nuevo que informe sobre la biodiversidad de las áreas relevadas y reafirme la vitalidad de sus especies, en un gesto resarcitorio que reivindica las relaciones tróficas y caníbales en la que estamos inmersos. Este abordaje podría recordarnos que el excepcionalismo humano es una construcción cultural que puede ser desarmada muy fácilmente si nos despojamos de los escudos que nos proveen los dispositivos culturales.

## Biodiversidad de la Mata Atlántica


![Moodboard_16-9_Screenshot_00](https://github.com/user-attachments/assets/44f1fe15-680a-44c1-aa0c-7f1e41ccbecf)

## Inspiración Artística


![image](https://github.com/user-attachments/assets/7d6d258a-6ab8-45a1-93b4-1a61cbb4e883)



## Descripción técnica 

A nivel técnico, el videojuego se desarrolla en Construct 3, un entorno de desarrollo que permite programar mediante componentes visuales y lógica basada en eventos. Su versatilidad y accesibilidad facilitan la implementación de las mecánicas y las interacciones propuestas.

El sensado de las condiciones ambientales de luz y humedad se realiza mediante módulos con sensores LDR e higrómetros conectados a una interfaz especialmente diseñada, cuyo procesamiento se realiza mediante un Arduino Pro Micro. Este desarrollo propio, realizado en colaboración con un ingeniero, transforma las variaciones de impedancia en señales de control que funcionan como periféricos HID (Human Interface Devices). Los sensores se integran en módulos acrílicos ubicados junto a las plantas, permitiendo registrar las condiciones ambientales de su entorno, tanto en espacios interiores como exteriores.

Las señales captadas por los sensores se procesan mediante Arduino y se transmiten a la computadora donde se ejecuta el videojuego, a través de una comunicación WebSocket. A estos datos se incorporan también registros de actividad de incendios y calidad del aire obtenidos mediante FIRMS (NASA) y Open-Meteo Air Quality API geolocalizadas, estableciendo coordenadas on demand. Esta información ambiental funciona como entrada para el sistema de juego y produce modificaciones en tiempo real en la iluminación, el color, la presencia de nubes de polución, incendios, flores y polinizadores. Un timer registra el paso entre el dia y la noche que modifica paulativamente la coloración del reflejo del cielo en las aguas, la vision del Sol, la Luna y/o las estrellas.

De este modo, la obra configura un hábitat bioartificial en el que las plantas y las condiciones atmosféricas participan activamente en el devenir del videojuego: un entorno que, en cierta medida, «juega solo», pero que también invita a las personas a interactuar mediante el control del avatar serpiente.

La elección de las variables de luz y humedad responde a que sus fluctuaciones pueden traducirse en señales procesables por el sistema y convertirse en modificaciones del algoritmo de juego. Aunque estos cambios sean sutiles y graduales, permiten construir una experiencia contemplativa y sensible hacia los ciclos vitales de otros organismos. Las variaciones ambientales dejan así de ser información abstracta para adquirir una dimensión perceptible, expresándose en transformaciones delicadas de la luz, el color, organismos de flora y fauna y la atmósfera del escenario.  

Es importante recalcar que el uso de estos sensores y tecnologías generan pulsos eléctricos muy discretos que no se consideran intrusivos para el bienestar de las plantas en el caso de utilizar plantas orgánicas en la instalación.

### Conexión entre software y hardware


<img width="1920" alt="Instalacion_2026_A_Montaje_00" src="https://github.com/user-attachments/assets/6aa224f1-1492-4ec0-905c-4b5ece128389" />


## Vista en perspectiva de avances de diseño de instalación y componentes



<img width="1796" alt="InstallationWithEquipment@2x" src="https://github.com/user-attachments/assets/c6df7481-ad10-4177-8d1d-744f104b683c">

## Registro sobre el desarrollo de programación y realización de gráficos

### 1° prototipo de programación del art game [link](https://www.youtube.com/watch?v=wq6V5JzH_-E) 


![PrimeraPrueba_A_00](https://github.com/user-attachments/assets/e97de274-167d-49a2-99d6-90fa01f3ae10)



### 2° prototipo de programación del art game [Link](https://www.youtube.com/watch?v=LPcZ3I-_x6w&t=1s)

![LauraPalavecino_Untitled](https://github.com/user-attachments/assets/1b6c0bfb-9b85-49a5-984e-feda51a73f87)

### 1° Versión del art game

![Snake_A_02](https://github.com/user-attachments/assets/bfd8f4bc-07db-4540-9e63-992914cdd978)
Esta versión es un avance ya mas desarrollado, construido en base a lo investigado los prototipos anteriores (Noviembre 2024)

### 2° Versión del art game

![image](https://github.com/user-attachments/assets/d0c00b27-e951-464e-bbc7-cdc80555c67b)
Avances con cambios en la jugabilidad y el estilo visual y animaciones del avatar de juego

### 3° Versión del art game
<img width="1720" alt="image" src="https://github.com/user-attachments/assets/451f11c8-a940-424c-aa1b-c7acda8f44fe" />

Registro de parte del gameplay: https://www.youtube.com/watch?v=wHAKrWYPgc4

## Arte conceptual de la app

![ConceptArt_A_Landscape_V01](https://github.com/user-attachments/assets/f967a91b-3117-4bf2-95bc-d31d6493f915)

## Registro fotográfico del proceso de trabajo (en proceso de actualización)
![IMG_20241105_114401_302](https://github.com/user-attachments/assets/771d5100-86cc-43d9-8d6f-7c37c22ab929)
![IMG_20241105_121748_973_LL](https://github.com/user-attachments/assets/2a96dd6c-0346-4a97-bd77-89b1415a25b4)
![IMG_20241105_125654_049](https://github.com/user-attachments/assets/ffdb75b5-4b5c-4446-b9bd-1272ee125bc3)
![IMG_20241105_172335_211_LL](https://github.com/user-attachments/assets/d80bb390-3824-406e-8de3-c31b64e9ae9e)
![IMG_20241106_160802_974_LL](https://github.com/user-attachments/assets/188f0d6d-c88c-4aa6-8fac-cc80873ada8d)
![IMG_20241101_152702_308](https://github.com/user-attachments/assets/f8016b05-c731-47c0-aadf-32a5dca398cf)
![IMG_20241101_153224_227](https://github.com/user-attachments/assets/875e7735-f586-4f1c-b4dd-1b36d944c841)
![IMG_20241101_163756_180_LL](https://github.com/user-attachments/assets/b26ce48f-d739-4dd2-a687-5095277d10b9)
![IMG_20241101_163912_827_LL](https://github.com/user-attachments/assets/356f5e8e-66c5-4d6c-9adf-d1a308a33661)
![IMG_20241101_163917_974_LL](https://github.com/user-attachments/assets/336234b6-257b-42c3-964f-f2163fadd062)
![IMG_20241105_114328_390](https://github.com/user-attachments/assets/93c03953-d844-42ba-bc9b-fec4f74d9913)

## Créditos (en proceso de actualización)

Con la colaboración de: 
- Programa PRESENTE CONTINUO (de Fundacion Bunge y Born y Fundación Williams)
- Guto Nóbrega, NANO/PPGAV/CLA/UFRJ
- Malu Fragoso, NANO/PPGAV/UFRJ
- Nora Frank, Protección Ñacaniná
- Patricia Freire, NANO, UFJR
- Luiza Tavares, NANO/EBA/UFRJ
- Edward Shanken, UC Santa Cruz 
- Rodrigo Foti, Sinfónica de Rio de Janeiro
- Cila (Ana Cecilia MacDowell), UFRJ
- Jackson Cardoso Leite, NANO/EBA/UFRJ
- Leonardo Salles de Queiroz Cauper - NANO/EBA/UFRJ
- Daniel da Cunha Moreira, NANO/EBA/UFRJ
- Marlus Araujo, PPGMC/ECO/UFRJ 
- Sofia Reis (Soso). NANO/EBA/UFRJ
- Giovanna Bretas, NANO/EBA/UFRJ
- Lucas Tavares 
- Metaverse Gallery (Byron Mendes y equipo)
- Lucia Video.Poesia, FADU
- Marina Bordin, Sector de fauna de JBRJ.
- Roberto Ramos, Asistente administrativo de JBRJ
- Nina Ferraz, Guia de JBRJ
- João Moreira, Prefeitura, Jardim de UFRJ
- Beatriz Emiliano Araujo, Prefeitura, Jardim de UFRJ
- Raul Palavecino, UBA/BANCO NACION
- Anibal Hormeche,  UNLM



