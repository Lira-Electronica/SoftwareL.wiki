### **Serial events**

Este módulo se encarga de adquirir los datos que llegan en cada interrupción, identificando la cabecera (_**0xFF**_) y se guardan los bytes siguientes en el orden de llegada. Esto se realiza mediante una máquina de 9 estados donde el primer estado omite la cabecera y los 8 siguientes se encargan de almacenar en variables de tipo _byte_ los bytes siguientes. Los datos de los sensores analógicos contienen 12 bits, es decir, se reciben en dos bytes. Por lo tanto, con la llegada de un byte que tenga datos de un sensor analógico se espera al siguiente estado para realizar la decodificación. Además de adquirir los datos, la máquina de estados se encarga de enlistar los valores de interés en una lista del tipo _entero_. A partir de esta lista, se realiza el procesamiento de los datos. 

### **Decode (Analógico)**

Esta función se encarga de unir todos los bits de los sensores analógicos. Estos bits llegan por canales. Cada canal contiene 2 bytes y tienen la forma 0DDAAAAA 0AAAAAAA, donde A representa un bit analógico y D un bit digital. La función _decode_ devuelve el valor entero de los doce bits analógicos transformando la forma 0DDAAAAA 0AAAAAAA en 0000AAAA AAAAAAAA.

### **Decode(Digital)**

Esta función devuelve el estado del sensor digital (0 ó 1) dependiendo de la recepción del segundo o tercer bit más significativo, esto se debe a que la variable de entrada es un byte de la forma 0DDAAAAA. 

La función Decode, transforma 0DDAAAAA a 0D000000 (segundo bit más significativo) o 00D00000 (tercer bit más significativo).


### **Variables**

Por último, se guardan en las variables de procesamiento los valores de la lista de datos.

```Java
void guardarVal(IntList val){                           //Guarda los valores de interés en orden
  d_1 = val.remove(0);                                  //Valor del primer sensor digital 
  d_2 = val.remove(0);                                  //Valor del segundo sensor digital
  A[0]=val.remove(0);                                   //Primer valor del sensor infrarrojo de frecuencias naturales
  d_3 = val.remove(0);                                  //Valor del tercer sensor digital
  B[0]=val.remove(0);                                   //Primer valor del sensor infrarrojo de frecuencias sostenidas
  C[0]=val.remove(0);                                   //Primer valor del angulo del acelerometro
  val.remove(0);                                        //Se elimina el siguiente valor del primer sensor digital
  val.remove(0);                                        //Se elimina el siguiente valor del segundo sensor digital
  A[1]=val.remove(0);                                   //Segundo valor del sensor infrarrojo de frecuencias naturales
  val.remove(0);                                        //Se elimina el siguiente valor del tercer sensor digital
  B[1]=val.remove(0);                                   //Segundo valor del sensor infrarrojo de frecuencias sostenidas
  C[1]=val.remove(0);                                   //Segundo valor del angulo del acelerometro
  val.remove(0);                                        //Se elimina el siguiente valor del primer sensor digital
  val.remove(0);                                        //Se elimina el siguiente valor del segundo sensor digital
  A[2]=val.remove(0);                                   //Tercer valor del sensor infrarrojo de frecuencias naturales
  val.remove(0);                                        //Se elimina el siguiente valor del tercer sensor digital
  B[2]=val.remove(0);                                   //Tercer valor del sensor infrarrojo de frecuencias sostenidas
  C[2]=val.remove(0);                                   //Tercer valor del angulo del acelerometro
  
  inf_1 = ADC_promedio(A);                              //Promedio de valores del sensor infrarrojo de frecuencias naturales
  inf_2 = ADC_promedio(B);                              //Promedio de valores del sensor infrarrojo de frecuencias sostenidas
  angle = ADC_promedio(C);                              //Promedio de angulos del acelerometro
}
```

##
##
##
[Regresar a la página anterior](https://github.com/Lira-Electronica/Inicio/wiki)
