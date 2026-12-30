# Changelog

## [v1.0.0-beta.2](https://github.com/Alpha1700/spts-guardian-by-alpha/releases/tag/v1.0.0-beta.2) · Closed beta

- Added a Discord community button to the sidebar, the official invitation to About and help links to the setup wizard, in English and Spanish. Guardian asks before opening the browser.
- The invitation can be replaced in `_internal/assets/community.json` without a new build. An invite saved under About takes priority.
- Simplified the usage wording in the app, installer and documentation.
- Settings, calibration, history and stored credentials carry over. No training changes.

### Cambios

- Botón de la comunidad de Discord en la barra lateral, invitación oficial en Acerca de y enlaces de ayuda en el asistente, en español e inglés. Guardian pregunta antes de abrir el navegador.
- La invitación se puede cambiar en `_internal/assets/community.json` sin crear otra versión. Tiene prioridad la que guardes en Acerca de.
- Textos de uso más sencillos en la aplicación, el instalador y la documentación.
- Se conservan los ajustes, la calibración, el historial y las credenciales. Sin cambios en el entrenamiento.

## [v1.0.0-beta.1](https://github.com/Alpha1700/spts-guardian-by-alpha/releases/tag/v1.0.0-beta.1) · Closed beta

### Changes since RC3

- Window, dashboard, wizard, About and installer identify the beta.
- Spanish updates cover file dialogs, version labels, dynamic status text, notification terminology and migration errors. Calibration identifiers remain independent of translated labels.
- Added a local schema version, pre-upgrade snapshots, sequential migration steps, interrupted-upgrade recovery and protection against newer settings formats. Existing event selections are retained.
- Prepared bilingual installation, troubleshooting, feedback, privacy and release notes. No new training modes.

### Inherited from RC3

- Fist Strength only. 21 weight tiers, visual availability checks, decimal point and comma inputs, gain verification, local history, projections and optional Discord alerts.
- Seven-step setup, manual calibration, observation mode, emergency stop, recovery after a detected defeat or rejoin, and checks-only diagnostic exports.

### Known limitations

- Unsigned. No clean Windows 10/11 machine installation, Start menu rollback or uninstall trial on this build.
- Simulated display tests do not establish live OCR accuracy. English Roblox labels required. Focus changes, lag, scaling, multiple monitors and UI changes can affect detection.
- Names may be ambiguous. Estimated time is distinct from the game timer. Webhook retries may duplicate a message. Redaction can miss private content.
- No fresh live evidence for consecutive rejoins, repeated deaths, Discord delivery or 24–72 hour unattended use. Supervise the beta. Do not intentionally reset your character to test it.
- The interface is bilingual. Technical logs, diagnostic keys, native operating system prompts and game labels may use other languages. No automatic online updates.

### Cambios desde RC3

- La ventana, el panel, el asistente, la información y el instalador identifican la beta.
- Se completaron textos en español de archivos, versión, estados, avisos y errores de migración. Las claves internas de calibración se conservan.
- El esquema local tiene versión, copias previas y recuperación de migraciones interrumpidas. Se conservan los eventos elegidos. Se rechazan esquemas posteriores incompatibles.
- Se incluyen guías, diagnóstico, formulario, privacidad y notas bilingües.

### Funciones de RC3

- Solo FS. 21 pesas, comprobación visual, punto y coma decimales, verificación de ganancias, historial local, proyecciones y avisos opcionales de Discord.
- Asistente de siete pasos, calibración manual, observación, parada de emergencia, recuperación tras derrota o reconexión y exportación de comprobaciones.

### Limitaciones conocidas

- Sin firma digital. No se han probado la instalación en equipos limpios con Windows 10 y 11, la reversión ni la desinstalación de esta versión.
- Las simulaciones no garantizan el OCR real. Roblox debe estar en inglés. El foco, la latencia, la escala, varios monitores y los cambios de interfaz pueden afectar a la detección.
- Los nombres pueden ser ambiguos. El tiempo estimado es distinto al del juego. Los reintentos pueden duplicar avisos. Las máscaras pueden dejar datos visibles.
- Faltan pruebas en vivo de reconexiones y muertes consecutivas, entregas de Discord y sesiones de 24 a 72 horas. Supervisa la beta. No reinicies tu personaje para probarla.
- Los registros técnicos, las claves de diagnóstico, los avisos del sistema y las etiquetas del juego pueden usar otros idiomas. Las actualizaciones en línea están desactivadas.

[Release notes](releases/v1.0.0-beta.2.md) · [Setup](docs/INSTALLATION.md)
