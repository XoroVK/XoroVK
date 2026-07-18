<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Benjamin Ortega — Software Developer, IoT Builder, Digital Transformation. Chillán, Chile." src="assets/hero-dark.svg">
</picture>

Estudio Ingeniería en Informática y construyo soluciones que conectan interfaces, datos, automatización y dispositivos físicos. Me interesa tomar procesos manuales o ideas complejas y convertirlos en sistemas claros, funcionales y visualmente cuidados — desde una pantalla hasta un sensor.

`Finalizando Ingeniería en Informática` &nbsp;·&nbsp; `Santo Tomás, sede Chillán` &nbsp;·&nbsp; `Disponible para práctica profesional` &nbsp;·&nbsp; `Abierto a oportunidades junior` &nbsp;·&nbsp; `Chillán, Chile`

<img src="assets/section-divider.svg" width="100%" alt="">

## Lo que construyo

**Experiencias web**
Diseño y desarrollo interfaces modernas y responsivas con identidad propia, integrando animación, catálogos de producto, bases de datos y flujos pensados para usuarios reales — no solo maquetas visuales.
`React` `Next.js` `TypeScript` `Tailwind CSS` `Vite` `Motion` `GSAP` `Three.js` `React Three Fiber`

**Sistemas conectados e IoT**
Desarrollo prototipos que capturan información desde sensores, la transmiten por MQTT y la convierten en paneles de monitoreo, alertas y acciones automáticas como el riego o el control de acceso.
`Arduino` `ESP32` `ESP8266` `MQTT` `Node-RED` `Sensores ambientales` `Automatización con relés`

**Digitalización de procesos**
Analizo flujos manuales — como la recepción de camiones en una planta — y los transformo en aplicaciones que centralizan información, controlan estados, generan documentos y ordenan la toma de decisiones.
`Supabase` `PostgreSQL` `Firebase` `Firestore` `Exportación a Excel y PDF` `Autenticación y permisos`

<img src="assets/section-divider.svg" width="100%" alt="">

## Proyectos destacados

<table>
<tr>
<td width="160" valign="top"><img src="assets/project-oftalife.svg" width="150" alt="Composición visual del proyecto Ofta-Life"></td>
<td valign="top">

### [Ofta-Life](https://github.com/BenjaOrtega1/Ofta-Life) · [demo](https://ofta-life.vercel.app)
Sitio experimental para una óptica, centrado en una experiencia visual elegante e interactiva: navegación fluida, animación controlada y una composición tridimensional que presenta servicios, catálogo y marca. Adaptado a móvil.

`React` `TypeScript` `Vite` `Tailwind CSS` `Motion` `Three.js` `OGL` `Radix UI` `Material UI`

</td>
</tr>
<tr>
<td width="160" valign="top"><img src="assets/project-casadolce.svg" width="150" alt="Composición visual del proyecto Casa Dolce"></td>
<td valign="top">

### [Casa Dolce](https://github.com/BenjaOrtega1/CasaDolce) · [demo](https://casa-dolce.vercel.app)
Catálogo para una pastelería artesanal premium: productos, galería, feed de Instagram y testimonios, con un flujo de cotización que se envía directo a WhatsApp. No es una landing estática — el catálogo está conectado a datos reales en Supabase.

`React` `TypeScript` `Vite` `Tailwind CSS` `Supabase` `PostgreSQL`

</td>
</tr>
<tr>
<td width="160" valign="top"><img src="assets/project-curimapu.svg" width="150" alt="Composición visual del proyecto Curitrack"></td>
<td valign="top">

### [Curitrack](https://github.com/BenjaOrtega1/prototipo_curimapu) · [demo](https://prototipo-curimapu.vercel.app)
Prototipo de digitalización desarrollado a partir del proceso observado en Curimapu Chillán. Modela el flujo completo de recepción de cereales: romana → laboratorio → aprobación o rechazo → asignación de silo → planilla general con exportación a Excel y PDF. Funciona con datos mock en `localStorage` cuando Supabase no está configurado.

`React` `Vite` `Tailwind CSS` `Supabase` `React Three Fiber` `GSAP` `jsPDF` `XLSX`

</td>
</tr>
<tr>
<td width="160" valign="top"><img src="assets/project-iot.svg" width="150" alt="Composición visual de proyectos IoT"></td>
<td valign="top">

### [Invernadero inteligente](https://github.com/BenjaOrtega1/Invernadero) · [Estación de Calidad de Chillán](https://github.com/BenjaOrtega1/EstacionCalidadChill-n) · [demo](https://estacion-calidad-chillan.vercel.app)
Dos sistemas IoT que conectan hardware con visualización. El invernadero lee humedad de suelo y variables ambientales con Arduino Nano y ESP8266, y activa el riego automáticamente vía relé; los datos se publican por MQTT y se visualizan en Node-RED. La Estación de Calidad muestra en un dashboard React con Chart.js el estado de PM2.5, PM10, temperatura y humedad recibidos por MQTT en tiempo real.

`Arduino Nano` `ESP8266` `MQTT` `Node-RED` `React` `Chart.js`

</td>
</tr>
</table>

