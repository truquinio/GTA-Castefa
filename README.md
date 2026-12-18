<div align="center">

# 🎮 CASTEFA
### Un mundo abierto inspirado en Castelldefels

**Explorá la ciudad, conducí, completá misiones y descubrí rincones de una Castelldefels reinventada en 3D.**

**By Fede Trucco**

[![Jugar online](https://img.shields.io/badge/%E2%96%B6_JUGAR_ONLINE-111827?style=for-the-badge&logo=githubpages&logoColor=white)](https://truquinio.github.io/GTA-Castefa/)
[![Código fuente](https://img.shields.io/badge/C%C3%93DIGO_FUENTE-24292f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/truquinio/GTA-Castefa)
[![Reportar un problema](https://img.shields.io/badge/REPORTAR_UN_ERROR-ef4444?style=for-the-badge&logo=github&logoColor=white)](https://github.com/truquinio/GTA-Castefa/issues/new)

![Estado](https://img.shields.io/badge/versi%C3%B3n-Classic%20v1.0-16a34a?style=flat-square)
![Tecnología](https://img.shields.io/badge/3D-Three.js-111827?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Navegador-2563eb?style=flat-square)
![GitHub Stars](https://img.shields.io/github/stars/truquinio/GTA-Castefa?style=flat-square)
![GitHub last commit](https://img.shields.io/github/last-commit/truquinio/GTA-Castefa?style=flat-square)

**[Jugar](https://truquinio.github.io/GTA-Castefa/) · [Cómo jugar](#-cómo-jugar) · [Características](#-qué-incluye) · [Tecnología](#-tecnología) · [Proyecto](#-sobre-el-proyecto)**

</div>

---

## 📸 Gameplay

<div align="center">

[![CASTEFA Classic — conducción por el Passeig Marítim al atardecer](assets/castefa-gameplay.webp)](https://truquinio.github.io/GTA-Castefa/)

*Captura real del juego: Passeig Marítim, conducción en tercera persona y primera misión.*

</div>

## 🌊 Bienvenido a CASTEFA

**CASTEFA Classic** es un prototipo de videojuego de mundo abierto para navegador, inspirado en la ciudad de **Castelldefels (Barcelona)**. Reinterpreta su entorno como un pequeño sandbox tridimensional: exploración urbana, conducción, tráfico, misiones y una atmósfera mediterránea.

La idea es sencilla: **abrir una pestaña y entrar directamente al juego**. Sin instalaciones, cuentas ni descargas adicionales de software.

> [!IMPORTANT]
> **Esto es un videojuego, no una réplica cartográfica exacta.** La ciudad de la versión *Classic* se construye con un escenario 3D estilizado y generado por procedimientos. Algunos nombres y puntos de interés proceden de datos geográficos, pero la red de calles, las distancias, los edificios y la ubicación jugable de los elementos son aproximaciones creativas.

## 🚀 Empezar a jugar

<div align="center">

### **[▶ ABRIR CASTEFA EN EL NAVEGADOR](https://truquinio.github.io/GTA-Castefa/)**

*Se recomienda utilizar un navegador moderno con WebGL y aceleración gráfica.*

</div>

**Alternativa local:** descargá [`index.html`](./index.html) y abrilo con un navegador compatible. La versión Classic concentra el código del juego y la biblioteca Three.js en un único documento HTML.

> [!NOTE]
> El botón abre el sitio configurado en GitHub Pages. Si se muestra la documentación del repositorio en lugar del juego, el despliegue de Pages todavía requiere revisión; **el enlace por sí solo no acredita que el juego esté operativo**.

## 🎯 Qué incluye

| Experiencia | Detalle |
|:--|:--|
| 🌇 **Mundo abierto 3D** | Ciudad costera ficticia inspirada en Castelldefels y su entorno. |
| 🚗 **Conducción** | Vehículos controlables, velocidad, frenado y turbo. |
| 🚶 **Exploración a pie** | Posibilidad de subir y bajar del vehículo. |
| 🗺️ **Mapa y minimapa** | Orientación durante el recorrido y consulta del plano recreado. |
| 📸 **Misiones** | Seis objetivos encadenados: cámara, estación, Ànec Blau, canal, Castell y playa. |
| 🚦 **Vida urbana** | Tráfico y sistemas de interacción propios del prototipo. |
| 🎨 **Personalización** | Cambio de pintura del vehículo mediante el sistema de dinero del juego. |
| 📱 **Controles táctiles** | Botones en pantalla para dispositivos con entrada táctil. |

<details>
<summary><b>📍 Ver la ruta de misiones</b></summary>

1. Recogé la cámara.
2. Fotografiá la estación.
3. Realizá la entrega en Ànec Blau.
4. Llegá al canal.
5. Subí al Castell.
6. Regresá a la playa.

*Los objetivos pertenecen al escenario jugable y no deben interpretarse como coordenadas precisas del municipio.*

</details>

## 🎮 Cómo jugar

| Tecla / control | Acción |
|:--:|:--|
| `W A S D` o `↑ ↓ ← →` | Moverse o conducir |
| `Shift` | Turbo |
| `Espacio` | Frenar |
| `F` | Subir / bajar del vehículo |
| `M` | Abrir / cerrar el mapa |
| `C` | Cambiar la cámara |
| `G` | Cambiar la pintura del vehículo |
| `R` | Rescatar el vehículo |
| `E` | Acción de fotografía cuando está disponible |

**En móvil o tablet:** utilizá los botones táctiles que aparecen en la interfaz.

## 🛠️ Tecnología

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

</div>

- **HTML, CSS y JavaScript:** interfaz y lógica de juego.
- **Three.js / WebGL:** renderizado de la escena 3D.
- **Geometría procedural:** calles, edificios y parte del mobiliario urbano simplificados.
- **GitHub Pages:** alojamiento web estático del proyecto.

### Estructura del repositorio

```text
GTA-Castefa/
├── index.html    # Juego Classic completo
└── README.md     # Presentación y documentación
```

No necesitás ejecutar `npm install` ni montar un servidor de aplicaciones para explorar la versión Classic.

## 🧭 Sobre el proyecto

CASTEFA nace como una **interpretación jugable de Castelldefels** y como experimento de visualización urbana interactiva. Está relacionado conceptualmente con trabajos de SIG (Sistemas de Información Geográfica) y visualización territorial del autor, pero **el juego Classic no es un gemelo digital ni representa con precisión la cartografía oficial**.

### Classic y evolución realista

| CASTEFA Classic · v1.0 | Evolución realista · proyecto independiente |
|:--|:--|
| Escenario compacto y estilizado | Calles y edificios derivados de cartografía real |
| Jugabilidad actual conservada | Integración geográfica más rigurosa |
| Un solo archivo HTML | Arquitectura por componentes y datos |
| Disponible en este repositorio | Desarrollo separado para proteger la versión original |

La futura versión realista se plantea como **otro proyecto**, sin sustituir ni borrar esta edición.

## 🗺️ Fuentes y atribuciones

- [OpenStreetMap](https://www.openstreetmap.org/copyright): nombres y referencias de puntos de interés; datos sujetos a **ODbL**, cuando correspondan.
- [Three.js](https://threejs.org/): biblioteca de renderizado 3D. El archivo del juego incluye su aviso de licencia **MIT**.

Los elementos escénicos, nombres comerciales y localizaciones de esta experiencia pueden haber sido simplificados o reimaginados con fines lúdicos. **No se debe utilizar el juego como herramienta de navegación, inventario municipal o fuente oficial de datos.**

### Autoría y licencia

**CASTEFA — By Fede Trucco.** Proyecto personal y experimental.

El código de terceros conserva sus correspondientes avisos de licencia. **No se ha publicado una licencia general para el código propio del videojuego**; que un repositorio sea público no significa que todo su contenido esté licenciado para reutilización sin restricciones.

## 🤝 Comentarios y mejoras

¿Encontraste un error o tenés una propuesta? Podés abrir una [incidencia](https://github.com/truquinio/GTA-Castefa/issues/new) o consultar las [incidencias existentes](https://github.com/truquinio/GTA-Castefa/issues).

Si querés seguir la evolución, podés marcar el repositorio con una **estrella** en GitHub.

---

<div align="center">

**Hecho para explorar, experimentar y disfrutar de una Castefa imaginada en 3D.**

**© 2026 Fede Trucco · CASTEFA Classic**

[![Volver arriba](https://img.shields.io/badge/%E2%86%91_VOLVER_ARRIBA-111827?style=for-the-badge)](#-castefa)

</div>
