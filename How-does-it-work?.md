Pensando como podría colaborar mientras nuestros amigos trabajan en el desarrollo de la placa y del entorno, he pensado abrir este hilo para ir contando un poquito de la teoría de la placa y su funcionamiento.
Os animo a poner comentarios y preguntas (y corregidme si algo interpreto mal o olvidara)... gracias y vamos a por el Open Knowledge ("el conocimiento pertenece a la humanidad"... como diría Obijuan)  :-)
No sé si Eladio Delegado, autor de diseño, anda por aquí... esperemos que sí y que nos ayude. Buen trabajo!!! 


## Entorno de desarrollo Hardware

Se está usando el programa KiCad, para el diseño de esquemático y PCB (la placa verde :) ). Software libre y multiplataforma que el buen maker aficionado a la electrónica usa.

### La placa
Este diseño es una placa de evaluación y prototipado... aunque bien podría servir para trabajos finales. Para los arduino adictos, decir que, no necesetia arduino para funcionar, pero que sí podría usar las shields de arduino o incluso trabajar en paralelo con el arduino... pero insisto, no lo necesita.

### La FPGA
Supongo que si estamos aquí, algo sabemos de esto... si queréis hablamos de ellas más tarde.





***

## ETAPA DE ALIMENTACIÓN

Vamos con la parte inicial, la energía para que la placa 'ande'

La placa puede alimentarse desde el USB del PC, desde un Jack de alimentación externo o por ambos. Tenemos una circuitería que controla estas posibilidades y acondiciona las tensiones para las distintas partes del circuito. Vemos muchos Mosfet canal P, casi todos funcionando como interruptores.

#### Etiquetas importantes de la placa:

    J18 es el jack de alimentación externa. entre 6 y 17 voltios. Cuando tengamos la placa podemos medir consumos y documentarlo.

    +5V   Tensión de alimentación para básica.

    +5V_P Tensión de alimentación de los periféricos de la placa

    USB_5V


#### Otras tensiones generadas en la placa (veremos cómo y por quién)
     +3V3
     +1V2






#### Fase 1: Interruptor Mecánico de Power (SW3)
  .Si alimentamos la placa por UBS, este interruptor enciende los periféricos.

  .Si alimentamos por el Jack, enciende y apaga toda la placa.

  .Si tenemos ambas (USB y Jack) preferencia de alimentación por el Jack. interruptor controla la alimentación de los periféricos y si la lógica se alimenta desde el usb o externa.

##### Protección de la entrada

SMAJ bidirecional ([http://www.littelfuse.com/~/media/electronics/datasheets/tvs_diodes/littelfuse_tvs_diode_smaj_datasheet.pdf](datasheet))

Este Zener doble protege la placa de picos de tensión de entrada que nos podrían dañar el resto de placa. 


### Fase 2: Protección contra inversión de polaridad. 


[añadir comentarios de Eladio]



### Fase 3: Interruptor electrónico [Q2]

![](https://drive.google.com/uc?id=0BxV3wT28NKMVdmRIWmJTMmNCTDg)


Tenemos el transistor [Q2] Mosfet canal P. Actúa como interruptor controlado por la tensión Vgs. 
Según características su resistencia en directo Ron es de 18 mOhm para una Vgs de -10 Voltios. (lo que es muy buen parámetro). Eso quiere decir que aunque pase mucha corriente por él no se calienta, porque cae poca tensión al tener poca resistencia, luego disipa poca potencia. 
(recordamos que Potencia es igual a Volt X Intensidad)

Este modelo es muy rápido en conmutación y soporta altas corrientes en directo (up to 11,5 amperios)… ideal para usos tipo puente en H.

Notar que los canal P, trabajan con tensiones negativas, es decir que si Vgs es menor que el valor umbral Vgs (mayor en valor absoluto), el transistor está ON. 

**Vgs th = - 3voltios**



#### Funcionamiento:

.- Si SW3 está en Off, Vgs es 0 voltios (Vs = Vg; no circula corriente ni por la puerta, ni por los diodos  ) y por lo tanto Q2 está OFF.

.- Si SW3 está en On, Vg es casi cero y Vg es la tensión de entrada… luego Vgs es tan negativa como la tensión de entrada. Al ser mayor (en valor absoluto) que Vgs th el Q2 está a ON.

 

Esta etapa consigue que la tensión de entrada pase al punto etiquetado como ‘Power’ o que en este punto no tengamos tensión. (vamos, un interruptor chulo)

 




 
> _**Curiosidades sobre los Mosfet**_

> _Hace poco trabajando con mi amigo Javi en un patinete eléctrico, descubrimos que los patinetes chinos usan en los puentes en H de motores solo mosfet canal N… por qué? Porque son más baratos, mucho más baratos. Prefieren hacer un elevador de tensión para atacar el Canal P de la parte alta del H a poner un canal P._

> _Nosotros en un ejercicio de astucia (copiar a un chino tiene mérito J )  hemos hecho el puente en H con sólo canal N y un elevador de tension para polarizar Vgs. ja ja ja!!!!!!_

> Os dejo la página del proyecto por si queréis haceros uno o ayudarnos a terminar el nuestro.  http://skateelectricospain.com/368-2/#more-368

 

### Fase 4: Comutador entre Power_Externo y Power_USB [Q5]

Redibujo el esquema para ver un poco más claro como funciona.

![](https://drive.google.com/uc?id=0BxV3wT28NKMVc2FiRXVKYURUc0U)

