# 📋 Gestor de Tareas - Proyecto Formativo SENA

**Programa:** Técnico en Programación de Software (Código: 3315656)
**Proyecto:** Construcción de software integrador de tecnologías orientadas a servicios
**Fase:** Ejecución
**Competencia:** Desarrollar la solución de software según diseño y metodologías de desarrollo

---

## 🧭 ¿De qué va todo esto?

Imagina que estás en una oficina y necesitas organizar las tareas de tu equipo. Podrías usar papel y lápiz, pero ¿qué pasa cuando trabajan 20 personas desde distintas ciudades? Ahí es donde entra la tecnología.

Este proyecto nace de esa necesidad real: **crear una aplicación web que permita gestionar tareas de forma dinámica**, conectándose con un servidor para guardar, consultar, modificar y eliminar información, todo sin recargar la página. Como en la vida real: abres una app, ves tus tareas, agregas una nueva, editas algo que cambió, eliminas lo que ya no sirve.

A lo largo de este proceso formativo, hemos construido paso a paso una solución completa, partiendo desde los fundamentos hasta llegar a un producto profesional con buenas prácticas de desarrollo.

---

## 🧱 ¿Qué aprendimos en el camino?

### 1. API y Verbos HTTP — El idioma de las aplicaciones

Las aplicaciones no se hablan entre sí como las personas. Necesitan un "idioma" común, reglas claras para entenderse. Ese idioma son las **API RESTful** y los **verbos HTTP**:

| Operación | Verbo HTTP | ¿Qué hace? |
|-----------|-----------|------------|
| **Crear** | `POST` | Envía datos nuevos al servidor |
| **Listar** | `GET` | Pide información al servidor |
| **Actualizar** | `PUT / PATCH` | Modifica datos existentes |
| **Eliminar** | `DELETE` | Borra datos del servidor |

Cada vez que haces clic en "Guardar tarea", tu navegador le está diciendo al servidor: _"Oye, guarda esto"_, usando estos verbos. El servidor responde, y la página se actualiza solita.

### 2. DOM — Cuando la página cobra vida

Antes del DOM, las páginas web eran como un cartel pegado en la pared: lo que ves es lo que hay, y si quieres cambiarlo, tienes que reemplazar todo el cartel.

El **DOM (Document Object Model)** es lo que permite que una página web reaccione. El navegador convierte el HTML en un árbol de objetos, y JavaScript puede trepar por ese árbol para:

- Encontrar elementos (`getElementById`, `querySelector`)
- Escuchar al usuario (clics, escritura, envíos de formularios)
- Crear o destruir elementos sobre la marcha
- Actualizar la pantalla sin recargar

En nuestro proyecto, cada vez que agregas una tarea, JavaScript la crea como un nuevo elemento HTML y la mete en la lista. Todo en tiempo real.

### 3. CRUD — El ciclo de vida de los datos

**CRUD** no es una palabra inventada, son las cuatro operaciones básicas que cualquier sistema necesita:

- **C**reate (Crear) — Registrar una nueva tarea
- **R**ead (Leer) — Ver las tareas existentes
- **U**pdate (Actualizar) — Editar una tarea
- **D**elete (Eliminar) — Borrar una tarea

Piénsalo así: cuando usas WhatsApp, creas mensajes, lees los que te llegan, editas uno si te equivocaste, y eliminas los que no quieres. Es CRUD puro, solo que no lo llamas así.

Nuestra aplicación hace exactamente eso, pero con tareas y conectándose a una API real.

### 4. Modularización — No poner todos los huevos en la misma cesta

A medida que el proyecto crece, tener todo el código en un solo archivo se vuelve un caos. Por eso aprendimos a **modularizar** con ES Modules (`import` / `export`):

```
📁 src/
├── 📄 app.js          → Punto de entrada
├── 📄 api.js          → Comunicación con el servidor
├── 📄 dom.js          → Manipulación de la interfaz
├── 📄 notifications.js → Mensajes para el usuario
├── 📄 filters.js      → Filtros y búsquedas
├── 📄 export.js       → Exportar datos
└── 📄 utils.js        → Funciones auxiliares
```

Cada módulo tiene una responsabilidad única. Si algo falla, sabes exactamente dónde mirar. Si necesitas agregar una función nueva, no tocas lo que ya funciona.

### 5. Vite — El ayudante de construcción

Escribir código moderno con módulos está muy bien, pero en producción necesitas que todo esté optimizado. **Vite** hace ese trabajo:

- **`npm run dev`** → Entorno de desarrollo con recarga instantánea
- **`npm run build`** → Genera una versión optimizada para producción
- **`npm run preview`** → Prueba la versión final antes de publicar

Además, nos permitió instalar librerías externas con npm, usar variables de entorno y mantener todo organizado bajo `src/`.

### 6. Git y trabajo colaborativo — Como en un equipo real

Ningún desarrollador trabaja solo. Aprendimos a:

- Hacer **fork** del repositorio principal
- Trabajar en **ramas independientes** (cada quien con su funcionalidad)
- Hacer **commits descriptivos** (`feat: agrega filtro por estado`)
- Abrir **Pull Requests** con documentación clara
- Esperar revisión antes de integrar cambios