**TecnoPrint3D** — Emprendimiento propio de diseño, impresión 3D y fabricación personalizada en Chillán, y laboratorio real para aplicar desarrollo, diseño, automatización y gestión de productos. Incluye catálogo público, panel administrativo, control de inventario, cotizaciones, pedidos y estados de pago, construido con React, Next.js, TypeScript y Supabase. → [tecnoprint3d.cl](https://tecnoprint3d.cl)

<details>
<summary><strong>Más allá de la pantalla</strong> — otros proyectos y prototipos</summary>
<br>

- **SmartBee** — Prototipo de monitoreo de colmenas con sensores DHT22, HX711, SDS011 y GUVA-S12SD, publicando temperatura, humedad, peso, partículas y radiación UV a un dashboard en React vía MQTT.
- **Control de camiones Industria 4.0** — Sistema con ESP32, sensor HC-SR04 e indicador RGB que registra patente, conductor, portón, acción y peso en Firestore, visualizado en un dashboard React.
- **App Android de TecnoPrint3D** — Aplicación en Java con SQLite para gestión de clientes y galería, con comunicación MQTT y operaciones CRUD.

Proyectos académicos y de práctica personal — no todos son productos comerciales terminados.

</details>

<img src="assets/section-divider.svg" width="100%" alt="">

## Del problema al sistema

```
Observar → Entender → Diseñar → Construir → Conectar → Medir → Mejorar
```

Empiezo por entender el proceso real antes de escribir código. A partir de ahí diseño la experiencia, modelo los datos, construyo la solución y conecto las piezas necesarias — desde una interfaz hasta un sensor físico.

<img src="assets/section-divider.svg" width="100%" alt="">

## Stack

**Frontend**
![React](https://img.shields.io/badge/React-12171D?style=flat-square&logo=react&logoColor=00C8FF)
![Next.js](https://img.shields.io/badge/Next.js-12171D?style=flat-square&logo=nextdotjs&logoColor=E8EDF2)
![TypeScript](https://img.shields.io/badge/TypeScript-12171D?style=flat-square&logo=typescript&logoColor=00C8FF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-12171D?style=flat-square&logo=tailwindcss&logoColor=00C8FF)
![Vite](https://img.shields.io/badge/Vite-12171D?style=flat-square&logo=vite&logoColor=E8EDF2)
![Three.js](https://img.shields.io/badge/Three.js-12171D?style=flat-square&logo=threedotjs&logoColor=E8EDF2)

Además: JavaScript, HTML, CSS, Motion, GSAP, React Three Fiber, Material UI, Radix UI.

**Datos y backend**
![Supabase](https://img.shields.io/badge/Supabase-12171D?style=flat-square&logo=supabase&logoColor=00C8FF)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-12171D?style=flat-square&logo=postgresql&logoColor=00C8FF)
![Firebase](https://img.shields.io/badge/Firebase-12171D?style=flat-square&logo=firebase&logoColor=FF3B3B)

Además: Firestore, SQLite, REST APIs, autenticación, Row Level Security, almacenamiento de imágenes.

**IoT y automatización**
![Arduino](https://img.shields.io/badge/Arduino-12171D?style=flat-square&logo=arduino&logoColor=00C8FF)
![MQTT](https://img.shields.io/badge/MQTT-12171D?style=flat-square&logo=mqtt&logoColor=E8EDF2)

Además: ESP32, ESP8266, Node-RED, DHT22, HX711, SDS011, HC-SR04, relés, sensores de humedad, monitoreo en tiempo real.

**Herramientas**
Git, GitHub, Vercel, Figma, VS Code, Android Studio, Unity, Packet Tracer, Orange Data Mining.

<img src="assets/section-divider.svg" width="100%" alt="">

## Fabricación digital

Trabajar en TecnoPrint3D, mi propio emprendimiento, me ha permitido combinar tecnología, diseño y atención de necesidades reales: costos y materiales, producción, gestión de pedidos, optimización y experiencia de cliente, junto con impresión 3D y corte láser. Es evidencia de iniciativa y de entender un proceso de negocio de punta a punta, no solo escribir código para él.

<img src="assets/section-divider.svg" width="100%" alt="">

## GitHub

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=BenjaOrtega1&show_icons=true&hide_border=true&bg_color=00000000&title_color=00C8FF&icon_color=00C8FF&text_color=89939E" alt="Estadísticas de GitHub de Benjamin Ortega" height="160">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=BenjaOrtega1&layout=compact&hide_border=true&bg_color=00000000&title_color=00C8FF&text_color=89939E" alt="Lenguajes principales de Benjamin Ortega" height="160">
</p>

<img src="assets/section-divider.svg" width="100%" alt="">

## Contacto

Estoy finalizando Ingeniería en Informática y busco una práctica profesional donde pueda aportar en desarrollo web, automatización, integración de datos o IoT.

[**Ver proyectos**](https://github.com/BenjaOrtega1?tab=repositories) &nbsp;·&nbsp; [**Contactar por correo**](mailto:benja.ortega.munoz03@gmail.com) &nbsp;·&nbsp; [**Conocer TecnoPrint3D**](https://tecnoprint3d.cl)

📍 Chillán, Chile &nbsp;·&nbsp; ✉️ benja.ortega.munoz03@gmail.com &nbsp;·&nbsp; [github.com/BenjaOrtega1](https://github.com/BenjaOrtega1)

<!--
Cuando exista un perfil de LinkedIn real, agregar aquí:
[**LinkedIn**](https://www.linkedin.com/in/usuario-real)
-->

<img src="assets/section-divider.svg" width="100%" alt="">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BenjaOrtega1/BenjaOrtega1/output/contribution-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/BenjaOrtega1/BenjaOrtega1/output/contribution-snake-light.svg">
  <img alt="Animación de contribuciones de Benjamin Ortega" src="https://raw.githubusercontent.com/BenjaOrtega1/BenjaOrtega1/output/contribution-snake-dark.svg" width="100%">
</picture>

<sub>La animación se genera automáticamente todos los días. Si el workflow aún no se ha ejecutado por primera vez, esta imagen puede no mostrarse todavía — se activa manualmente desde la pestaña Actions o en la primera ejecución programada.</sub>
