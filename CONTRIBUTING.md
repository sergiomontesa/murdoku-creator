# Guía de contribución a MisLotos

¡Gracias por tu interés en contribuir a **MisLotos**! Cualquier mejora, corrección de errores o sugerencia es bienvenida.

---

## Flujo de trabajo

1. Haz un **fork** del repositorio y clona tu copia en local.
2. Crea una rama descriptiva a partir de `main`:
   ```bash
   git checkout -b feat/mi-nueva-funcionalidad
   ```
3. Instala las dependencias:
   ```bash
   vp install
   ```
4. Arranca el servidor de desarrollo:
   ```bash
   vp run dev
   ```
5. Realiza tus cambios y añade pruebas unitarias cuando corresponda.
6. Antes de confirmar tus cambios, verifica formato, lint, tipos, pruebas y compilación:
   ```bash
   vp check --fix
   vp test --run
   vp run build
   ```
7. Envía un **Pull Request** hacia `main` explicando qué problema resuelve o qué funcionalidad aporta.

---

## Estándares de código

- **Vue 3**: usar siempre Composition API con `<script setup lang="ts">` y TypeScript (no Options API).
- **Estado y rutas**: Pinia para estado global y Vue Router 4 para navegación.
- **Estilos e iconos**: Tailwind CSS 4 e iconos de `@lucide/vue`.
- **Comentarios y documentación**: redactados en **español**, claros y técnicos (`/** ... */` para JSDoc/TSDoc y `//` para comentarios en línea).
- **Diseño adaptable**: asegúrate de que la interfaz funcione correctamente tanto en escritorio como en móvil/Android.

---

## Convención de commits

Los mensajes de commit deben seguir **Conventional Commits** en **español**, en minúsculas, en infinitivo y sin punto final:

```text
tipo(alcance): breve descripción en infinitivo
```

Ejemplos:

- `feat(premios): añadir filtro por premios principales`
- `fix(rtve): corregir extracción de importes con entidades HTML`
- `test(loteria): añadir pruebas para el cálculo de pedrea`
- `docs: actualizar guía de contribución`

---

## Reporte de errores y sugerencias

Al abrir un _issue_, incluye en la medida de lo posible:

- Pasos para reproducir el problema.
- Comportamiento esperado y comportamiento observado.
- Entorno (navegador web o Android APK) y fuente de premios configurada (`pablo`, `rtve`, `selae`, `fake` o `json`).

---

## Licencia

Al contribuir a este proyecto, aceptas que tus aportaciones se publiquen bajo la misma licencia [MIT](LICENSE) del repositorio.