Esto no es un adorno: es exactamente cómo se trabaja en la industria.

---

## 🚀 Funcionalidades del proyecto

### Versión base
- ✅ Buscar usuario por documento
- ✅ Registrar tareas asociadas a un usuario
- ✅ Listar tareas dinámicamente
- ✅ Validación de formularios
- ✅ Mensajes de éxito, error e información

### Versión completa (CRUD)
- ✅ **Ver** todas las tareas del usuario
- ✅ **Crear** nuevas tareas con validación
- ✅ **Editar** tareas existentes
- ✅ **Eliminar** tareas con confirmación
- ✅ Retroalimentación constante al usuario
- ✅ Sin recarga de página

### Versión modular (mejoras)
- ✅ **Filtro avanzado** por estado y usuario
- ✅ **Ordenamiento** por fecha, nombre o estado
- ✅ **Sistema de notificaciones** reutilizable
- ✅ **Exportación** a JSON descargable
- ✅ Separación estricta de responsabilidades
- ✅ ES Modules sin variables globales

### Versión profesional (Vite)
- ✅ Empaquetado con Vite
- ✅ Variables de entorno (` desarrollo` vs ` producción`)
- ✅ Dependencias gestionadas con npm
- ✅ Build optimizado para producción
- ✅ Versionado con Git Tag (v2.1)

---

## 🛠️ Tecnologías utilizadas

| Tecnología | ¿Para qué? |
|-----------|------------|
| **Vanilla JavaScript** | Lógica de la aplicación |
| **HTML5 + CSS3** | Estructura y estilos |
| **Fetch API** | Comunicación con el servidor |
| **JSONPlaceholder** | API de pruebas |
| **ES Modules** | Organización del código |
| **Vite** | Empaquetado y desarrollo |
| **Git + GitHub** | Control de versiones |

---

## 📦 Estructura del proyecto

```
📁 proyecto-tareas/
├── 📁 src/
│   ├── 📄 app.js              # Punto de entrada
│   ├── 📄 api.js               # Módulo de comunicación HTTP
│   ├── 📄 dom.js               # Manipulación del DOM
│   ├── 📄 notifications.js     # Sistema de notificaciones
│   ├── 📄 filters.js           # Filtros y ordenamiento
│   ├── 📄 export.js            # Exportación de datos
│   ├── 📄 utils.js             # Utilidades generales
│   └── 📁 styles/
│       └── 📄 main.css         # Estilos de la aplicación
├── 📄 index.html               # Página principal
├── 📄 package.json             # Dependencias y scripts
├── 📄 vite.config.js           # Configuración de Vite
└── 📄 README.md                # Este archivo
```

---

## 🧠 ¿Qué hay detrás de cada funcionalidad?

### Cuando escribes un título y haces clic en "Guardar tarea"...

1. JavaScript **captura el evento** del formulario (sin recargar la página)
2. **Valida** que el campo no esté vacío
3. Arma un objeto JSON con los datos
4. Usa `fetch()` con método **POST** para enviarlo a la API
5. La API responde con un código **201** (creado)
6. JavaScript **crea un nuevo elemento** en el DOM y lo agrega a la lista
7. Aparece una **notificación** diciendo "Tarea creada exitosamente"

Eso, que parece mágico, es en realidad una coreografía bien ensayada entre el DOM, la API, los eventos y JavaScript.

---

## 👥 Trabajo en equipo

Este proyecto se desarrolló de forma colaborativa:

1. Cada integrante trabajó en **su propia rama**
2. Cada funcionalidad nueva se entregó mediante **Pull Request**
3. Cada PR incluyó: descripción, módulos afectados y justificación técnica
4. Los commits fueron **descriptivos** (`feat:`, `refactor:`, `fix:`)
5. Se evitó trabajar directamente sobre la rama principal

---

## 📈 ¿Qué logramos con todo esto?

- Una aplicación web **funcional** que gestiona tareas de principio a fin
- Código **organizado** que cualquier compañero puede entender y mantener
- Una **arquitectura modular** que permite agregar funcionalidades sin romper lo existente
- Un flujo de trabajo **profesional** con Git, ramas y Pull Requests
- Una versión **optimizada** lista para producción con Vite

Pero más importante: aprendimos que el desarrollo de software no es solo escribir código, es **resolver problemas reales** con herramientas bien entendidas y buenas prácticas.

---

## 📚 Referencias

- [MDN Web Docs - Fetch API](https://developer.mozilla.org/es/docs/Web/API/Fetch_API)
- [MDN Web Docs - DOM](https://developer.mozilla.org/es/docs/Web/API/Document_Object_Model)
- [MDN Web Docs - Métodos HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Methods)
- [MDN Web Docs - Validación de formularios](https://developer.mozilla.org/es/docs/Learn/Forms/Form_validation)
- [JSONPlaceholder](https://jsonplaceholder.typicode.com)
- [Vite - Guía oficial](https://vitejs.dev/guide/)

---

*Proyecto formativo SENA - Centro de formación - 2026*
# .github
# .github
