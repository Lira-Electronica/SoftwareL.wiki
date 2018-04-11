Inicialmente se utilizó la librería minim de Processing. Es una biblioteca que utiliza la API de JavaSound, se utilizó el paquete “Analysis” este contiene clases para analizar el audio en tiempo real, el paquete “Signals” el cual contiene las clases de señales que se pueden aplicar. Para simular las notas de una Lira se utilizó una señal triangular.

Para generar sonidos se utilizó la librería minim de Processing, es una biblioteca que usa la API de JavaSound, se incluyó el paquete “Analysis” y este contiene clases para analizar el audio en tiempo real y también el paquete “Signals” el cual contiene las clases de señales que se pueden aplicar. Para simular las notas de una Lira se utilizó una señal triangular.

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


Para identificar la distancia a la que se encuentra cada nota se utilizó la ecuación obtenida con la tendencia exponencial: _valor = 54.952*exp(-0.015*a). _

```Java
float distancia(int a){                                 //Calcula la distancia del primer sensor analogico 
  float valor;
  valor = 54.952*exp(-0.015*a);                          //Ecuacion que corresponde a la funcion distancia vs valor ADC
  return valor;
}
```

Para asignar los sonidos correspondientes a cada distancia, se tomaron las frecuencias correspondientes a la _Octava 5_.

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
##
##
##
[Regresar a la página anterior](https://github.com/Lira-Electronica/Inicio/wiki)