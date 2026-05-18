# Proyecto: Carrito Seguidor de Lineas con Interfaz Web

## Descripcion General
Este proyecto consiste en el desarrollo del codigo de control para un carrito seguidor de lineas utilizando un microcontrolador ESP32. El sistema incorpora un servidor web local (Access Point) que permite monitorear y controlar el vehiculo de manera remota a traves de una interfaz web.

Este repositorio corresponde a la entrega para la evaluacion T2 del curso de Electronica Digital.

## Caracteristicas Principales
- **Modo Automatico:** Algoritmo de seguimiento de linea basico utilizando dos sensores infrarrojos.
- **Modo Manual:** Control de direccion (Adelante, Atras, Izquierda, Derecha, Parar) desde el navegador.
- **Control de Potencia:** Modulacion por ancho de pulso (PWM) ajustable en tiempo real para regular la velocidad de los motores.
- **Interfaz Web:** Panel de control responsivo servido directamente desde el microcontrolador.
- **Modo Access Point:** El ESP32 genera su propia red inalambrica para facilitar la conexion sin requerir internet.

## Componentes de Hardware
- Microcontrolador ESP32
- Modulo Puente H L298N
- 2x Motores DC con motorreductor
- 2x Sensores Infrarrojos TCRT5000
- Chasis y ruedas
- Fuente de alimentacion adecuada para motores y ESP32

## Configuracion de Pines

### Control de Motores (PWM)
- IN1 (Motor Izq Adelante): Pin 13
- IN2 (Motor Izq Atras): Pin 15
- IN3 (Motor Der Adelante): Pin 14
- IN4 (Motor Der Atras): Pin 2

### Entradas de Sensores
- Sensor Izquierdo: Pin 12
- Sensor Derecho: Pin 0

## Instrucciones de Uso
1. **Compilacion:** Utiliza el IDE de Arduino configurado para la placa ESP32.
2. **Carga:** Suban el programa principal `CODIGO_CARRITO_LINEAS.ino` al ESP32.
3. **Conexion:** Busca en tu telefono o computadora la red WiFi "ESP32_Carrito" y conectate con la contrasena "password123".
4. **Control:** Abre un navegador web e ingresa a la direccion IP asignada (por defecto suele ser 192.168.4.1, verificalo en el Monitor Serie al encender el dispositivo).

*Trabajo desarrollado para la evaluacion T2 - Electronica Digital.
Los conceptos aplicados incluyen lectura de senales digitales, uso avanzado de temporizadores para generacion de PWM (ledcWrite), logica de control de hardware y comunicacion cliente-servidor embebida*