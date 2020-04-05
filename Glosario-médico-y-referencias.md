# [Magnitudes físicas y equivalencias](#mag)
## [Variables de respiradores](#var)
1.  [Frecuencia respiratoria (FR)](#var1)
2. [Peso ideal (Pi)](#var2)
3. [Volumen corriente o tidal (VC o Vt)](#var3)
4. [Volumen por minuto o volumen identidad (VI)](#var4)
5. [Fracción inspirada de O2 (FiO2)](#var5)
6. [SpO2](#var6)
7. [Presión Pico (PIP)](#var7)
8. [Presión Plateau (Pl)](#var8)
9. [Tiempo de respiración](#var9)
10. [Relación Inspiración:Espiración (I:E)](#var10)
11. [Presión positiva al final de la expiración (PEEP)](#var11)
12. [Trigger](#var12)
13. [Presión de soporte (ASV)](#var13)

#### TODO Conceptos pendientes de desarrollo

## Mediciones

14. [De volumen máx. (en caso de control por presión)](#var14)
15. [De presión máx. (en caso de control por volumen)](#var15)
16. [Concentración de O2 inspirado](#var16)
17. [Concentración de CO2 espirado](#var17)
18. [Volumen de entrada y salida (en caso de fugas)](#var18)
19. [Pico de presión](#var19)
20. [Presión meseta / plató](#var20)
21. [PEEP (durante el tiempo de pausa entre espiración y la siguiente inspiración)](#var21)

## Alertas

22. [Por subida / bajada de presión (alarma parametrizada)](#var22)
23. [Por subida / bajada de volumen (alarma parametrizada)](#var23)
24. [Por distensibilidad (compliance)](#var24)
25. [Por diferencia significativa de volumen](#var25)
26. [Por concentración excesiva de O2](#var26)
27. [Por concentración excesiva de CO2](#var27)

## Peligros / Alarmas críticas

28. [Liberación de CO2](#var28)
29. [Subida de presión](#var29)
30. [Bajada de presión](#var30)
31. [Flujo irregular (botella de oxígeno)](#var31)
32. [Distensión abdominal en ventilación no invasiva (no aplica a intubaciones y traqueotomías](#var32)
### [Proyectos similares (electroválvulas)](#proyectos-sim)
### [ Referencias](#fuentes)
### [ Hilos del foro relacionados](#foro)



***

<a name="mag"></a>
## Magnitudes físicas y equivalencias

Equivalencias de magnitudes físicas para cálculos


![](/home/adminmp/.config/Typora/typora-user-images/image-20200328125642655.png)

Columna de Agua:

- 1 cmH2O = 10 mmH20
- 1 cmH20 = 0.07355 mmHg

Columna de Mercurio

- 1 cmHg = 10 mm Hg
- 1 cmHg = 13,595 cmH20

<a name="var"></a>
## Variables de respiradores

*Se incluyen aquí los conceptos, valores, recomendaciones y cálculos de las variables más importantes.* 

<a name="var1"></a>
#### 1. Frecuencia respiratoria (FR) [Respiraciones / minuto]

Es el número de respiraciones por minuto

Rango - 10 a 30 Resp / min

Recomendaciones: 15 resp / min

Observaciones:

- Aumentar el  FR, aumentará el VI (volumen identidad o corriente) eliminando más CO2
- Disminuir el FR aumentar el CO2

Peligro 

¿Cómo se controla / mide?  

Por selección manual en la máquina
<a name="var2"></a>
#### 2. Peso ideal (Pi) [kg]

__:heavy_exclamation_mark: Pi = IMC * Altura^2__

IMC = Pi (kg) / Altura^2 (metros)

IMC adecuado 18,5 y 24.9 

Ejemplo Pi= 23

Se puede obtener de las tablas para el cálculo del IMC conociendo la altura y sexo de la persona. 

![image-20200328125814561](/home/adminmp/.config/Typora/typora-user-images/image-20200328125814561.png)

#### 3. Volumen corriente o tidal (VC o Vt) [ml] 

El **volumen corriente** o **tidal** (Vt) es el volumen de aire que circula entre una inspiración y espiración normal sin realizar un esfuerzo adicional. Es decir el volumen que entra al pulmón en cada respiración completa.

Cálculo

- Pi -> Peso ideal (Pi)  [kg

- :heavy_exclamation_mark: __Vt [ml] = PI [kg] *Coef [ml/kg]__

- - Coef: 	valor de referencia para calcular el Vt, varía según paciente y 	situación.
  - Coef 	- 8  [ml/kg] - ¿durante las 3 primeras horas de conexión??
  - Coef 	= 6  [ml/kg] el resto del tiempo

- Rangos de coef - 4 a 8 ml/kg

- Rangos VC resultante: de 300 ml a 800 ml dependiendo del peso ideal

- Recomendación inicial Vt 500ml  

Cómo se controla / mide - Selección manual en la máquina

- Ejemplo

- - Altura 	de 1.75 m y IMC 23 -> Pi 70,57kg
  - Vt 	= 70,57 * 6 ml/kg = 423 ml

- [Calculadora](https://www.rccc.eu/protocolos/VM-SDRA.html?Sex=1&Ht=174#&ui-state=dialog)

![calculadora](/home/adminmp/.config/Typora/typora-user-images/image-20200328130652796.png)
<a name="var4"></a>
#### 4. Volumen por minuto o volumen identidad (VI) [l/min]

Es el volumen de aire aportado al paciente en 1 minuto

Ejemplo VI =  425 [ml]*15 [resp/min] = 6375 ml = 6,37 ]litros]
 

> Cálculo:  :heavy_exclamation_mark: __VI [l/min]= vc [ml]* FR [respiraciones/min]__

>:question: __¿¿Cómo se controla / mide??? - Controlando VC y FR__


<a name="var5"></a>
#### 5. Fracción inspirada de O2 (FiO2) [%]

Es la proporción de O2 suministrado en el volumen de aire insuflado.Se usa para mantener una buena SpO2 de oxígeno.

Se tenderá a disminuir la FiO2 que el paciente tolere, en caso de mantenerla elevada, se realizará un control analítico adecuado

Rango 21% a 100%

> :heavy_exclamation_mark: **Peligros**: Concentraciones mayores del 60% mantenido más  24 o 48 horas puede ser tóxico.

> :question: ¿¿ Cómo se controla / mide???
>
> ​			Regulando la entrada de oxígeno en la mezcla con un manómetro.
<a name="var6"></a>
#### 6. (SpO2) [%]** 

- [ ] TODO: Desarrollar este apartado
<a name="var7"></a>
#### 7. Presión Pico (PIP) [cm de H2O]

Presión pico máxima que se alcanzada por el equipo para suministrar aire  en la vía aérea del paciente.
Rango: 40 - 50 cm de H2O

> :question: Cómo se controla / mide???
>
>  - [ ] __TODO__: Responder
<a name="var8"></a>
#### 8. Presión Plateau (Pl) [mmHg]

**PI o Presión Plateau**, es la presión que queda en la vía aérea del paciente al final de la inspiración medida tras un tiempo de pausa.

**Recomendación** - Pl < 35mm Hg,para evitar riesgo de barotrauma.

Pl Disminuye al aumentar FR o disminuir VI.

> :question: Cómo se controla / mide???
>
>  - [ ] __TODO__: Responder

![image-20200328131407186](/home/adminmp/.config/Typora/typora-user-images/image-20200328131407186.png)
<a name="var9"></a>
#### 9. Tiempo de respiración

Tiempo que lleva una respiración completa

Tiempo de respiración = Ti + Te 

= (Tiempo de insuflación + Tiempo de pausa) + Tiempo de exhalación

- Tiempo de insuflación: es el tiempo de inspiración donde el respirador aporta un volumen de aire.
- Tiempo de pausa: Es el tiempo que permanece el aire en los pulmones desde que se cierra la entrada de aire. y termina cuando se alcanza la presión de plateau (Pl).

- Tiempo de espiración: Tiempo que se deja salir el aire del paciente

> :question: Cómo se controla / mide???
>
>  - [ ] __TODO__: Responder


 
<a name="var10"></a>
#### 10. Relación Inspiración:Espiración  (I:E) [1:2]

En condiciones normales, la espiración dura el doble que la inspiración (1:2) pero esta relación puede ser modificada o invertida, según las necesidades del paciente. 

La I:E se determina en función de la frecuencia respiratoria y el tiempo de inspiración.



Tiempo de respiración = T.inspiración + T. espiración

> :question: Cómo se controla / mide?
>
> ​		 Seleccionando los tiempo manualmente.

<a name="var11"></a>
####  11. Presión positiva al final de la expiración (PEEP) [mmHg]

Es la presión positiva al final de la expiración para asegurar que siempre quede aire dentro del pulmón después de la expiración. 

Rango: 5 a 20 cmH2O

>:question: ¿Cómo se controla / mide???
>
>	- [ ] __TODO__: Responder

<a name="var12"></a>
####  12. Trigger: 

Actúa como un “disparo” de aire desde el ventilador hacia el paciente, cuando este, intenta iniciar una inspiración. 

Se mide con unos sensores prefijados al ventilador mecánico

Recomendación

- Entre -0,5 y -10 mmHg de normal

- Comenzar con -2 a -3 mmHg de presión negativa

 
<a name="var13"></a>
#### 13. Presión de soporte (ASV) [mmHg]: 

Este parámetro proporciona ayuda al paciente durante la inspiración para que esta sea más profunda y garantice una adecuada oxigenación.

De esta manera el paciente realiza una respiración espontánea, pero tendría un soporte o ayuda en caso de necesidad.



>:question: ¿Cómo se controla?
>
> - [ ] __TODO__: Responder

 

# TODO Conceptos pendientes de desarrollo

### Mediciones:

<a name="var14"></a>
#### 14. De volumen máx. (en caso de control por presión)
<a name="var15"></a>
####  15. De presión máx. (en caso de control por volumen)
<a name="var16"></a>
####  16. Concentración de O2 inspirado
<a name="var17"></a>
####  17. Concentración de CO2 espirado 
<a name="var18"></a>
####  18. Volumen de entrada y salida (caso de fugas)
<a name="var19"></a>
####  19. Pico de presión
<a name="var20"></a>
####  20. Presión meseta / plató
Presión del sistema al final de la inspiración. Es la presión que soportan los alveolos y es la que determina el daño alveolar si la sobrepasamos. No se puede limitar, pero se puede medir. Depende de elasticidad del pulmón (compliancia pulmonar).

< 30 e idealmente < 28 cmH20. Es importante proteger al alveolo pulmonar de la sobredistensión, ya que esto agravaría el problema respiratorio. 

<a name="var21"></a>
#### 21. PEEP (durante tiempo de pausa entre espiración y siguiente inspiración)

### Alertas:
<a name="var22"></a>
####  22. Por subida / bajada de presión (alarma parametrizada).
<a name="var23"></a>
#### 23. Por subida / bajada de volumen (alarma parametrizada).
<a name="var24"></a>
####  24. Por distensibilidad (compliance).
<a name="var25"></a>
#### 25. Por diferencia significativa de volumen.
<a name="var26"></a>
####  26. Por concentración excesiva de O2.
<a name="var27"></a>
#### 27. Por concentración excesiva de CO2.


### Peligros / Alarmas críticas 
<a name="var29"></a>
####  29. Liberación de CO2

​	Existe peligro de acumulación con el paso del tiempo por mala ventilación. ¿Cómo se mide o controla?

<a name="var30"></a>
####  30. Subida de presión

​	Obstrucción 	(mucosa generada por el paciente) - Activa un trigger
<a name="var31"></a>
####  31. Bajada de presió

​	Por desentubado accidental del paciente al moverse - Activa un trigger
<a name="var32"></a>
#### 32. Flujo irregular (botella de oxígeno)

​	Requiere regulador manual externo para corregir fluctuaciones de la botella.
<a name="var33"></a>
#### 33. Distensión abdominal en ventilación no invasiva (no aplica a intubaciones y traqueotomías


 




<a name="proyectos-sim"></a>
# Proyectos similares (electroválvulas)
[Mechanical Ventilator Milano (MVM)](https://www.medrxiv.org/content/10.1101/2020.03.24.20042234v1.full.pdf)

<a name="fuentes"></a>
# Referencias

## Textos fundamentales.
- [Información clínica. E-Vent MIT](https://e-vent.mit.edu/clinical/)

***

- [Modelo 	Jackson Rees - En desuso](https://www.youtube.com/watch?v=3RoxwPFaju8&feature=emb_logo)

- [Tutorial 	para dummies para Ventilación mecánica](https://vimeo.com/397911732)  

- [Definiciones 	y variables en la Ventilación mecánica](https://www.revista-portalesmedicos.com/revista-medica/parametros-ventilacion-mecanica-invasiva/)

- [VENTILACIÓN 	MECÁNICA guía introductoria del  Instituto aragonés de las 	ciencias de la salud](http://www.ics-aragon.com/cursos/enfermo-critico/pdf/02-06.pdf)

- [Draeger 	- guía de bolsillo](https://www.draeger.com/Products/Content/IfU_Oxylog_3000_plus_Pocket_Guide_ES_9066338.pdf)

- [Draeger 	- Curves and Loops in Mechanical Ventilation](https://drive.google.com/file/d/1ybOnkIM5z2EW_fhE_djzF_IHLMivjFy0/view)

- [NXP 	- Ventilator/Respirator Hardware and Software Design Specification](https://www.nxp.com/docs/en/application-note/DRM127.pdf)

- [Combat 	2 respirador de campo](https://combatmedical.com/product/save-ii/)

- [Calculadora 	Peso ideal](https://www.mdcalc.com/ideal-body-weight-adjusted-body-weight)

- [Aplicación 	hospitalaria para Ventilación mecánica con SRAS](https://www.rccc.eu/protocolos/VM-SDRA.html)

- [Apuntes 	de electromedicina](https://www.pardell.es/ventilacion-mecanica.html)

- [Fisiología 	y evolución de la enfermedad en los pacientes intubados](https://foro.coronavirusmakers.org/index.php?p=/discussion/408/fisiologia-y-evolucion-de-la-enfermedad-en-los-pacientes-intubados#latest)

- [PROTOCOLO 	DE VENTILACIÓN MÚLTIPLE CON UN SOLO VENTILADOR PARA SITUACIONES DE 	PANDEMIA/CATÁSTROFE SANITARIA ](https://portal.coiim.es/uploads/files/1272103d8ad60aaa44d221909c1f60f64a9ac636.pdf) 

- [Tutorial 	de ventilación mecánica - Conceptos y programación del equipo](http://www.scielo.org.pe/scielo.php?script=sci_arttext&pid=S1728-59172011000200006#tab7)

- [Rapidly 	Manufactured Ventilator System - Especificaciones del Gob. Británico](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/874279/RMVS001_Rapidly_Manufactured_Ventilator_Specification__PDF.pdf)

- MEDCREAM  

- - [Video 2 de 5 Mechanical Ventilation Explained Clearly by MedCram.com ](https://docs.google.com/document/d/1SJ5mTFBsmFp_bUrmWVpQnVFw484PndMWEUYAWpFIIJ4/edit#) 			

- Sobre el Coronavirus y sus consecuencias (SRAS)
(https://www.cdc.gov/sars/about/fs-sars-sp.html)

### Foro coronavirus makers:

#### Enlaces relacionados con el desarrollo del médico Pancho Cañizo:

1. [Perfil de Pancho](https://foro.coronavirusmakers.org/index.php?p=/profile/Pancho_Cañizo)
2. [PROYECTO PARA EL DESARROLLO DE UN RESPIRADOR ÚTIL EN LA CRISIS DEL 	CORONAVIRUS](https://foro.coronavirusmakers.org/index.php?p=/discussion/145/esquemas-iniciales-para-el-desarrollo-de-un-prototipo#latest)
3. [ESPECIFICACIONES CLÍNICAS DE UN RESPIRADOR ÚTIL EN ESTA CRISIS](https://foro.coronavirusmakers.org/index.php?p=/discussion/44/especificaciones-clinicas-de-un-respirador-util-en-esta-crisis#latest)

#### Enlaces al hilo de Makespace Madrid

- [APOLLO VENTILATOR PROJECT](https://foro.coronavirusmakers.org/index.php?p=/discussion/241/apollo-ventilator-project#latest)