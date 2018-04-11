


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
