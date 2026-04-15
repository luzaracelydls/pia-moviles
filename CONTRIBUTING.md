# Guía de contribución

¡Gracias por tu interés en contribuir a este proyecto! A continuación encontrarás las pautas para colaborar de manera efectiva.

---

## Requisitos previos

Asegúrate de tener instalados:

- [Node.js](https://nodejs.org/) (v18 o superior)
- [Git](https://git-scm.com/)
- [Expo Go](https://expo.dev/go) en tu dispositivo móvil (opcional, para pruebas en físico)

---

## Configuración del entorno de desarrollo

1. **Haz un fork** de este repositorio en GitHub.

2. **Clona tu fork:**

   ```bash
   git clone https://github.com/<tu-usuario>/pia-moviles.git
   cd pia-moviles
   ```

3. **Instala las dependencias:**

   ```bash
   npm install
   ```

4. **Inicia el servidor de desarrollo:**

   ```bash
   npx expo start
   ```

---

## Flujo de trabajo con Git

### Ramas

Usa la siguiente convención para nombrar ramas:

| Tipo de cambio | Formato de rama | Ejemplo |
|---|---|---|
| Nueva funcionalidad | `feature/<nombre>` | `feature/agregar-filtro-busqueda` |
| Corrección de errores | `fix/<nombre>` | `fix/corregir-validacion-formulario` |
| Mejora de diseño/UI | `ui/<nombre>` | `ui/mejorar-estilos-lista` |
| Documentación | `docs/<nombre>` | `docs/actualizar-readme` |

### Commits

Escribe mensajes de commit claros y descriptivos:

```
Agrega formulario de registro con validación
Corrige error en eliminación de elementos
Actualiza estilos de la pantalla principal
```

### Pull Requests

1. Asegúrate de que tu código se ejecuta sin errores.
2. Describe los cambios realizados en el PR.
3. Referencia cualquier issue relacionado (si aplica).

---

## Estructura del código

Sigue la estructura de carpetas establecida en el proyecto:

```
pia-moviles/
├── assets/          # Recursos estáticos (imágenes, fuentes)
├── components/      # Componentes reutilizables
├── screens/         # Pantallas de la aplicación
├── navigation/      # Configuración de navegación
├── hooks/           # Custom hooks de React
├── utils/           # Funciones auxiliares
└── App.js           # Punto de entrada
```

### Buenas prácticas

- **Componentes pequeños**: Mantén cada componente con una sola responsabilidad.
- **Nombres descriptivos**: Usa nombres claros para variables, funciones y componentes.
- **Estado inmutable**: Nunca modifiques el estado directamente; usa `setState` o el setter de `useState`.
- **Validación de formularios**: Valida todos los inputs antes de procesar datos.
- **Consistencia de idioma**: Sé consistente con el idioma de las variables y comentarios.
- **Sin código muerto**: Elimina código comentado o que no se utilice.

---

## Reportar problemas

Si encuentras un error o tienes una sugerencia:

1. Revisa los [issues existentes](https://github.com/luzaracelydls/pia-moviles/issues) para evitar duplicados.
2. Crea un nuevo issue con:
   - **Título descriptivo** del problema.
   - **Pasos para reproducir** el error.
   - **Comportamiento esperado** vs. **comportamiento actual**.
   - **Capturas de pantalla** si es posible.

---

## Código de conducta

- Sé respetuoso con los demás colaboradores.
- Acepta retroalimentación constructiva.
- Colabora de forma positiva y profesional.
