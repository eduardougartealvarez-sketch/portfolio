# Portfolio Personal — Eduardo Ugarte Álvarez

Sitio web estático y autocontenido en español que presenta el perfil profesional, la experiencia laboral, la formación académica, los proyectos y las competencias técnicas de **Eduardo Ugarte Álvarez** (Graduado en Ingeniería Robótica, estudiante del Máster en Robótica y Automatización en la UPM y Programador de Automatización en BSP Sistemas Europa S.L.).

## Características principales

- **Autocontenido y sin dependencias externas:** Todo el HTML, CSS y JavaScript reside en [`index.html`](index.html), sin peticiones a CDNs, fuentes externas ni frameworks que puedan fallar con el tiempo.
- **Diseño oscuro y responsive:** Adaptado a escritorio, tableta y móvil, con navegación fija, menú móvil accesible, filtro interactivo de proyectos y copia rápida de correo electrónico.
- **Privacidad:** El portfolio omite deliberadamente el número de teléfono personal y solo expone el correo electrónico y el perfil de LinkedIn.

## Secciones incluidas

1. **Hero y perfil profesional:** Resumen de trayectoria, ubicación y áreas técnicas principales.
2. **Experiencia laboral:** Programador de Automatización y Prácticas Externas en BSP Sistemas Europa S.L.
3. **Educación:** Máster en Robótica y Automatización (UPM) y Grado en Ingeniería Robótica (Universidad de Alicante).
4. **Proyectos:**
   - Robot de rehabilitación de 3 GDL con movimiento de Codman (diseño, control robusto y simulación en MuJoCo).
   - Robot de reparto con navegación en simulador Apolo e inteligencia artificial.
   - Proyecto IGNIS-SI (NASA).
   - Trabajo de Fin de Grado (TFG): Control de UAV (drones) mediante LLM.
   - EINSTUDIO — 5ª edición del Transnational Project Meeting (diseño industrial interactivo).
5. **Habilidades técnicas e idiomas:** Software/programación, hardware/control, IA/visión artificial e idiomas (Castellano nativo e Inglés C1).
6. **Contacto:** Correo electrónico (`eduardougartealvarez@gmail.com`) y enlace a LinkedIn.

## Previsualización local

Puedes abrir directamente `index.html` en cualquier navegador web o levantar un servidor local desde este directorio:

```bash
python3 -m http.server 8000
```

Después abre `http://localhost:8000` en tu navegador.

## Cómo publicar en GitHub Pages

1. Crea un repositorio público en GitHub (por ejemplo, `portfolio` o `<tu-usuario>.github.io`).
2. Inicializa Git en este directorio y sube los archivos (`index.html` y `README.md`):

   ```bash
   git init
   git branch -M main
   git add index.html README.md
   git commit -m "Publicar portfolio personal"
   git remote add origin https://github.com/<tu-usuario>/<tu-repositorio>.git
   git push -u origin main
   ```

3. En GitHub, entra en **Settings → Pages**.
4. En **Build and deployment**, selecciona:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` y carpeta `/ (root)`
5. Haz clic en **Save**. Pasados unos minutos, tu portfolio estará disponible en `https://<tu-usuario>.github.io/<tu-repositorio>/` (o en `https://<tu-usuario>.github.io/` si el repositorio se llama `<tu-usuario>.github.io`).
