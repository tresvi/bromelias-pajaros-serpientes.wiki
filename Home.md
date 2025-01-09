Welcome to the Construct3_WebSocketsServer_ToSerial wiki!

# Bromelias, pájaros y serpientes 

Este proyecto se trata de una instalación interactiva que mezcla bioarte con videojuegos experimentales. El proyecto incorpora plantas, una pantalla, una PC, un programa hecho en Construct 3 y una interfaz electrónica hecha en Arduino. La interfaz de Arduino conectará el videojuego con la o las plantas mediante el uso de sensores. A partir de la hipótesis de Gaia (de James Lovelock y Lynn Margulis) y los conceptos de holobionte, superorganismo, hiperorganismo y futuro ancestral, el proyecto indagará en el sensado ambiental y la descripción visual de criaturas y plantas interconectadas. Las criaturas serán entendidas como sucesiones de prolongaciones de otros organismos, que serán generados en tiempo real en la pantalla del videojuego y cuyo entorno será modificado a partir del muestreo de las condiciones ambientales en las que se encuentren las plantas. Me interesa experimentar con estilos visuales con poca definición (pixel art de 8 bit  y fauvismo), lo lúdico y el procesamiento de señales electrónicas generadas a partir del sensado de índices de humidificación y luz de los sustratos en los que se enraizan las plantas nativas. El objetivo será generar una experiencia lúdica en la que las plantas puedan jugar (por si solas y con  los seres humanos) sin necesidad de interferir en sus signos vitales. Asimismo, retomaré el concepto de futuro ancestral (de Ailton Krenak) y el perspectivismo amerindio (de Eduardo Viveiros de Castro) para generar una obra en tanto espacio que permita vernos adentro de la naturaleza y que fomente “la paciencia del mirar las cosas (...) estar adentro de la tierra, adentro de la naturaleza” y “entendiendo que ecología no es adaptar la naturaleza a tu gusto [sino] ubicarte dentro del gusto de la naturaleza” (Krenak, 2021).

## Conceptos principales

