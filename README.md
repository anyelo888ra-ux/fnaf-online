# 🐻 FNAF ONLINE // P2P & Local Co-Op

Juego multijugador cooperativo asimétrico inspirado en **Five Nights at Freddy's (FNAF 1 a FNAF 4)** para **1 a 4 jugadores**, sin servidor propio gracias a conexiones **P2P (PeerJS / WebRTC)** y modo **Local 2P**.

> 🌐 **Jugar en web:** [anyelo888ra-ux.github.io/fnaf-online/](https://anyelo888ra-ux.github.io/fnaf-online/)

---

## ✨ Características principales

* **4 capítulos jugables (FNAF 1, FNAF 2, FNAF 3 y FNAF 4):** cada uno con mecánicas y peligros propios (puertas/luces/batería, máscara/oxígeno/caja de música, señuelo de audio/reboot/ventilación, puertas/cama/linterna).
* **Jugabilidad asimétrica:** solo el rol de **Oficina / Espectador** ve la habitación principal; los demás roles operan desde sus terminales, cámaras o controles especializados y se coordinan con el equipo.
* **Avatares Helpy por rol:** cada rol cuenta con su propio avatar **Helpy** personalizado según su función y animaciones reactivas.
* **Llamada de voz P2P por radio:** comunicación de voz directa vía WebRTC con filtro de audio tipo *walkie-talkie* saturado.
* **Soporte de IA (Bots):** completa automáticamente los roles vacíos si juegas solo o con menos de 4 personas.
* **Modo Local 2P + Atajos de teclado:** juega en el mismo dispositivo o usa atajos rápidos en PC.
* **Audio ambiental y jumpscares SVG:** motor de sonido con Web Audio API, cámaras CRT con mapa y animaciones vectoriales.

---

## 🎮 Controles y atajos rápidos

### General
* **Alertas rápidas:** botones en el panel lateral para avisar al equipo al instante.
* **Radio de voz:** pulsa **LLAMAR A TODOS (RADIO)** en el lobby o en partida (requiere permiso de micrófono y HTTPS).

### Atajos en PC
* **FNAF 1:** `A` / `Q` (Puerta / Luz Izq), `D` / `E` (Puerta / Luz Der), `R` (Reparar).
* **FNAF 2:** `Espacio` (Linterna pasillo), `M` (Máscara), `W` (Dar cuerda).
* **FNAF 3:** `A` (Audio), `R` (Reboot), `V` (Ducto oficina).
* **FNAF 4:** `A` / `D` (Puertas L/R), `S` (Cama), `F` (Linterna).

---

## 🛠️ Tecnologías usadas

* **HTML5 / CSS3 / JavaScript** (en un solo `index.html`)
* **Tailwind CSS** para la interfaz
* **PeerJS (WebRTC)** para multijugador P2P y voz
* **Web Audio API** para efectos, ambiente y filtro de radio
* **Canvas + SVG** para oficina, cámaras, animatrónicos y jumpscares

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT** (consulta el archivo `LICENSE`).
