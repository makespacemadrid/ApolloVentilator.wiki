- [ ] 1x electroválvula

- [ ] 1x valvula de seguridad

- [ ] 2x Transductor másico de  flujo
- [ ] 2x Transductor de presion
- [ ] 1x válvula de pinza
- [ ] 1x Filtro.
- [ ] Tubos y acoples para los tubos



> :question: ¿Medida de los tubos que van a la pared y a los respiradores?
> Localizar candidatos para la electroválvula, sensores de flujo y caudal.
> Mirar en los foros los sensores que ya se han estudiado.



**2 x Sensor de presión**

**Honeywell** **SSCSANN001BGAA5**

> Salida analógica lineal, proporcional a la presión, de 10% a 90% de VCC
> Presión de trabajo 0-1Bar
> Tipo: Gauge (calcula la diferencia entre la presión ambiental y la del tubo)
> Precisión 0,25%
> Montaje: Through Hole
> La conexión con el tubo tiene un saliente para fijarlo
> Este sensor funciona a 5v con salida analógica, tiene bastante disponibilidad, es fácil de soldar o conectar en cualquier breadboard



**2 x Sensor de flujo de masa**

Después de dar muchas vueltas creo que lo mejor es quedarnos con uno que recomiendan en el foro de la serie 7000 de Honeywell

​	**Honeywell AWM720P1**

> Salida analógica no lineal, hay una tabla de equivalencias flujo/tensión.
> Indicado para aplicaciones médica como respiradores.
> Tensión de alimentación de 8v a 15v. Se puede alimentar con los 12v de la fuente que tenemos ahora.
> Valor de salida de 1v a 5v que se puede leer con Arduino Mega
> Diámetro de la entrada y salida 22mm
> 	Ref digikey 480-3095-ND



Conexión:

1. NC
2. V
3. VCC
4. Vout