Este proyecto recuperará la hipótesis de Gaia de Lynn Margulis y James Lovelock a partir de la cual se considera que todos los seres vivos tienen un efecto regulador y modificador sobre la vida y el contexto que les rodea. Siguiendo el enfoque de Margulis y Lovelock, el proyecto a desarrollar presentará un videojuego cuyo escenario reunirá el macrobioma del  bosque atlántico (o “Mata Atlântica”, del que es parte Rio de Janeiro) y el Delta e islas del río Paraná, del que soy oriunda en Buenos Aires. Este gesto de comunión visual de biomas tiene como objetivo resaltar los parentescos interespecies que unen ambos territorios. En el videojuego se mostrarán plantas exuberantes, restos tecnológicos y vestigios de culturas antiguas, propios de los biomas representados que serán modificados en tiempo real a partir de los registros de sensores humedad y luz en plantas. El proyecto tendrá como intención relevar colaborativamente junto a otros investigadores a las numerosas especies nativas y en peligro de extinción pertenecientes al Bosque Atlántico. El Bosque Atlántico ha sufrido un drástico declive en su extensión debido a la deforestación, la expansión de la agricultura y la urbanización descontrolada. Estos ecosistemas ocupaban una extensión territorial de 1,315,000 kilómetros cuadrados a lo largo de la costa este de Brasil, pero su área original ha sido reducida a fragmentos dispersos. Actualmente, quedan menos de 100,000 kilómetros cuadrados de Bosque Atlántico intacto, lo que representa una pérdida considerable de su extensión original. El proyecto se hará eco de esta problemática y buscará traer al presente su flora y fauna nativa mediante representaciones coloridas y minimalistas. La flora y fauna constituirán el escenario y componentes del juego que conforme a las interacciones lúdicas, pasarán a formar parte de un superorganismo gigante: la serpiente Bothrops insularis (o serpiente cabeza de lanza dorada). Este ofidio es una especie de serpiente endémica de la Ilha de Queimada Grande (conocida como La isla de las Cobras, en Río de Janeiro), uno de los lugares más peligrosos para el ser humano. Esta serpiente será el avatar de juego, que mediante el control de las personas, deambulará a través del espacio de juego. En el videojuego (con una jugabilidad similar a los de tipo “snake” o “worm” https://snake.io/ ) cada vez que la serpiente toque un personaje humano o no-humano, este pasará a formar parte de su cuerpo, hasta que la serpiente sea tan grande como el escenario en sí. La idea es generar, a través del juego, un espacio nuevo que informe sobre la biodiversidad de las áreas relevadas y reafirme la vitalidad de sus especies, en un gesto resarcitorio que reivindica las relaciones tróficas y caníbales en la que estamos inmersos. Este abordaje podría recordarnos que el excepcionalismo humano es una construcción cultural que puede ser desarmada muy fácilmente si nos despojamos de los escudos que nos proveen los dispositivos culturales.

## Biodiversidad de la Mata Atlántica


![Moodboard_16-9_Screenshot_00](https://github.com/user-attachments/assets/44f1fe15-680a-44c1-aa0c-7f1e41ccbecf)

## Inspiración Artística


![image](https://github.com/user-attachments/assets/7d6d258a-6ab8-45a1-93b4-1a61cbb4e883)



## Descripción técnica

A nivel técnico, se utilizará para la programación del juego el programa “Construct 3”, que es un entorno de desarrollo de videojuegos que funciona a través de componentes visuales. Si bien “Construct 3” es utilizado profesionalmente, este programa es relativamente sencillo de usar para programar el videojuego propuesto (teniendo en cuenta el tiempo disponible). El sensado  de condiciones de luz y humedad se efectuará a través de módulos con LDR e higrómetros para Arduino. Estos sensores irán conectados a una interfaz especialmente diseñada cuyo control es procesado mediante un Arduino Pro Micro. Esta interfaz (ya elaborada, con la colaboración de un ingeniero) es un desarrollo propio que permite transformar la impedancia de las cosas en señales de control que funcionan como periféricos tipo “human interface devices” (HDI o dispositivo de interfaz humana). Los sensores podrán estar conectados a la tierra y cerca de las plantas nativas, para captar las condiciones en las que las mismas se encuentran (tanto en espacios interiores como exteriores). Estas señales serán procesadas por la interfaz con Arduino Pro Micro, que a su vez estará conectada con la PC o notebook en la que se ejecuta programa de videojuegos en sí. Este procesamiento de señales será utilizado como input para generar cambios en el escenario de juego  y afectará la interacción de los usuarios con la obra. De esta manera, la obra se conformará en un hábitat bio-artificial en el que las plantas y las condiciones atmosféricas “juegan solas”, pero también será un espacio de juego en el que las personas podremos jugar mediante el control del avatar serpiente.Propongo el sensado de los índices de humedad y luz porque su variación es susceptible de ser procesada para generar señales que pueden transformarse en modificaciones en un algoritmo de juego, mediante el uso de una placa Arduino. Y aunque las variaciones de luz y humedad sean discretas, en mayor o menor medida, nos pueden ayudar a ejercer actitudes contemplativas y compasivas con respecto al entendimiento de los ciclos vitales de los otros organismos, cuyas interacciones se traducirán en cambios muy leves de color y luz en el escenario de juego.  
Es importante recalcar que el uso de estos sensores y tecnologías generan pulsos eléctricos muy discretos que no se consideran intrusivos para el bienestar de las plantas. 

### Conexión entre software y hardware



![Construct_Arduino_Connection-100](https://github.com/user-attachments/assets/2f53a2b5-5500-4a69-a9e0-a34b1305bcfc)


## Vista en perspectiva de avances de diseño de instalación y componentes



<img width="1796" alt="InstallationWithEquipment@2x" src="https://github.com/user-attachments/assets/c6df7481-ad10-4177-8d1d-744f104b683c">

## Avances de programación

### 1° prototipo de programación del art game[link](https://www.youtube.com/watch?v=wq6V5JzH_-E) 


![PrimeraPrueba_A_00](https://github.com/user-attachments/assets/e97de274-167d-49a2-99d6-90fa01f3ae10)



### 2° prototipo de programación del art game [Link](https://www.youtube.com/watch?v=LPcZ3I-_x6w&t=1s)

![LauraPalavecino_Untitled](https://github.com/user-attachments/assets/1b6c0bfb-9b85-49a5-984e-feda51a73f87)

### 1° Versión del art game

![Snake_A_02](https://github.com/user-attachments/assets/bfd8f4bc-07db-4540-9e63-992914cdd978)
Esta versión es un avance ya mas desarrollado, construido en base a lo investigado los prototipos anteriores (Noviembre 2024)

### 2° Versión del art game

![image](https://github.com/user-attachments/assets/d0c00b27-e951-464e-bbc7-cdc80555c67b)

Avances con cambios en la jugabilidad y el estilo visual y animaciones del avatar de juego

## Arte conceptual de la app

![ConceptArt_A_Landscape_V01](https://github.com/user-attachments/assets/f967a91b-3117-4bf2-95bc-d31d6493f915)

