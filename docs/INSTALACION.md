# Instalar SPTS Guardian en Windows

[English](INSTALLATION.md) · [Volver al inicio](../README.md)

Usa Windows 10 u 11 de 64 bits y el cliente de escritorio de Roblox. Activa el OCR en inglés. No necesitas Python ni una cuenta de Discord.

## Comprueba el archivo

Elige el [instalador](https://github.com/Alpha1700/spts-guardian-by-alpha/releases/download/v1.0.0-beta.2/SPTS-Guardian-v1.0-Beta-Setup.exe) o el [ZIP portátil](https://github.com/Alpha1700/spts-guardian-by-alpha/releases/download/v1.0.0-beta.2/SPTS-Guardian-v1.0-Beta-Portable.zip) de la [versión beta](https://github.com/Alpha1700/spts-guardian-by-alpha/releases/tag/v1.0.0-beta.2). Abre PowerShell en la carpeta de descargas y ejecuta el comando que corresponda.

```powershell
Get-FileHash -Algorithm SHA256 .\SPTS-Guardian-v1.0-Beta-Setup.exe
Get-FileHash -Algorithm SHA256 .\SPTS-Guardian-v1.0-Beta-Portable.zip
```

Compara los 64 caracteres con [SHA256SUMS.txt](../SHA256SUMS.txt). Confirma la suma con Alpha por un canal de confianza. La beta no tiene firma digital. Si el valor no coincide o Windows bloquea el archivo, detente. No desactives el antivirus.

## Instalación y primera sesión

- Portátil — Haz clic derecho en el ZIP y elige Extraer todo. En la carpeta SPTS Guardian, abre Guardian.exe. Conserva la carpeta _internal a su lado.
- Instalador — Abre el archivo que termina en -Setup.exe. Confirma la instalación para tu usuario y abre Guardian desde Inicio.
Ambas opciones comparten los datos de tu usuario de Windows. Cierra cualquier versión anterior. Antes de actualizar, guarda una copia privada de `%LOCALAPPDATA%\SPTS Guardian` con el programa cerrado.

## Primera sesión
1. Entra en SPTS desde la aplicación de Roblox para Windows. Deja el juego en inglés. Si puedes, empieza con 1920 × 1080 y escala del 100 %. Coloca la pesa en la ranura 6.

2. Abre Guardian y selecciona Español. Si no aparece el asistente, pulsa Asistente de configuración en el panel. Elige Roblox. Actualizar ventanas vuelve a buscar ventanas abiertas.

3. Pulsa cada paso en Guardian y vuelve al juego antes de cuatro segundos. Captura HUD con los menús cerrados, Info con el total de Fist Strength, Pesas con el menú abierto (tecla 6), Ganancias cuando aparezca un aviso rojo de FS y Registro de derrotas con tus entradas personales.

4. Puedes omitir Discord. Elige Mejor disponible, activa las mejoras y selecciona las opciones de recuperación. Ejecuta el diagnóstico. Un panel cerrado puede aparecer en amarillo. Guarda la configuración sin activar el inicio automático.

5. En Entrenamiento elige Solo observación. Pulsa Iniciar y vuelve al juego. Comprueba que la FS coincide con Info. Detén la sesión antes de cambiar de modo.

6. Elige Recuperación completa, pulsa Iniciar y vuelve a Roblox. Mantén el juego en primer plano. Comprueba la pesa disponible y tres ganancias distintas de FS. Prueba la recuperación durante el juego normal.

7. Si el cursor se mueve de forma inesperada, pulsa F9. Teclas predeterminadas: F6 iniciar o reanudar, F7 pausa, F8 detener, F9 parada de emergencia, F10 superposición y F11 captura de diagnóstico. Revisa los ajustes si las cambiaste.

## Actualización y desinstalación
Cierra Guardian. Extrae la nueva versión en otra carpeta o vuelve a ejecutar el instalador. Revisa la calibración si cambias de pantalla. Para quitar la aplicación, desactiva el inicio con Windows, cierra Guardian y elimina la carpeta portátil o la instalación en `%LOCALAPPDATA%\Programs\SPTS Guardian` y su acceso directo. Consulta [Privacidad](../PRIVACY.md) antes de borrar tus datos.

![Calibración en español](../assets/calibration-es.png)

[Ayuda en Discord](https://discord.gg/dU5cbvhYzG) · [Solución de problemas](../TROUBLESHOOTING.md) · [Privacidad](../PRIVACY.md)
