<div align="center">

<svg width="100%" height="210" viewBox="0 0 900 210" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <radialGradient id="bannerBg" cx="50%" cy="45%" r="65%">
      <stop offset="0%" stop-color="#2b050b"/>
      <stop offset="55%" stop-color="#0d0d14"/>
      <stop offset="100%" stop-color="#050508"/>
    </radialGradient>
    <linearGradient id="neonLine" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#ff1e38" stop-opacity="0"/>
      <stop offset="50%" stop-color="#ff1e38" stop-opacity="0.95"/>
      <stop offset="100%" stop-color="#ff1e38" stop-opacity="0"/>
    </linearGradient>
    <filter id="glow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="4" result="blur"/>
      <feComposite in="SourceGraphic" in2="blur" operator="over"/>
    </filter>
  </defs>

  <!-- Fondo principal -->
  <rect width="900" height="210" rx="14" fill="url(#bannerBg)" stroke="#ff1e38" stroke-width="2"/>

  <!-- Líneas de escaneo sutiles -->
  <line x1="24" y1="36" x2="876" y2="36" stroke="#ffffff" stroke-opacity="0.06" stroke-width="1"/>
  <line x1="24" y1="174" x2="876" y2="174" stroke="#ffffff" stroke-opacity="0.06" stroke-width="1"/>

  <!-- Indicador REC -->
  <circle cx="52" cy="24" r="5" fill="#ff1e38"/>
  <text x="64" y="28" fill="#fca5a5" font-family="monospace" font-size="12" font-weight="bold" letter-spacing="2">REC // P2P CO-OP NIGHT SHIFT</text>

  <!-- Silueta estilizada de oso a la izquierda -->
  <g transform="translate(82, 42)">
    <circle cx="22" cy="18" r="13" fill="#5c280a" stroke="#ff1e38" stroke-width="1.5"/>
    <circle cx="82" cy="18" r="13" fill="#5c280a" stroke="#ff1e38" stroke-width="1.5"/>
    <rect x="38" y="2" width="28" height="14" rx="2" fill="#111118" stroke="#ff1e38" stroke-width="1.2"/>
    <rect x="32" y="15" width="40" height="4" rx="2" fill="#111118"/>
    <ellipse cx="52" cy="58" rx="34" ry="36" fill="#78350f" stroke="#291204" stroke-width="2.5"/>
    <circle cx="38" cy="48" r="7" fill="#09090b"/><circle cx="38" cy="48" r="3.2" fill="#38bdf8"/>
    <circle cx="66" cy="48" r="7" fill="#09090b"/><circle cx="66" cy="48" r="3.2" fill="#38bdf8"/>
    <ellipse cx="52" cy="68" rx="18" ry="12" fill="#b45309"/>
    <ellipse cx="52" cy="62" rx="6" ry="4" fill="#111118"/>
    <polygon points="52,94 40,88 40,100" fill="#ff1e38"/>
    <polygon points="52,94 64,88 64,100" fill="#ff1e38"/>
  </g>

  <!-- Título principal y subtítulo -->
  <text x="490" y="96" fill="#ff1e38" font-family="monospace" font-size="44" font-weight="900" text-anchor="middle" letter-spacing="4" filter="url(#glow)">FNAF ONLINE</text>
  <text x="490" y="126" fill="#e5e7eb" font-family="monospace" font-size="16" font-weight="bold" text-anchor="middle" letter-spacing="2">MULTIJUGADOR ASIMÉTRICO P2P &amp; LOCAL CO-OP (FNAF 1 - 4)</text>
  <text x="490" y="152" fill="#9ca3af" font-family="monospace" font-size="12" text-anchor="middle">1 a 4 Jugadores • Radio de Voz Walkie-Talkie • Avatares Helpy • IA de Respaldo • Sin Servidor Propio</text>

  <!-- Línea neón inferior -->
  <rect x="140" y="184" width="620" height="2" fill="url(#neonLine)"/>
</svg>

# 🐻 FNAF ONLINE // P2P & Local Co-Op

Juego multijugador cooperativo asimétrico inspirado en **Five Nights at Freddy's (FNAF 1 a FNAF 4)** para **1 a 4 jugadores**, ejecutado directamente en el navegador sin servidor propio gracias a conexiones **P2P (PeerJS / WebRTC)** y modo **Local 2P**.

