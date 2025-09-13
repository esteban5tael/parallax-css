# Proyecto Parallax CSS

Este proyecto contiene tres ejemplos de efecto parallax usando solo HTML y CSS. Cada archivo muestra una técnica diferente para lograr el efecto visual de profundidad y movimiento en la web.

## Archivos

### 01.html
**Descripción:**
- Ejemplo básico de parallax usando `background-attachment: fixed`.
- Incluye tres secciones con imágenes de fondo y contenido intermedio.
- Ideal para aprender el concepto básico de parallax en CSS.

**Estructura:**
- Secciones `.parallax-section` con imágenes de fondo y superposición oscura para el texto.
- Secciones `.content-section` para contenido normal entre los efectos parallax.

### 02.html
**Descripción:**
- Parallax avanzado usando perspectiva 3D con CSS (`perspective`, `translateZ`, `scale`).
- Utiliza capas (`.parallax-layer`) para separar fondo y contenido.
- El fondo se mueve más lento que el contenido, creando mayor profundidad.

**Estructura:**
- `.parallax-container` con dos capas: fondo y base.
- `.background` para la imagen de fondo.
- `.content` y `.section` para el contenido desplazable.

### 03.html
**Descripción:**
- Parallax múltiple con varias capas de imágenes y texto superpuesto.
- Utiliza `perspective` y `translateZ` para simular diferentes velocidades de movimiento.
- Ideal para efectos visuales avanzados y presentaciones llamativas.

**Estructura:**
- `.parallax-wrapper` como contenedor principal.
- `.header` con dos imágenes (fondo y frente) y un título superpuesto.
- Sección de contenido explicativo.

## Cómo usar
1. Abre cualquiera de los archivos HTML en tu navegador.
2. Desplázate hacia abajo para ver el efecto parallax en acción.
3. Puedes modificar las imágenes de fondo cambiando las URLs en el CSS o los atributos `src`.

## Documentación y comentarios
- Cada archivo está completamente comentado línea por línea para facilitar el aprendizaje.
- Los comentarios explican la función de cada elemento y cada regla CSS.

## Créditos
- Imágenes de Unsplash.
- Código y documentación generados por GitHub Copilot.

## Recomendaciones
- Para una mejor experiencia visual, usa un navegador moderno (Chrome, Firefox, Edge).
- Puedes combinar técnicas de los tres ejemplos para crear tu propio efecto parallax personalizado.

---

**¡Explora los archivos y aprende cómo funciona el parallax en la web!**
