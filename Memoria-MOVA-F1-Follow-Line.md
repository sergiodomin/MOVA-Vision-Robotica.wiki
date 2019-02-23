
***
**Introducción**

En esta práctica se pretende realizar un algoritmo que sea capaz de que un coche de Fórmula 1 simulado siga una línea dibujada sobre un circuito. Esta línea es de color rojo y está en el centro de la pista. En esta práctica se pondrá en uso técnicas de procesado de imagen para encontrar la línea así como técnicas de controladores PID.![Foto Circuito](https://github.com/sergiodomin/MOVA_F1_FollowLine/blob/master/src/circuito.png)

**Detección de la línea roja**
Para detectar la línea roja sobre el circuito, lo primero que hacemos es pasar al espacio de color HSV, con esto tendremos mayor independencia respecto a la iluminación y podremos detectar mejor el color rojo. Posteriormente aplicamos un filtro de color para quedarnos únicamente con la línea roja del circuito.

`image_HSV = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)`

`value_min_HSV = np.array([0, 235, 60])`

`value_max_HSV = np.array([180, 255, 255])`

`mask = cv2.inRange(image_HSV, value_min_HSV, value_max_HSV)`

**¿Cómo conducir?**

Para calcular el error que cometíamos, ver en qué punto estábamos y aplicar consecuentemente cierta velocidad y giro, hemos realizado diferentes pruebas:
* En un primer momento, probamos a dividir verticalmente la imagen que ve el coche de Fórmula 1 y contar la cantidad de línea (píxeles) que había en cada lado. Probamos a dividirla en 3 y 5 regiones. Con esto, si había muchos píxeles a la derecha girábamos al a izquierda y viceversa. Por otro lado, si había mayor cantidad de píxeles en el centro que en los laterales considerábamos que estábamos centrados. En este caso, no consideramos controladores PID, simplemente nos guiábamos por unas sentencias 'if's' en función de unos umbrales para cada caso. Con esta opción conseguíamos seguir el circuito y acabarlo pero teníamos varios inconvenientes: El coche no seguía fielmente la línea, pegaba muchos tirones en los cambios de umbrales y por último no estábamos aplicando la teoría vista en clase sobre controladores PID.
* Posteriormente, probamos a eliminar los 'if's', aplicar un controlador PD y cambiar la forma de analizar el error. En este caso, para ver el error que estábamos cometiendo, buscábamos el primer pixel que aparecía en la parte superior de la imagen, con este punto calculábamos la diferencia que tenía respecto a la parte central de la imagen. Con este error, lo aplicábamos a nuestros controladores PD y conseguimos unos tiempos muy bajos (en torno a 40 segundos por vuelta) pero no era del todo correcto debido a que el coche conducía por el circuito de una forma rápida pero al tener el punto de vista tan alto, en muchos casos, no iba sobre la línea, se adelantaba demasiado a los cambios.
* Por último, decidimos desarrollar un método mucho más conservador y robusto que siguiera la línea más fielmente a pesar de tener que reducir la velocidad. Para este método, además de buscar el punto más alto, también calculábamos donde se encontraba un punto intermedio de la imagen y un punto en la parte inferior de la imagen. En función del valor de estos tres puntos teníamos diferentes 'situaciones': recta, curva suave, curva fuerte y fuera de línea. Cuando los puntos estaba bastante alineados, estábamos en el caso de recta, en este caso la velocidad era bastante alta pero por el contrario limitábamos mucho la velocidad de giro (si estamos centrados, ¿para qué vamos a girar mucho?). Los casos de curva suave o curva fuerte, son parecidos pero vimos oportunos separarlos para así poder corregir puntualmente (con curva fuerte) en los casos en que el giro "normal" no nos sirviera. Por último, para evitar los casos en los que el coche había perdido la línea, añadimos una opción más 'fuera de línea', en este caso lo que intentamos es encontrar la línea lo más rápido posible para así perder el menor tiempo posible.

El controlador PD para calcular la velocidad:

`def calVel(diff_prev, diff, kpv, kdv, minvel):`

    `diff = abs(abs(diff)-320)`

    `vel = diff/kpv + (diff-diff_prev)/kdv`

    `if (vel < minvel):`

        `vel = minvel`

    `return vel`

El controlador PD para calcular el giro:

`def calGiro(diff_prev, diff, kpg, kdg, topegiro):`

    `giro = diff*kpg + (diff-diff_prev)*kdg`

    `if (abs(giro) > topegiro):`

        `if giro > topegiro:`

            `giro = topegiro`

        `else:`

            `giro = -topegiro`

    `return giro`

Por último mostramos un vídeo en el cual se muestra una vuelta completa al circuito con el último método explicado:

![Vídeo vuelta completa](https://github.com/sergiodomin/MOVA_F1_FollowLine/blob/master/src/F1_v1.gif)


