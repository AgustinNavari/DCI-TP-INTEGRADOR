# Propuesta del trabajo integrador

## Shield de motor paso a paso para Arduino Nano ESP32

- **Autor:** Agustín Navari
- **Asignatura:** Diseño de Circuitos Impresos — CESE / FIUBA
- **Cursada:** octubre–diciembre de 2026
- **Tipo de trabajo:** adaptación de un circuito de referencia

## 1. Circuito de referencia

Se toma como referencia el módulo de Pololu TB67S249FTG Stepper Motor Driver Carrier - Full Breakout (PN 2973), basado en el integrado Toshiba TB67S249FTG. La placa permite controlar un motor paso a paso bipolar mediante señales de paso y dirección, con ajuste de corriente y opciones de configuración mediante jumpers.

[Enlace original: Pololu, PN 2973](https://www.pololu.com/product/2973)

El esquema publicado por Pololu es compartido por los módulos TB67S249FTG y TB67S279FTG. Para este proyecto se seleccionó la variante TB67S249FTG. El modelo compacto 3096 se consultó como referencia complementaria.

## 2. Propuesta de adaptación

La propuesta consiste en desarrollar una placa que aloje un Arduino Nano ESP32 y el driver, conservando la función principal del módulo original y adaptando su interfaz mecánica y eléctrica para trabajar como shield. Esto implica las siguientes consideraciones:

- Incorporar dos zócalos hembra de 15 pines para montar el Arduino Nano ESP32 y un conector de expansión para acceder a sus pines.
- Conectar directamente ENABLE, CLK y CW/CCW al microcontrolador y disponer de jumpers para las funciones opcionales y los ajustes de configuración.
- Utilizar las entradas del driver compatibles con lógica de 3,3 V. Mantener las salidas de diagnóstico con pull-up a 5 V en un conector independiente, sin conexión directa a los GPIO del microcontrolador.
- Conservar la protección de entrada, el desacoplamiento y el ajuste de corriente del circuito de referencia. Adoptar 24 V como alimentación prevista del motor y una entrada independiente para alimentar el microcontrolador a través de su pin de VIN, que admite una entrada de entre 7 y 21 V.
- Desarrollar el PCB en KiCad con componentes SMD y conectores pasantes según corresponda.

El alcance incluye esquemático, selección y asociación de huellas, posicionamiento, ruteo y documentación.

## 3. Imágenes de la placa original

Las siguientes imágenes corresponden al módulo original de Pololu y se incluyen como referencia del circuito original.

| Vista superior | Vista inferior con dimensiones (en pulgadas) |
| --- | --- |
| <img src="Pololu_2973_vista_superior.jpg" alt="Vista superior del módulo Pololu 2973" width="300"> | <img src="Pololu_2973_vista_inferior.jpg" alt="Vista inferior del módulo Pololu 2973 con dimensiones en pulgadas" width="300"> |

[Enlace a la galería del producto original](https://www.pololu.com/product/2973/pictures)

## 4. Documentación original

[Enlace a los recursos oficiales del módulo](https://www.pololu.com/product/2973/resources)

Archivos originales incluidos en esta carpeta:

- [Esquemático original en PDF](Pololu_2973_esquematico_original.pdf).
- [Plano de dimensiones original en PDF](Pololu_2973_dimensiones_original.pdf).

## 5. Esquemático del circuito original

![Esquemático original de Pololu para TB67S279FTG y TB67S249FTG](Pololu_2973_esquematico.png)

Figura 3. Esquemático publicado por Pololu para la familia TB67S279FTG / TB67S249FTG.

[Enlace al esquemático original de Pololu](https://www.pololu.com/file/0J1524/tb67s2x9ftg-stepper-motor-driver-carrier-schematic.pdf)
