# MathWordle — Juego de ecuaciones matemáticas

Juego de escritorio inspirado en Wordle, desarrollado en Java. El objetivo es descubrir una ecuación matemática oculta mediante intentos y retroalimentación visual.

En cada intento, el jugador propone una ecuación y recibe indicaciones mediante colores que muestran qué números u operadores están en la posición correcta, cuáles pertenecen a la solución y cuáles no forman parte de ella.

## Tecnologías

- **Java:** implementación de la lógica del juego.
- **JavaFX:** desarrollo de la interfaz gráfica.
- **Maven:** gestión de dependencias y configuración del proyecto.
- **JUnit:** pruebas unitarias.

## Arquitectura MVC

El proyecto implementa el patrón **Modelo-Vista-Controlador (MVC)** para separar la lógica del juego, la interfaz gráfica y la gestión de las interacciones.

| Componente | Responsabilidad |
|---|---|
| Model | Generación de ecuaciones, lógica matemática y verificación de intentos. |
| View | Interfaz gráfica desarrollada con JavaFX y presentación de la retroalimentación visual. |
| Controller | Gestión de las interacciones, validación de intentos y comunicación entre modelo y vista. |

## Estructura del proyecto

La organización del código sigue la separación MVC mediante paquetes independientes:

```text
PYT-PRACTICAS/
├── proyecto/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/
│   │   │   │       └── juegomatematico/
│   │   │   │           ├── controller/
│   │   │   │           ├── model/
│   │   │   │           └── view/
│   │   │   └── resources/
│   │   └── test/
│   │       └── java/
│   │           └── com/
│   │               └── juegomatematico/
│   │                   └── model/
│   └── pom.xml
├── DIAGRAMA CLASES UPDATE.png
├── DIAGRAMA FLUJO1.jpeg
├── DIAGRAMA FLUJO2.jpeg
├── Documentacion Interfaz Grafica.docx
├── PruebaDeJuego.mp4
└── README.md
```

### Organización por paquetes

- `controller/`: controla las interacciones del jugador, valida los intentos y actualiza la interfaz.
- `model/`: contiene la lógica matemática, la generación aleatoria de ecuaciones y la verificación de intentos.
- `view/`: contiene la interfaz gráfica y los elementos visuales del juego.
- `src/test/`: contiene las pruebas unitarias de la lógica del modelo.

## Reglas matemáticas

La ecuación utiliza una estructura fija:

`A + B * C - D = X`

- Operadores permitidos: suma (`+`), resta (`-`) y multiplicación (`*`).
- Valores numéricos entre 1 y 12.
- La solución debe respetar el resultado de la operación matemática.

## Implementación y pruebas

La implementación documentada incluye `GeneradorEcuaciones.java`, encargado de generar ecuaciones aleatorias que cumplen las reglas establecidas.

Las pruebas unitarias con JUnit verifican:

- Generación de ecuaciones válidas.
- Correspondencia entre la expresión matemática y su resultado.
- Valores numéricos dentro del rango permitido.

## Documentación y recursos

El repositorio incluye recursos complementarios para comprender el diseño y funcionamiento del proyecto:

- Diagrama de clases.
- Diagramas de flujo.
- Documentación de la interfaz gráfica.
- Video de prueba de la aplicación.

## Ejecución

**Requisitos:**
- JDK compatible con la versión configurada en el proyecto.
- Maven.

Desde la carpeta `proyecto/`, ejecutar:

```bash
mvn clean test
```

Para iniciar la aplicación, utilizar la configuración JavaFX definida en el `pom.xml`.

## Contexto

Proyecto académico desarrollado en equipo, enfocado en la aplicación de Java, JavaFX, programación orientada a objetos, arquitectura MVC y pruebas unitarias.
