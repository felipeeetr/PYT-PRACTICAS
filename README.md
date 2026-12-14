# Juego Matemático

Aplicación de escritorio desarrollada en Java que propone un reto matemático inspirado en la mecánica de Wordle. El objetivo es descubrir una ecuación oculta mediante intentos y retroalimentación visual.

## Tecnologías

- **Java:** lógica y generación de ecuaciones.
- **JavaFX:** interfaz gráfica.
- **Maven:** gestión del proyecto y dependencias.
- **JUnit:** pruebas unitarias.

## Arquitectura

El proyecto utiliza el patrón **Modelo-Vista-Controlador (MVC)** para separar la lógica del juego, la interfaz gráfica y el control de las interacciones.

| Componente | Responsabilidad |
|---|---|
| Model | Generación de ecuaciones y lógica matemática. |
| View | Presentación de la interfaz mediante JavaFX. |
| Controller | Gestión de intentos, validaciones e interacción entre modelo y vista. |

## Mecánica del juego

El reto se basa en descubrir una ecuación matemática oculta. La estructura definida utiliza los operadores `+`, `-` y `*`, con números dentro del rango de 1 a 12.

La retroalimentación visual está diseñada para indicar si los números y operadores coinciden con la solución y si se encuentran en la posición correcta.

## Pruebas unitarias

Se implementaron pruebas con JUnit para validar el generador de ecuaciones:

- Generación de ecuaciones válidas.
- Verificación del resultado matemático.
- Validación del rango permitido para los números.

## Estructura del proyecto

```text
PYT-PRACTICAS/
├── proyecto/
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── com/juegomatematico/
│       │   │       ├── controller/
│       │   │       ├── model/
│       │   │       └── view/
│       │   └── resources/
│       └── test/
│           └── java/
│               └── com/juegomatematico/model/
└── README.md
```

## Contexto

Proyecto académico desarrollado en equipo como ejercicio de aplicación de Java, programación orientada a objetos, arquitectura MVC y pruebas unitarias.
