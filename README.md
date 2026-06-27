# 👻 Flappy Ghost

> Mini juego creado como parte de mi aprendizaje con **Kiro**, el entorno de desarrollo con IA de AWS.

---

## 🎮 ¿Qué es este proyecto?

**Flappy Ghost** es un juego tipo *Flappy Bird* donde controlás un fantasmita que debe esquivar caños y sobrevivir el mayor tiempo posible.

Está hecho completamente con **HTML, CSS y JavaScript vanilla** — sin frameworks, sin dependencias, sin servidor. Abrís el archivo y jugás.

### Características

- 👻 Fantasmita animado dibujado con Canvas API
- 🌌 Fondo de cielo nocturno con estrellas
- 🟣 Caños con efecto neon violeta
- 🏆 Puntaje en tiempo real
- 💾 Récord guardado en `localStorage` (persiste entre sesiones)
- 💀 Pantalla de Game Over con opción de reintentar
- ⌨️ Control por Espacio, clic o tap (compatible con móvil)

---

## 🚀 Cómo jugar

1. Cloná o descargá el repositorio
2. Abrí `index.html` en tu navegador
3. Presioná **Espacio**, hacé **clic** o tocá la pantalla para volar
4. Esquivá los caños y superá tu récord

```bash
# No requiere instalación
open index.html   # macOS
start index.html  # Windows
```

---

## 🧠 Contexto de aprendizaje

Este proyecto forma parte de mi exploración de **[Kiro](https://kiro.dev)**, un IDE con IA desarrollado por AWS.

Kiro permite trabajar en dos modos:

| Modo | Descripción |
|------|-------------|
| **Vibe** | Chat conversacional para explorar ideas y generar código rápido |
| **Spec** | Flujo estructurado: requisitos → diseño → tareas de implementación |

En este caso usé el modo **Vibe**: le describí el juego que quería y Kiro generó todo el código en un solo paso, desde el diseño visual hasta la lógica del juego.

### Lo que aprendí

- Cómo formular prompts claros y específicos para obtener resultados listos para usar
- Cómo Kiro toma decisiones de implementación (Canvas API, localStorage, física simple)
- Las diferencias entre dejar que la IA proponga una solución vs. guiarla con requisitos detallados
- Cómo iterar sobre el resultado y pedir ajustes puntuales

---

## 🛠️ Tecnologías

- HTML5 Canvas
- CSS3 (gradientes, sombras, `roundRect`)
- JavaScript ES6+ (sin dependencias externas)

---

## 📁 Estructura

```
flappy-ghost/
└── index.html   # Todo el juego en un único archivo
```

---

## 📝 Notas

El juego fue generado íntegramente por Kiro a partir de este prompt:

> *"Crea un mini juego tipo Flappy Bird con un fantasmita usando solo HTML, CSS y JavaScript. Debe correr en el navegador, tener puntaje, game over y guardar el mejor récord en localStorage."*

El objetivo de este repo no es mostrar un producto terminado, sino documentar el proceso de aprendizaje con herramientas de desarrollo asistidas por IA.

---

*Hecho con 👻 y [Kiro](https://kiro.dev)*
