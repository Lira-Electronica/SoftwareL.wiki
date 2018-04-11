Para identificar la distancia a la que se encuentra cada nota, se utilizó la ecuación obtenida con la tendencia exponencial _valor = 54.952*exp(-0.015*a). _

```Java
float distancia(int a){                                 //Calcula la distancia del primer sensor analogico 
  float valor;
  valor = 54.952*exp(-0.015*a);                          //Ecuacion que corresponde a la funcion distancia vs valor ADC
  return valor;
}
```

Luego, para asignar los sonidos correspondientes a cada distancia, se tomaron las frecuencias correspondientes a la _Octava 5_.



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