# MetaInterConnect

Puente entre tus gafas **Ray-Ban Meta** y tu PC con Windows: audio y presencia se mueven solos entre el móvil y el ordenador, sin tocar nada.

## Características

- **Auto-handoff por actividad de audio**: cuando el PC reproduce sonido, las gafas se conectan solas; cuando se quedan en silencio, vuelven al móvil.
- **Handoff al bloquear la sesión**: al bloquear Windows las gafas se liberan para el teléfono; al desbloquear, el estado se reconcilia solo.
- **Modo competitivo**: desactiva el servicio Hands-Free Telephony y los efectos de audio de Windows en el dispositivo BT para que nada pueda arrastrar las gafas a mono HFP en mitad de una partida.
- **Icono en bandeja** con el estado del enlace (En PC / En móvil / Retenido) y menú para conectar, devolver al celular, alternar auto-handoff, modo competitivo y salir.
- **CLI completo** para scripting: `daemon`, `connect`, `disconnect`, `competitivo on|off`, `devices`, `set-default`.
- Servidor IPC local (`127.0.0.1`) para control externo del daemon.

## Instalación

**Opción A — Junto Hub** (recomendado):

```powershell
irm https://raw.githubusercontent.com/junto-1/junto-hub/main/install.ps1 | iex
```

Elige `meta-interconnect` en el menú.

**Opción B — manual:** descarga `MetaInterConnect-v0.1.0-win64.zip` desde [Releases](https://github.com/junto-1/MetaInterConnect/releases), descomprímelo y ejecuta `meta-interconnect.exe`.

**Requisitos:** Windows 10/11 x64 con Bluetooth, y las gafas Ray-Ban Meta enlazadas como dispositivo de audio Bluetooth.

## Uso rápido

1. Ejecuta `meta-interconnect.exe` (arranca el daemon con su icono en bandeja).
2. Configura el dispositivo en `%APPDATA%\MetaInterConnect\config.toml` si tus gafas no se llaman "RB Meta".
3. Desde la bandeja o la CLI:

   ```powershell
   meta-interconnect connect      # gafas -> PC
   meta-interconnect disconnect   # gafas -> móvil
   meta-interconnect competitivo on
   meta-interconnect devices      # diagnostico BT/audio
   ```

## Código fuente / Patreon

MetaInterConnect es *source-available*: el código fuente completo está disponible para supporters en [Patreon](https://www.patreon.com/c/Junto777). El binario de este repositorio es gratuito.
