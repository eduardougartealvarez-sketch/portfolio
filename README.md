# Portfolio — Eduardo Ugarte Álvarez

Aquí mantengo el código de mi página personal ([`index.html`](index.html)), hecha en un único archivo HTML autocontenido con CSS y JavaScript sin dependencias externas ni frameworks.

## Qué incluye la página

- **Sobre mí:** Presentación breve de mi trayectoria entre Ampuero (Cantabria) y Madrid, combinando el Máster en Robótica y Automatización en la UPM con mis prácticas actuales en Siemens Digital Industries y mi etapa previa en BSP Sistemas Europa.
- **Experiencia:**
  - **Siemens Digital Industries (desde el 3 de noviembre de 2026):** Prácticas en automatización industrial / Industria 4.0 (gestión vía Talentoteca / FUE), tras ganar el hackathon *Hack the Factory* en septiembre de 2026 y completar la formación oficial **SITRAIN TIA Portal Programación 1 (TIA-PRO1)** con certificado en noviembre de 2026.
  - **BSP Sistemas Europa S.L. (2025 – 2026):** Programador de Automatización (robots ABB y Fanuc, PLCs Beckhoff y Siemens, visión artificial en Python con YOLO) y prácticas externas previas en la célula de 10 robots ABB (trayectorias, calibración de sensores de fuerza/TCPs y ajuste PID).
- **Proyectos, hackathons y premios:**
  - **IGNIS-SI (NASA Space Apps Challenge Madrid 2026):** Ganadores de Madrid y *Global Nominees* en el reto *Flame in Freefall* (48 h, con Belén Corvillo Guerra, Víctor Gil y Mario Rodríguez Barrera). Gemelo digital 3D de experimentos de combustión en microgravedad (base PSI), simulador 3D en tiempo real, detección de llamas con YOLO/CNN e indexación semántica con VLM y LLM local.
  - **Hack the Factory (Siemens Industrial Hackathon, 24 sep. 2026, Tres Cantos):** Ganadores en equipo con Víctor Gil y Brais resolviendo retos de *Automation & AI*, *Industrial Edge* e *Industrial Cybersecurity* (6 h).
  - **Constelación Lambda (Premios Impulso 2025 · modalidad Startup, Universidad de Alicante):** Formé parte del equipo cuando recibimos 2.000 € en la modalidad Startup de los Premios Impulso 2025 de la Universidad de Alicante (12 de junio de 2025), por una propuesta de servicio para recintos con gran afluencia de público que fusiona datos en tiempo real para optimizar la gestión del evento, aumentar la seguridad y generar analíticas posteriores con recomendaciones; después me desvinculé del proyecto ([noticia UA](https://web.ua.es/es/actualidad-universitaria/2025/junio2025/9-15/la-ua-premia-con-mas-de-50.000-euros-los-quince-mejores-proyectos-empresariales-promovidos-por-la-comunidad-universitaria.html)).
  - **Robot Control Using LLMs (TFG · RoViT, Universidad de Alicante):** Control de un dron autónomo en interiores simulados mediante instrucciones en lenguaje natural con arquitectura híbrida VLM + máquina de estados finitos y comparativa de modelos y navegación.
  - **Proyectos del Máster (UPM):** Robot de rehabilitación de 3 GDL para movimiento de Codman (control robusto y simulación en MuJoCo) y robot de reparto con navegación en el simulador Apolo e IA.
  - **EINSTUDIO:** Participación en la 5ª edición del *Transnational Project Meeting* en diseño industrial interactivo.
- **Formación, certificaciones e idiomas:** Máster en Robótica y Automatización (UPM, 2026–Presente), Grado en Ingeniería Robótica (Universidad de Alicante, 2021–2026, nota media 7,45/10), certificado TIA-PRO1 (noviembre 2026), Castellano nativo e Inglés C1 (Cambridge CAE, junio 2026).
- **Herramientas y contacto:** Stack de programación, robótica/PLCs e IA/visión por computador, junto con correo electrónico, LinkedIn y GitHub público ([`eduardougartealvarez-sketch`](https://github.com/eduardougartealvarez-sketch), donde tengo públicos este repositorio `portfolio` y `datos` en Python).

## Privacidad y decisiones técnicas

- No publico número de teléfono; los únicos canales visibles son correo electrónico (`eduardougartealvarez@gmail.com`), LinkedIn y GitHub público.
- Todo el diseño, los estilos y la lógica interactiva (navegación móvil, filtro de proyectos y copia del correo) están dentro de `index.html` para evitar enlaces rotos con el tiempo.

## Previsualización en local

Puedes abrir `index.html` directamente en el navegador o levantar un servidor estático en este directorio:

```bash
python3 -m http.server 8000
```

Después abre `http://localhost:8000`.

## Publicación en GitHub Pages

1. Sube `index.html` y `README.md` a la rama `main` de tu repositorio público (`portfolio` o `eduardougartealvarez-sketch.github.io`).
2. En GitHub, entra en **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`, y guarda los cambios.
