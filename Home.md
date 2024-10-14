## Descripción
**BasicTkinterCalculator** es una calculadora básica desarrollada en Python utilizando la biblioteca Tkinter para la interfaz gráfica de usuario. Permite realizar operaciones matemáticas básicas como:

-Suma

-Resta

-Multiplicación

-División


Además, también incluye una versión web de la calculadora creada con Flask.

## Propósito
El objetivo de este proyecto es ofrecer una herramienta sencilla y accesible para realizar cálculos básicos, sin características adicionales innecesarias. También está diseñado como un recurso educativo para aquellos que desean aprender y experimentar con la biblioteca Tkinter y el desarrollo web básico con Flask.

Cómo Ejecutar el Proyecto
Calculadora de Escritorio
Asegúrate de tener Python instalado en tu sistema. Puedes descargarlo desde [python.org](https://www.python.org/downloads/).

Clona este repositorio en tu máquina local:
> git clone https://github.com/Rayfel2/BasicTkinterCalculator

Navega al directorio del proyecto:
> cd BasicTkinterCalculator

Ejecuta el archivo principal de la calculadora:
> python calculadora.py

Calculadora Web
Instala Python y Flask si no lo has hecho ya. Flask se instala con el siguiente comando:
> pip install Flask

Clona el repositorio y navega al directorio del proyecto:
> git clone https://github.com/Rayfel2/BasicTkinterCalculator
> cd BasicTkinterCalculator

Ejecuta la aplicación web:
> python app.py

Abre tu navegador y accede a http://127.0.0.1:5000 para usar la calculadora web.

## Uso de la Calculadora
La calculadora tiene una interfaz fácil de usar. Solo selecciona los números y la operación que deseas realizar, y el resultado se mostrará automáticamente en la pantalla.

Suma: Introduce dos números y presiona el botón +.

Resta: Introduce dos números y presiona el botón -.

Multiplicación: Introduce dos números y presiona el botón *.

División: Introduce dos números y presiona el botón /.

## Pruebas Unitarias
Este proyecto incluye pruebas unitarias para verificar que las operaciones básicas de la calculadora funcionan correctamente.
Asegúrate de tener Python instalado.

Navega al directorio del proyecto:
> cd BasicTkinterCalculator

Ejecuta el archivo de pruebas:
> python -m unittest test_calculator.py