## **Señal de Audio**

Para generar sonidos se utilizó la librería _minim_ de Processing, es una biblioteca que usa la API de JavaSound. Se incluyó el paquete “Analysis” y este contiene clases para analizar el audio en tiempo real y también el paquete “Signals” el cual contiene las clases de señales que se pueden aplicar. Para simular las notas de una Lira se utilizó una señal triangular.


``` Java
     MyNote(float pitch, float amplitude, int enableD)              //Onda a sonar con parametro (frecuencia, amplitud, habilitador de distorcion)
     {
         freq = pitch;                                              //Frecuencia de entrada
         level = amplitude;                                         //Variable global que almacena la amplitud de la onda
         triangle = new TriangleWave(freq, level, out.sampleRate());//Forma de onda con parametros(frecuencia, amplitud,rango de sonido)   
       if(enableD==0){                                              //Sucede cuando no hay distorcion
         alph = 0.9;                                                //Velocidad de disminucion de volumen alta 
       }else{                                                       //Sucede cuando hay distorcion
         alph=0.95;                                                 //Velocidad de disminucion de volumen lenta
       }
         out.addSignal(this);                                       //Se activa la funcion sonar de la libreria Minim
}
```

El manejo del volumen y la distorsión de la señal se deben actualizar en el momento en que estos tienen un cambio, por lo que los valores de la variable level se modifican como se muestra a continuación.


```Java
void updateLevel(){                                              //Actualiza la amplitud de la onda
         level = level * alph;                                     //Se multiplica la amplitud actual por el factor de velocidad de disminucion de volumen
         triangle.setAmp(level);                                   //Se modifica la amplitud de la onda
         convert(level);                                           //Se eleva el valor de level para el vumetro
         if (level < 0.01) {
             out.removeSignal(this);                               //Se elimina la señal de audio si su amplitud es muy pequeña
         }
}
```

Para identificar la distancia a la que se encuentra cada nota se utilizó la ecuación obtenida con la tendencia exponencial: _valor = 54.952*exp(-0.015*a). _

```Java
float distancia(int a){                                 //Calcula la distancia del primer sensor analogico 
  float valor;
  valor = 54.952*exp(-0.015*a);                          //Ecuacion que corresponde a la funcion distancia vs valor ADC
  return valor;
}
```

Al asignar los sonidos correspondientes a cada distancia, se tomaron las frecuencias correspondientes a la _Octava 5_.

![Frecuencias Naturales](https://github.com/Lira-Electronica/SoftwareL/blob/master/Frecuencias%20Notas%20Naturales.png)

_**Tabla 1: Frecuencia para las Notas Naturales.**_
##

![Frecuencias Sostenidos](https://github.com/Lira-Electronica/SoftwareL/blob/master/Frecuencias%20Notas%20Sostenidos.png)

_**Tabla 2: Frecuencia para las Notas Sostenidos.**_
##

Luego, entre cada nota se tiene una distancia de 1cm aproximadamente. A cada una de estas distancias, se le asigna una frecuencia específica que corresponde a las notas musicales.

``` Java
  if(flagN!=1 && anteriorN==0){                                         //flagN indica cuando suena la nota actual, anteriorN indica si se levanto la baqueta
    if((dis1>=12)&&(dis1<14)){                                          //Rango de distancias a la cual se selecciona la frecuecia pitch 
         pitch = 988; //SI
         flagN = 1;                                                     //Indica si ya se emitió esta nota (Solo suena una sola vez)
         anteriorN=1;                                                   //Indica que la baqueta no se ha levantado
    }
} 
```

## *Volumen*

Para generar el ángulo se realizó un mapeo a través de la ecuación obtenida de la tendencia lineal de la curva, tomando los ADC desde 0° a 180°.

```Java
float angulo_Cal(int X, int Y){                         //Calcula el angulo con respecto al eje X el acelerometro
  float angulo,aux;                                     //No se usa el eje Y porque no llega informacion suficiente  
    aux=0.1528*X - 91.279;                              //Funcion de aproximacion de angulo por variacion del valor ADC del eje X
    angulo=aux*57.2968;                                 //Conversion de radianes a grados
  return angulo;
}
```

Para el control del volumen se aumenta la amplitud de la señal en pasos de 1/10, en un rango de 0 a 1, con un crecimiento del menor ángulo posible 0°, al mayor ángulo escogido de 180°.

```Java
  if(angulo<20 && angulo>=10){
    amplitud=0.1;
}
.
.
.
  if(angulo<90 && angulo>=80){
     amplitud=0.8;
}
```

## *Distorsión*

Mientras menor sea el número de alph, mayor será la velocidad de disminución de volumen. Por lo que para generar este efecto se aumenta ese número en 0.05.

```Java
if(enableD==0){                                              //Sucede cuando no hay distorcion
         alph = 0.9;                                                //Velocidad de disminucion de volumen alta 
       }else{                                                       //Sucede cuando hay distorcion
         alph=0.95;                                                 //Velocidad de disminucion de volumen lenta
}
```


Se utilizan 4 señales con diferentes amplitudes, tres  de ellas tienen un _delay_ de tiempos distintos amentando en un factor de 5, y en la cuarta señal se modifica la frecuencia. Con este algoritmo se creó la distorsión de la señal de la onda sonora.

```Java
 if(e_n==1 && pitchN>0){ 
        newNote = new MyNote(pitchN, amp,e_d);                          
        delay(5);
        newNote = new MyNote(pitchN, amp-0.2,e_d);
        delay(10);
        newNote = new MyNote(pitchN, amp+0.1,e_d);
        delay(15);
        newNote = new MyNote(pitchN-100, amp-0.1,e_d);}
```



##
##
##
[Regresar a la página anterior](https://github.com/Lira-Electronica/Inicio/wiki)