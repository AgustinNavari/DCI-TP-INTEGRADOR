# Shield de motor paso a paso para Arduino Nano ESP32

Trabajo práctico integrador de la asignatura Diseño de Circuitos Impresos de la especialización en sistemas embebidos (FIUBA).

- **Autor:** Agustín Navari
- **Cursada:** octubre–diciembre de 2026
- **Driver:** Toshiba TB67S249FTG
- **Plataforma:** Arduino Nano ESP32
- **Versión del diseño:** 1.0

## Descripción y objetivo

El proyecto consiste en el diseño de una placa para controlar un motor paso a paso bipolar mediante un Arduino Nano ESP32, utilizando el driver TB67S249FTG.

El diseño toma como referencia el módulo Pololu 2973 y adapta sus interfaces al formato de una placa portadora para el Nano ESP32. Incluye dos conectores hembra de 15 posiciones para alojar el módulo y un conector adicional de 2 × 15 que permite acceder a sus pines.

El objetivo es desarrollar el esquemático, seleccionar los componentes y diseñar el PCB, contemplando los requisitos eléctricos, térmicos, mecánicos y de fabricación.

## Vista 3D del PCB

![Vista 3D del shield para Arduino Nano ESP32](doc/imagenes/pcb_3d.webp)

Vista del diseño en KiCad, con los componentes de la cara superior, los zócalos para montar el Arduino Nano ESP32 y el conector de expansión.

## Características del diseño

- Alimentación del motor de 24 V nominales.
- Alimentación del Nano mediante USB o una entrada externa independiente.
- Protección contra inversión de polaridad en la alimentación del motor.
- Control del motor mediante las señales CLK (STEP), CW/CCW (DIR) y ENABLE.
- Configuración de funciones del driver mediante jumpers.
- Conexión opcional de señales de configuración al Nano.
- Ajuste del límite de corriente mediante potenciómetro.
- Conector independiente para las salidas de diagnóstico.
- PCB de dos capas, de 93 × 58 mm, previsto para cobre de 1 oz (aproximadamente 35 µm) y espesor de placa de 1,6 mm.
- Componentes montados sobre la cara superior y serigrafía de un solo lado.
- Tres fiduciales para montaje automático y cuatro agujeros de sujeción.

## Interfaz con el Arduino Nano ESP32

Las entradas de control del driver admiten las señales de lógica de 3,3 V del Nano ESP32.

Las señales CLK (STEP), CW/CCW (DIR) y ENABLE se conectan directamente al microcontrolador. Otras funciones pueden conectarse mediante jumpers, permitiendo liberar esos pines cuando no se utilizan para controlar el driver.

Los pines del microcontrolador también se encuentran disponibles en un conector de expansión. Los pines conectados permanentemente al driver comparten su función con este conector y no quedan disponibles como señales independientes.

Las salidas de diagnóstico MO, LO1 y LO2 utilizan resistencias de pull-up a la alimentación interna de 5 V del driver. Se exponen en un conector independiente.

La alimentación VCC generada por el driver Toshiba se utiliza únicamente para el circuito del driver y su configuración.

## Alimentación

La placa dispone de entradas separadas para la alimentación del motor y del Nano ESP32.

- **Motor:** entrada de 24 V nominales, con protección contra inversión de polaridad.
- **Nano:** alimentación mediante USB o una fuente externa regulada de 9–12 V conectada a su entrada VIN a través de un diodo de protección.

## Estructura del repositorio

- **doc/**: propuesta, imagen 3D y documentación propia del diseño.
- **info/**: hojas de datos y documentación de referencia de terceros.
- **pcb/**: proyecto KiCad y bibliotecas propias de símbolos, huellas y modelos 3D.

La propuesta del trabajo se encuentra en [doc/propuesta/README.md](doc/propuesta/README.md).

## Apertura del proyecto

Abrir el archivo `.kicad_pro` ubicado en el directorio `pcb/` desde el administrador de proyectos de KiCad.

Las bibliotecas y los modelos 3D propios se organizan dentro de `pcb/librerias/`, utilizando rutas relativas al proyecto mediante `${KIPRJMOD}`.

Algunos modelos 3D estándar siguen dependiendo de las bibliotecas instaladas de KiCad. Al abrir el proyecto en otro equipo, se debe comprobar que todas las rutas se resuelvan y que la vista 3D se muestre completa. La consolidación de estos modelos dentro del proyecto queda como mejora pendiente.

Los archivos del proyecto se desarrollan con KiCad 10. Se recomienda utilizar la misma versión principal al trabajar desde distintas computadoras.

## Licencia

Los aportes originales de este proyecto se publican bajo la licencia [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Autor: Agustín Navari.

Los materiales de terceros, incluidos el esquemático y las imágenes de Pololu, las hojas de datos y las bibliotecas, conservan sus respectivas licencias y avisos de autoría.

## Referencias

- [Pololu 2973 — TB67S249FTG Stepper Motor Driver Carrier, Full Breakout](https://www.pololu.com/product/2973)
- [Arduino Nano ESP32 — documentación oficial](https://docs.arduino.cc/hardware/nano-esp32/)
- [Consigna del trabajo práctico integrador](https://github.com/cese-dci/DCI-TP-INTEGRADOR)


