<div align="center">

<img src="./banner-fnaf-online.svg" alt="FNAF ONLINE // P2P & Local Co-Op Banner" width="100%" />

# 🐻 FNAF ONLINE // P2P & Local Co-Op

**Juego multijugador cooperativo asimétrico inspirado en Five Nights at Freddy's (FNAF 1 a FNAF 4) para 1 a 4 jugadores**, ejecutado directamente en el navegador sin servidor propio ni base de datos mediante conexiones **P2P (PeerJS / WebRTC)**, tablón público efímero por **MQTT** y modo **Local 2P**.

[![Jugar en Web](https://img.shields.io/badge/JUGAR%20EN%20WEB-GitHub%20Pages-ff1e38?style=for-the-badge)](https://anyelo888ra-ux.github.io/fnaf-online/)
[![Multijugador](https://img.shields.io/badge/JUGADORES-1%20a%204%20Co--Op-0ea5e9?style=for-the-badge)](#características-principales)
[![Sin Servidor](https://img.shields.io/badge/ARQUITECTURA-P2P%20%2B%20MQTT%20Sin%20BD-22c55e?style=for-the-badge)](#arquitectura-y-tecnologías)
[![Licencia](https://img.shields.io/badge/LICENCIA-MIT-f59e0b?style=for-the-badge)](#licencia)

> 🌐 **Enlace directo:** [anyelo888ra-ux.github.io/fnaf-online/](https://anyelo888ra-ux.github.io/fnaf-online/)

</div>

---

## ⚠️ Aviso importante (Proyecto Fan No Oficial)

Este proyecto es un **fan-game cooperativo no oficial** creado con fines recreativos y de aprendizaje web. **No está afiliado, respaldado, patrocinado ni aprobado por Scott Cawthon, Five Nights at Freddy's, Steel Wool Studios, Blumhouse ni ningún titular de derechos de la franquicia.** Todos los nombres, personajes, referencias y conceptos pertenecen a sus respectivos creadores.

---

## ✨ Características principales

- **4 capítulos jugables (FNAF 1 a FNAF 4):** cada turno nocturno tiene recursos, amenazas y mecánicas diferenciadas hasta sobrevivir a las **6:00 AM**.
- **Jugabilidad asimétrica real:** solo el **Rol 1 (Oficina / Espectador)** tiene visión directa de la habitación principal; el resto del equipo opera desde estaciones especializadas, cámaras o controles ciegos y depende de la comunicación.
- **Lista pública de salas sin base de datos:** las salas públicas transmiten latidos efímeros mediante un bróker **MQTT público (`wss://`)**, caducan solas al inactivarse o cerrarse y no almacenan datos en bases de datos.
- **Detección de plataforma y marca de agua del Host:** identifica si el jugador está en **PC** o **Móvil** (o muestra `platform not found on the server` si no se reconoce) y fija en pantalla el país/región del servidor/Host.
- **Avatares Helpy personalizados por rol:** cada puesto cuenta con su propio **Helpy** caracterizado según su tarea (ingeniero, guardia, vigilante/cámaras, audio/DJ o espectador) con animaciones reactivas.
- **Llamada de voz P2P por radio:** comunicación de voz directa vía **WebRTC** con filtro *walkie-talkie* saturado, modo **Push-to-Talk (PTT)**, control de volumen, opción de silenciar audio entrante y estática ambiental reactiva a la cercanía de amenazas.
- **Alertas rápidas sin micrófono:** panel de pings instantáneos para coordinar al equipo cuando alguien juega en silencio, sin micrófono o en entornos ruidosos.
- **Indicadores de red (Ping y estado):** medición de latencia en tiempo real (`ms`) y semáforo visual de conexión junto al alias de cada jugador en la sala para detectar caídas o desconexiones.
- **Guía rápida por rol (`¿Cómo jugar mi rol?`):** modal integrado con pasos prácticos y consejos de coordinación adaptados al puesto asignado.
- **Soporte de IA (Bots):** si juegas en solitario o faltan jugadores humanos, la IA puede cubrir los roles libres según la configuración de la sala.
- **Modo Local 2P + Atajos de teclado:** juega dos personas en el mismo dispositivo o usa atajos rápidos desde el teclado en PC.
- **Audio ambiental y jumpscares SVG:** motor de sonido con **Web Audio API**, monitores de cámara con estética CRT, mini mapa y animaciones vectoriales.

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
- **Salas públicas y privadas:** al crear una sala P2P puedes marcar si deseas publicarla en el radar público efímero o compartir solo el código de 5 caracteres.
- **Radio de voz P2P:** pulsa **LLAMAR A TODOS (RADIO)** en el lobby o durante la partida (requiere **HTTPS** y permiso de micrófono).
- **Push-to-Talk (PTT):** activa el modo PTT en la barra de radio y mantén pulsado el botón o la tecla `T` para hablar solo cuando lo necesites (ideal en móviles o ambientes con ruido).
- **Alertas rápidas:** usa los botones del panel inferior derecho para enviar avisos inmediatos al equipo.
- **Guía por rol:** pulsa **¿CÓMO JUGAR MI ROL?** / **MI ROL** en cualquier momento para ver las instrucciones de tu puesto.

### Atajos de teclado en PC
- **General (en partida):** `T` (Hablar con Push-to-Talk cuando está activo).
- **FNAF 1:** `A` (Puerta L), `Q` (Luz L), `D` (Puerta R), `E` (Luz R), `R` (Reparar).
- **FNAF 2:** `Espacio` (Linterna pasillo), `M` (Máscara), `W` (Dar cuerda Caja de Música).
- **FNAF 3:** `A` (Audio lure), `R` (Reboot sistemas), `V` (Sellar ducto oficina).
- **FNAF 4:** `A` (Puerta L), `D` (Puerta R), `S` (Vigilar cama), `F` (Linterna).

---

## 🛠️ Arquitectura y tecnologías

- **HTML5 / CSS3 / JavaScript** (aplicación autocontenida lista para GitHub Pages)
- **Tailwind CSS** para diseño y maquetación responsive
- **PeerJS (WebRTC)** para conexiones P2P de datos y chat de voz por radio
- **MQTT sobre WebSockets (`mqtt.js`)** para anuncio temporal de salas públicas sin base de datos
- **Web Audio API** para sonido ambiental, efectos, estática de proximidad y filtro de radio
- **Canvas 2D + SVG** para la oficina, monitores CRT, personajes, avatares Helpy, jumpscares y banner del repositorio (`banner-fnaf-online.svg`)

---

## 📱 Consejos para jugar mejor (PC y Celular)

- **En celular:** usa el modo **Push-to-Talk** y activa **No molestar** para evitar cortes o eco en la llamada de radio.
- **En conexiones inestables:** revisa los indicadores de `ms` en el lobby; si un compañero pierde red, las alertas rápidas siguen llegando de forma ligera.
- **Coordinación:** el rol de **Oficina / Espectador** y el de **Cámaras** deben comunicarse constantemente con quienes controlan puertas, luces, audio o máscara.

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT** (consulta el archivo `LICENSE`).
