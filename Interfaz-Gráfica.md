La interfaz gráfica realizada consistió en un vúmetro y en una línea que generará una onda cuando se emita una nota.

![Interfaz Gráfica](https://github.com/Lira-Electronica/SoftwareL/blob/master/Aplicacion%20con%20volumen.JPG)

_**Figura 1: Interfaz gráfica de la Lira**_
##

El vúmetro es un dispositivo indicador del nivel de señal, en unidades de volumen, en equipos de audio, también es llamado indicador del volumen.

Para crear el vúmetro, se dibujaron circunferencias de distintos tamaños unas encima de otras, para indicar los niveles de volumen del sonido. En el círculo interior se muestra la nota que se está tocando. Los colores de los círculos corresponden al nivel del volumen:

* Si el acelerómetro se encuentra en 0°, el vúmetro indicará un volumen muy bajo y el color de la circunferencia no cambiará.
* Si el acelerómetro se encuentra inclinado con un ángulo de 45°, el vúmetro indicará un volumen un nivel más alto y el color de esa circunferencia será verde.
* Si el acelerómetro se encuentra totalmente vertical 90°, el vúmetro indicará un volumen intermedio y el color de la circunferencia será amarillo.
* Si el acelerómetro se encuentra inclinado con un ángulo aproximado de 135°, el vúmetro indicará un volumen alto y el color de la circunferencia será anaranjado.
* Si el acelerómetro está con un ángulo de 180°, el vúmetro indicará un volumen muy alto y el color de la circunferencia será rojo.

A continuación se muestra cómo se dibuja el vúmetro para un volúmen medio bajo

``` Java
if(vumetro >= 30 && vumetro <70){//Para volumenes entre 30 y 70 se dibuja una circunferencia verde sin relleno con Borde ancho 
                                     //Junto a una amarilla de radio más grande
      noFill();
      stroke(0,255,0);
      strokeWeight(25);
      ellipse(250,250,350,350);
      noFill();
      stroke(0);
      strokeWeight(15);
      ellipse(250,250,390,390);
      noFill();
      stroke(217,232,21);
      strokeWeight(20);
      ellipse(250,250,400,400);
}
```

Luego para crear la onda sonora, se dibuja un rectángulo negro en la parte inferior de la pantalla y encima de este rectángulo, en el medio se dibuja la línea correspondiente a la onda y se realiza una iteración para generar la onda correspondiente. Mientras mayor sea el volumen más triangular se vuelve la onda.

``` Java
    for(int i = 0; i < out.bufferSize() - 1; i++)     //Iteración que imprime la forma de onda que suena
    {
      float x1 = map(i, 0, out.bufferSize(), 0, width);  //Punto incial
      float x2 = map(i+1, 0, out.bufferSize(), 0, width);//Punto final
      line(x1, 600 + out.left.get(i)*50, x2, 600 + out.left.get(i+1)*50); //Linea entre puntos inicial y final
    }
```


![Interfaz con volumen muy alto](https://github.com/Lira-Electronica/SoftwareL/blob/master/Aplicacion%20con%20volumen%20maximo.JPG)

_**Figura 2: Vúmetro con un volumen muy alto**_
##

##
##
##
[Regresar a la página anterior](https://github.com/Lira-Electronica/Inicio/wiki)