> 🌐 **Jugar ahora en web:** [anyelo888ra-ux.github.io/fnaf-online/](https://anyelo888ra-ux.github.io/fnaf-online/)

</div>

---

## ⚠️ Aviso importante (Proyecto Fan No Oficial)

Este proyecto es un **fan-game cooperativo no oficial** creado con fines recreativos y de aprendizaje web. **No está afiliado, respaldado, patrocinado ni aprobado por Scott Cawthon, Five Nights at Freddy's, Steel Wool Studios, Blumhouse ni ningún titular de derechos de la franquicia.** Todos los nombres, personajes, referencias y conceptos pertenecen a sus respectivos creadores.

---

## ✨ Características principales

* **4 capítulos jugables (FNAF 1, FNAF 2, FNAF 3 y FNAF 4):** cada turno nocturno tiene recursos, amenazas y mecánicas diferenciadas hasta alcanzar las **6:00 AM**.
* **Jugabilidad asimétrica real:** solo el **Rol 1 (Oficina / Espectador)** tiene visión directa de la habitación principal; el resto del equipo opera desde estaciones especializadas, cámaras o controles ciegos y depende de la comunicación.
* **Avatares Helpy personalizados por rol:** cada puesto cuenta con su propio **Helpy** caracterizado según su función (ingeniero, guardia, vigilante/cámaras, audio/DJ o espectador) con animaciones reactivas.
* **Llamada de voz P2P por radio:** comunicación de voz directa vía **WebRTC** con filtro *walkie-talkie* saturado, modo **Push-to-Talk (PTT)**, control de volumen, opción de silenciar audio entrante y estática ambiental reactiva a la cercanía de amenazas.
* **Alertas rápidas sin micrófono:** panel de pings instantáneos para coordinar al equipo cuando alguien juega en silencio, sin micrófono o en entornos ruidosos.
* **Indicadores de red (Ping y estado):** medición de latencia en tiempo real (`ms`) y semáforo visual de conexión junto al alias de cada jugador en la sala para detectar caídas o desconexiones.
* **Guía rápida por rol (`¿Cómo jugar mi rol?`):** modal integrado con pasos prácticos y consejos de coordinación adaptados al puesto asignado.
* **Soporte de IA (Bots):** si juegas en solitario o faltan jugadores humanos, la IA puede cubrir los roles libres según la configuración de la sala.
* **Modo Local 2P + Atajos de teclado:** juega dos personas en el mismo dispositivo o usa atajos rápidos desde el teclado en PC.
* **Audio ambiental y jumpscares SVG:** motor de sonido con **Web Audio API**, monitores de cámara con estética CRT, mini mapa y animaciones vectoriales.

---

## 🎭 Roles y mecánicas por capítulo

### FNAF 1 — Freddy Fazbear's Pizza (`BATERÍA`)
| Rol | Función principal | Qué debes vigilar o pedir |
| :--- | :--- | :--- |
| **1. Oficina y Reparaciones** | Única vista de la oficina; repara puertas trabadas (`R`). | Avisa amenazas y repara fallos mecánicos antes de quedarte sin defensa. |
| **2. Puerta Izquierda (L)** | Controla Puerta Izq (`A`) y Luz Izq (`Q`). | Frena a Bonnie y bloquea la carrera de Foxy cuando corresponda. |
| **3. Puerta Derecha (R)** | Controla Puerta Der (`D`) y Luz Der (`E`). | Vigila y bloquea a Chica cuando llegue al flanco derecho. |
| **4. Monitor de Cámaras** | Revisa cámaras en B/N para rastrear animatrónicos. | Canta posiciones y vigila Pirate Cove para anticipar a Foxy. |

### FNAF 2 — Nueva Pizzería (`LINTERNA`)
| Rol | Función principal | Qué debes vigilar o pedir |
| :--- | :--- | :--- |
| **1. Oficina y Mantenimiento** | Única vista del pasillo central y conductos; reinicia sensores. | Coordina qué defensa activar y avisa de siluetas o alertas. |
| **2. Luces y Linterna Central** | Flashea el pasillo central (`Espacio`) y alumbra conductos L/R. | Haz retroceder a Foxy y revisa conductos sin malgastar energía. |
| **3. Máscara de Freddy** | Pone o quita la máscara (`M`) y vigila el oxígeno. | Protégete de intrusos y quítala a tiempo para recuperar oxígeno. |
| **4. Cámaras y Caja Música** | Revisa cámaras y da cuerda a la Caja de Música (`W`). | Mantén la cuerda cargada para evitar que Puppet salga. |

### FNAF 3 — Fazbear's Fright (`VENTILACIÓN`)
| Rol | Función principal | Qué debes vigilar o pedir |
| :--- | :--- | :--- |
| **1. Oficina y Ductos** | Vigila el ventanal y sella el ducto de oficina (`V`). | Bloquea el paso si Springtrap llega al frente de la oficina. |
| **2. Señuelo de Audio** | Reproduce sonido (`A`) para atraer y alejar a Springtrap. | Redirige a Springtrap lejos de la oficina respetando el enfriamiento. |
| **3. Panel Reboot Sistemas** | Reinicia fallos de Audio, Cámaras o Ventilación (`R`). | Corrige errores críticos para evitar pérdida acelerada de ventilación. |
| **4. Cámaras y Sellado** | Rastrea a Springtrap en las cámaras del local. | Indica en qué cámara está para que usen el señuelo de audio. |

### FNAF 4 — Pesadilla en Casa (`CORDURA`)
| Rol | Función principal | Qué debes vigilar o pedir |
| :--- | :--- | :--- |
| **1. Espectador Habitación** | Cambia la vista entre Izquierda, Derecha, Centro y Cama. | Es los ojos del equipo: avisa al instante dónde está el peligro. |
| **2. Puertas Izq y Der** | Cierra Puerta L (`A`) o Puerta R (`D`) según el peligro. | Alterna puertas con rapidez y responde a pasos o respiraciones. |
| **3. Vigilante de Cama** | Revisa la cama (`S`) para controlar a los Freddles. | Evita que se acumulen Freddles y provoquen a Nightmare Freddy. |
| **4. Operador de Linterna** | Enciende o apaga la linterna (`F`). | Espanta amenazas lejanas y Freddles sin alumbrar de más si hay peligro cerca. |

---

## 🎮 Controles, radio y atajos rápidos

### Comunicación y red
* **Radio de voz P2P:** pulsa **LLAMAR A TODOS (RADIO)** en el lobby o durante la partida (requiere **HTTPS** y permiso de micrófono).
* **Push-to-Talk (PTT):** activa el modo PTT en la barra de radio y mantén pulsado el botón o la tecla `T` para hablar solo cuando lo necesites (ideal en móviles o ambientes con ruido).
* **Alertas rápidas:** usa los botones del panel inferior derecho para enviar avisos inmediatos al equipo.
* **Guía por rol:** pulsa **¿CÓMO JUGAR MI ROL?** / **MI ROL** en cualquier momento para ver las instrucciones de tu puesto.

### Atajos de teclado en PC
* **General (en partida):** `T` (Hablar con Push-to-Talk cuando está activo).
* **FNAF 1:** `A` (Puerta L), `Q` (Luz L), `D` (Puerta R), `E` (Luz R), `R` (Reparar).
* **FNAF 2:** `Espacio` (Linterna pasillo), `M` (Máscara), `W` (Dar cuerda Caja de Música).
* **FNAF 3:** `A` (Audio lure), `R` (Reboot sistemas), `V` (Sellar ducto oficina).
* **FNAF 4:** `A` (Puerta L), `D` (Puerta R), `S` (Vigilar cama), `F` (Linterna).

---

## 🛠️ Tecnologías usadas

* **HTML5 / CSS3 / JavaScript** (aplicación autocontenida en `index.html`)
* **Tailwind CSS** para diseño y maquetación responsive
* **PeerJS (WebRTC)** para conexiones P2P de datos y chat de voz por radio
* **Web Audio API** para sonido ambiental, efectos, estática de proximidad y filtro de radio
* **Canvas 2D + SVG** para la oficina, monitores CRT, personajes, avatares Helpy y jumpscares

---

## 📱 Consejos para jugar mejor (PC y Celular)

* **En celular:** usa el modo **Push-to-Talk** y activa **No molestar** para evitar cortes o eco en la llamada de radio.
* **En conexiones inestables:** revisa los indicadores de `ms` en el lobby; si un compañero pierde red, las alertas rápidas siguen llegando de forma ligera.
* **Coordinación:** el rol de **Oficina / Espectador** y el de **Cámaras** deben comunicarse constantemente con quienes controlan puertas, luces, audio o máscara.

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT** (consulta el archivo `LICENSE`).
