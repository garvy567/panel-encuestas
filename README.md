# Panel de satisfacción de encuestas

Sitio web estático para abrir en Visual Studio Code, cargar `Encuestas de satisfacción.xlsx` y calcular el promedio de satisfacción del mes seleccionado.

## Qué hace
- Lee la primera hoja del archivo Excel desde el navegador.
- Permite filtrar por mes y Unidad Administrativa.
- Calcula el promedio de todas las respuestas numéricas disponibles en las cuatro preguntas de satisfacción (escala 0–5).
- Muestra cantidad de encuestas, promedio sobre 5, porcentaje equivalente, promedios por pregunta y encuestas por servicio.
- Presenta una muestra de reseñas según el filtro de puntaje y permite descargar un informe Word del mes seleccionado o del periodo completo.
- El informe incluye indicadores generales, distribuciones por servicio y dependencia, matriz de servicios por dependencia, promedios por criterio, análisis de calificaciones, casos representativos, comparación mensual cuando hay datos y conclusión.
- El Excel se procesa en el navegador: no se carga a un servidor.

## Abrir en Visual Studio Code
1. Descomprime el ZIP.
2. Abre la carpeta `panel_encuestas` en Visual Studio Code.
3. Instala la extensión **Live Server** (opcional).
4. Clic derecho en `index.html` → **Open with Live Server**. También puedes abrir el archivo directamente en el navegador.
5. Pulsa **Seleccionar Excel** y carga tu archivo `Encuestas de satisfacción.xlsx`.

Se requiere conexión a Internet para descargar las librerías SheetJS y Chart.js desde sus CDN.

## Publicar en GitHub y activar GitHub Pages
1. En GitHub crea un repositorio nuevo, por ejemplo `panel-encuestas`.
2. En VS Code abre Terminal → New Terminal y ejecuta:

```bash
git init
git add .
git commit -m "Crear panel de encuestas"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/panel-encuestas.git
git push -u origin main
```

3. Reemplaza `TU-USUARIO` por tu usuario de GitHub y usa la URL real del repositorio.
4. En GitHub entra a **Settings → Pages**.
5. En **Build and deployment**, selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
6. Espera la publicación. GitHub mostrará la dirección pública del sitio en esa misma sección.

## Estructura
- `index.html`: aplicación completa.
- `.gitignore`: exclusiones comunes.

## Columnas que utiliza del Excel
- `Hora de inicio`
- `Servicio evaluado`
- `Unidad Administrativa`
- `Sugerencias y/o recomendaciones`
- Las cuatro preguntas de evaluación que empiezan con “¿”.

Si el archivo cambia los nombres de esas columnas, actualiza los nombres en el objeto `COL` al comienzo del JavaScript.
