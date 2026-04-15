# PIA Móviles — React Native (Expo)

> Proyecto Integrador de Aprendizaje (PIA) para la materia de Desarrollo de Aplicaciones Móviles.
> Diseñar y desarrollar una aplicación móvil funcional utilizando **React Native** con **Expo**.

---

## Tabla de contenidos

- [Descripción del proyecto](#descripción-del-proyecto)
- [Requisitos previos](#requisitos-previos)
- [Instalación y configuración](#instalación-y-configuración)
- [Ejecución](#ejecución)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Funcionalidades esperadas](#funcionalidades-esperadas)
- [Tecnologías](#tecnologías)
- [Lineamientos del proyecto](#lineamientos-del-proyecto)
- [Rúbrica de evaluación](#rúbrica-de-evaluación)
- [Penalizaciones](#penalizaciones)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

---

## Descripción del proyecto

Este repositorio contiene el código fuente de una aplicación móvil desarrollada con **React Native (Expo)** como parte del Proyecto Integrador de Aprendizaje (PIA) de la materia de Desarrollo de Aplicaciones Móviles.

La temática de la aplicación es **libre**, y el equipo de trabajo puede ser de hasta **2 personas**.

---

## Requisitos previos

Antes de comenzar, asegúrate de tener instalados los siguientes programas:

| Herramienta | Versión mínima | Enlace |
|---|---|---|
| **Node.js** | 18.x o superior | [nodejs.org](https://nodejs.org/) |
| **npm** o **yarn** | npm 9+ / yarn 1.22+ | Incluido con Node.js / [yarnpkg.com](https://yarnpkg.com/) |
| **Expo CLI** | Última versión | Se instala automáticamente con `npx expo` |
| **Expo Go** (móvil) | Última versión | [App Store](https://apps.apple.com/app/expo-go/id982107779) / [Google Play](https://play.google.com/store/apps/details?id=host.exp.exponent) |

Opcionalmente, para ejecutar en emulador:

- **Android Studio** con un emulador AVD configurado.
- **Xcode** (solo macOS) para el simulador de iOS.

---

## Instalación y configuración

1. **Clonar el repositorio:**

   ```bash
   git clone https://github.com/luzaracelydls/pia-moviles.git
   cd pia-moviles
   ```

2. **Instalar dependencias:**

   ```bash
   npm install
   # o bien
   yarn install
   ```

3. **Configurar variables de entorno** *(si aplica)*:

   Crea un archivo `.env` en la raíz del proyecto con las variables necesarias. Consulta `.env.example` si existe.

---

## Ejecución

Inicia el servidor de desarrollo de Expo:

```bash
npx expo start
```

Esto abrirá el panel de Expo en tu navegador. Desde ahí puedes:

| Opción | Comando / Acción |
|---|---|
| Dispositivo físico | Escanea el código QR con **Expo Go** |
| Emulador Android | Presiona `a` en la terminal |
| Simulador iOS | Presiona `i` en la terminal (solo macOS) |
| Navegador web | Presiona `w` en la terminal |

---

## Estructura del proyecto

A continuación se muestra la estructura de carpetas recomendada para un proyecto Expo con navegación por tabs:

```
pia-moviles/
├── assets/              # Imágenes, fuentes y otros recursos estáticos
├── components/          # Componentes reutilizables de la UI
├── screens/             # Pantallas de la aplicación
├── navigation/          # Configuración de navegación (tabs, stacks)
├── hooks/               # Custom hooks
├── utils/               # Funciones auxiliares y constantes
├── App.js               # Punto de entrada principal
├── app.json             # Configuración de Expo
├── package.json         # Dependencias y scripts
└── README.md            # Este archivo
```

---

## Funcionalidades esperadas

La aplicación debe incluir, como mínimo, las siguientes funcionalidades:

- **Listar elementos** — Mostrar una lista de datos (desde estado local o API).
- **Agregar elementos** — Formulario para crear nuevos registros.
- **Eliminar elementos** — Opción para eliminar registros existentes.
- **Filtrar elementos** — Mecanismo de búsqueda o filtrado sobre la lista.
- **Navegación por tabs** — Estructura de navegación clara usando React Navigation.
- **Manejo de estado** — Uso correcto de `useState` y paso de datos entre componentes.
- **Formularios con validación** — Inputs controlados con validaciones de datos.
- **Integración con API del dispositivo o externa** — Por ejemplo: cámara, notificaciones, ubicación o una API externa (IA, REST, etc.).

---

## Tecnologías

| Categoría | Tecnología |
|---|---|
| Framework | [React Native](https://reactnative.dev/) |
| Plataforma | [Expo](https://expo.dev/) |
| Navegación | [React Navigation](https://reactnavigation.org/) |
| Lenguaje | JavaScript / TypeScript |
| Manejo de estado | `useState`, `useContext` (React Hooks) |

---

## Lineamientos del proyecto

| Aspecto | Detalle |
|---|---|
| **Temática** | Libre |
| **Equipo** | Máximo 2 personas |
| **Framework** | React Native con Expo |
| **Puntuación máxima** | 100 puntos |

---

## Rúbrica de evaluación

### Funcionalidad (40 puntos)

| Nivel | Descripción | Puntos |
|---|---|---|
| Excelente | Lista, agregar, eliminar y filtro funcionan correctamente sin errores | 40 |
| Bueno | La mayoría de funcionalidades funcionan, con pequeños errores | 30 |
| Básico | Algunas funcionalidades incompletas o inconsistentes | 20 |
| Insuficiente | La app no cumple con las funcionalidades mínimas | 10 |

### Navegación (15 puntos)

| Nivel | Descripción | Puntos |
|---|---|---|
| Excelente | Uso correcto de Tabs y estructura clara de rutas | 15 |
| Bueno | Navegación funcional con pequeños detalles | 10 |
| Básico | Navegación limitada o confusa | 5 |
| Insuficiente | No hay navegación funcional | 0 |

### Manejo de Estado (15 puntos)

| Nivel | Descripción | Puntos |
|---|---|---|
| Excelente | Uso correcto de useState, inmutabilidad y flujo entre componentes | 15 |
| Bueno | Uso adecuado con algunos errores menores | 10 |
| Básico | Uso limitado o incorrecto del estado | 5 |
| Insuficiente | No se comprende el manejo de estado | 0 |

### Formulario y validaciones (10 puntos)

| Nivel | Descripción | Puntos |
|---|---|---|
| Excelente | Inputs controlados + validaciones completas | 10 |
| Bueno | Inputs funcionales con validaciones básicas | 7 |
| Básico | Inputs sin validación adecuada | 5 |
| Insuficiente | Formulario no funcional | 0 |

### UX / Diseño (10 puntos)

| Nivel | Descripción | Puntos |
|---|---|---|
| Excelente | Diseño completo y cuidado | 10 |
| Bueno | Se tuvo cuidado del diseño | 7 |
| Básico | Diseño semi estructurado | 5 |
| Insuficiente | Diseño no estructurado | 0 |

### Uso de APIs y acceso a recursos del dispositivo (10 puntos)

| Nivel | Descripción | Puntos |
|---|---|---|
| Excelente | Implementa correctamente al menos 1 API del dispositivo (cámara, notificaciones, ubicación) o integración con API externa (IA) de forma funcional y coherente con la app | 10 |
| Bueno | Implementa una API pero con limitaciones o integración básica | 7 |
| Básico | Implementación parcial o con errores | 5 |
| Insuficiente | No implementa APIs del dispositivo ni integración externa | 0 |

---

## Penalizaciones

Se aplicarán penalizaciones en los siguientes casos:

1. **Código no corre** — La aplicación no se ejecuta correctamente.
2. **Funcionalidades incompletas** — Faltan características requeridas.
3. **Código copiado sin adaptación** — Código tomado de terceros sin comprensión ni modificación.
4. **Código no ordenado** — Falta de estructura, organización o buenas prácticas.

---

## Contribuir

Si deseas contribuir a este proyecto, sigue estos pasos:

1. Haz un **fork** de este repositorio.
2. Crea una rama para tu cambio: `git checkout -b feature/mi-nueva-funcionalidad`.
3. Realiza tus cambios y haz commit: `git commit -m "Agrega nueva funcionalidad X"`.
4. Sube tu rama: `git push origin feature/mi-nueva-funcionalidad`.
5. Abre un **Pull Request** describiendo los cambios realizados.

### Convenciones de código

- Usa nombres descriptivos en español o inglés (pero sé consistente).
- Sigue la estructura de carpetas del proyecto.
- Valida tus formularios antes de enviar datos.
- Mantén los componentes pequeños y reutilizables.

---

## Licencia

Este proyecto fue creado con fines académicos para la materia de Desarrollo de Aplicaciones Móviles.
