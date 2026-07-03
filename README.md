# Aplicaciones en Python: Sistema de Tickets y Ta-Te-Ti

Este repositorio contiene dos proyectos desarrollados en Python enfocados en la interactividad por consola: un sistema de gestión y almacenamiento de tickets, y el clásico juego del Ta-Te-Ti contra la máquina.

---

## 1. Sistema de Gestión de Tickets (`tickets.py`)

Esta aplicación interactiva simula un entorno de soporte técnico que permite administrar reportes de usuarios utilizando menús visuales en la consola.

### Funcionamiento de la App
* **Estructura del Menú Principal:** Al iniciar, ofrece un control de navegación con un bloque `match/case` para seleccionar entre generar un nuevo ticket, consultar uno existente o salir del sistema de forma segura.
* **Generación de Tickets:** Solicita dinámicamente al usuario información clave (Nombre, Sector, Asunto y Mensaje) y le asigna un identificador único aleatorio numérico de cuatro dígitos.
* **Almacenamiento Persistente:** Centraliza toda la información recolectada en un único archivo estructurado llamado `tickets_guardados.json`. Cada vez que se crea un nuevo registro, el programa comprueba si el archivo ya existe para leer los datos previos, adjunta el nuevo ticket sin perder el historial y vuelve a guardar el diccionario completo.
* **Consulta de Datos:** Permite ingresar un número de ticket para buscarlo. La aplicación verifica si el archivo general existe y si la clave ingresada se encuentra dentro del JSON; en caso de éxito, despliega prolijamente el contenido almacenado, y si no, advierte con un mensaje de error controlado sin romper la ejecución.

---

## 2. Juego del Ta-Te-Ti (`tateti.py`)

Una versión digital por consola del popular juego tres en línea, donde el usuario (Jugador 1 con la "X") compite de forma interactiva contra la computadora (Jugador 2 con la "O").

### Funcionamiento de la App
* **Inicialización y Azar:** El programa genera un tablero numerado del 1 al 9 y utiliza selección aleatoria para determinar de manera justa qué jugador inicia la partida.
* **Representación del Tablero:** Cuenta con una función gráfica que actualiza y dibuja dinámicamente la cuadrícula en la consola tras cada jugada, reemplazando los números de referencia por las marcas "X" u "O".
* **Lógica de Turnos e Inteligencia Artificial:**
  * **Jugador Humano:** Introduce por consola el número de casillero donde desea posicionarse. El sistema remueve dicho casillero de las opciones disponibles.
  * **Máquina:** Ejecuta sus decisiones seleccionando al azar uno de los casilleros que continúan vacíos dentro de una lista de movimientos disponibles, impidiendo así que pise jugadas anteriores.
* **Validación de Victoria:** Después de cada jugada se evalúa el estado del tablero mediante una condición lógica que analiza las ocho combinaciones ganadoras posibles (tres líneas horizontales, tres verticales y dos diagonales). Si se detecta una coincidencia, interrumpe el ciclo y declara al ganador; de lo contrario, al agotarse los turnos, define la partida como un empate.