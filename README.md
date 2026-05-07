# Recuperar teclado y mouse en KDE/X11 sin reiniciar

> Caso real resuelto en Kubuntu 24.04 con Plasma sobre X11.
> Documentado para que otros con el mismo síntoma puedan recuperar su sesión sin perder trabajo.

## Síntomas

- El cursor del mouse no se mueve. Touchpad y mouse no hacen clic.
- El teclado físico solo escribe en el **menú KDE (Kickoff/plasmashell)**. En Konsole, KRunner, Firefox, Kate, OnlyOffice: nada.
- `Alt+Tab` no cambia foco.
- Hay trabajo abierto sin guardar y no se quiere reiniciar.

## Causa raíz

Dos fallos combinados en X11:

1. **Todos los slave devices de entrada quedaron `floating`**. Ningún teclado, mouse o touchpad estaba adjunto a los `Virtual core pointer` o `Virtual core keyboard`. El kernel los seguía viendo (`/proc/bus/input/devices`), pero X no los conectaba a las apps cliente. Disparador típico: un reinicio o crash de `fcitx5`/`ibus`, o algún proceso que ejecutó `xinput float`.

2. **KWin_x11 con uptime largo acumuló estado roto en el focus dispatch**. Aun después de reatachar los devices, KWin solo entregaba foco a `plasmashell`. Por eso únicamente el menú KDE recibía teclas.

## Diagnóstico (read-only, no cambia nada)

Todo se ejecuta como el usuario gráfico, con `DISPLAY` y `XAUTHORITY` correctos:

```bash
export DISPLAY=:0

# Identificar XAUTHORITY del Xorg activo
PID_XORG=$(pgrep -u "$USER" Xorg | head -1)
sudo cat /proc/$PID_XORG/environ | tr '\0' '\n' | grep -E 'DISPLAY|XAUTH'

# Por ejemplo, en sesiones SDDM:
export XAUTHORITY=/run/sddm/xauth_XXXXXX
```

### 1. Estado de los devices en X

```bash
xinput list
```

Si ves los devices con `∼` y `[floating slave]` en lugar de aparecer bajo los core como `↳ ... [slave pointer (2)]` o `[slave keyboard (3)]`, esa es la **causa #1**.

Ejemplo de estado roto:

```
⎡ Virtual core pointer            id=2   [master pointer  (3)]
⎜   ↳ Virtual core XTEST pointer  id=4   [slave  pointer  (2)]
⎣ Virtual core keyboard           id=3   [master keyboard (2)]
    ↳ Virtual core XTEST keyboard id=5   [slave  keyboard (3)]
∼ AT Translated Set 2 keyboard    id=12  [floating slave]   ← ROTO
∼ MSFT0002:00 04F3:31B8 Touchpad  id=9   [floating slave]   ← ROTO
∼ MSFT0002:00 04F3:31B8 Mouse     id=8   [floating slave]   ← ROTO
∼ USB Keyboard                    id=13  [floating slave]   ← ROTO
```

### 2. Estado del foco

```bash
xprop -root _NET_ACTIVE_WINDOW _NET_SUPPORTING_WM_CHECK _NET_WM_NAME
xdotool getwindowfocus getwindowname
```

Si la ventana activa es siempre `Plasma`/`plasmashell` o si `_NET_ACTIVE_WINDOW` es `0x0` cuando intentas activar otra ventana: **causa #2 (KWin focus roto)**.

### 3. Test del path X11

Confirma que el camino X11 hacia las apps sigue vivo:

```bash
WID=$(xdotool search --name "Konsole" | head -1)
xdotool windowactivate --sync $WID
xdotool type --window $WID --delay 30 'TEST_X11_PATH'
```

- Si el texto **aparece** en Konsole: X11 funciona, problema confirmado en devices/foco. Procede a la solución.
- Si **no aparece**: cuelgue más profundo (Xorg dañado, KWin sin compositor). Esta guía no aplica directamente.

### 4. Test pasivo del kernel

Para descartar problema de hardware o driver:

```bash
sudo timeout 5 libinput debug-events --show-keycodes
```

Mientras corre, presiona teclas y mueve el mouse. Si el kernel sí ve eventos, el problema está en X (no en kernel/driver).

## Solución

### Fase 1: Reattach de devices

A partir de los IDs que viste con `xinput list`:

```bash
# Pointers (mouse, touchpad) → master pointer (id 2)
xinput reattach <ID_MOUSE>     2
xinput reattach <ID_TOUCHPAD>  2
xinput reattach <ID_USB_MOUSE> 2

# Keyboards y consumer/system controls → master keyboard (id 3)
xinput reattach <ID_AT_KEYBOARD>  3
xinput reattach <ID_USB_KEYBOARD> 3
xinput reattach <ID_EXTRA_KEYS>   3
```

Verifica con `xinput list`: deben aparecer ahora bajo `Virtual core pointer` y `Virtual core keyboard` con `[slave pointer (2)]` o `[slave keyboard (3)]`.

> **Reversible:** `xinput float <id>` deshace el reattach.

### Fase 2: Reemplazar KWin sin matar la sesión

Si tras la Fase 1 el teclado físico aún no llega a las apps cliente, o el foco se queda atascado en plasmashell cada vez que tocas la tecla `Super`:

```bash
# Liberar grabs y modificadores atascados
xdotool key XF86Ungrab
xdotool keyup ctrl alt shift super meta

# Reemplazar el window manager — las apps NO se cierran
nohup kwin_x11 --replace > /tmp/kwin-rescate.log 2>&1 &
disown
```

Qué pasa exactamente:

- **Cambia:** el proceso de KWin (PID nuevo). El nuevo se hace cargo del compositing, decoraciones y atajos.
- **Cambia momentáneamente (1-3 s):** decoraciones de ventana pueden verse incompletas mientras el nuevo KWin redibuja todo.
- **No cambia:** apps abiertas, posición de ventanas, workspaces, configuración (`~/.config/kwinrc`), atajos.

Verifica:

```bash
pgrep -af kwin_x11                     # PID debe ser nuevo
tail -20 /tmp/kwin-rescate.log         # OpenGL inicializado, sin errores fatales
xdotool getwindowfocus getwindowname   # foco coherente con la ventana al frente
```

Si alguna ventana queda con decoración rota tras el replace, `Alt+arrastrar` la fuerza a redibujarse.

## Cuándo NO usar esto

- **Sesión Wayland.** `xinput` no aplica. Buscá otro enfoque (logs de `kwin_wayland`, `libinput debug-events`, reiniciar `kwin_wayland` con sumo cuidado o cambiar de sesión).
- **Pantalla totalmente congelada** y `xdotool` no entrega texto a ninguna ventana: probable cuelgue de Xorg. `kwin_x11 --replace` no resuelve eso.
- **Devices ausentes en `/proc/bus/input/devices`**: problema de kernel/driver. Recargá los módulos:
  ```bash
  sudo modprobe -r i2c_hid_acpi i2c_hid
  sleep 1
  sudo modprobe i2c_hid i2c_hid_acpi
  ```

## Acceso desde otro equipo (SSH)

Si tu único punto de entrada es SSH desde otra máquina o un teléfono con Termux:

```bash
ssh usuario@equipo

# Detectar Xorg activo y su XAUTHORITY
PID_XORG=$(pgrep Xorg | head -1)
sudo cat /proc/$PID_XORG/environ | tr '\0' '\n' | grep -E 'DISPLAY|XAUTH'

export DISPLAY=:0
export XAUTHORITY=/run/sddm/xauth_XXXXXX   # según lo detectado
export XDG_RUNTIME_DIR=/run/user/$(id -u)
```

Y de ahí ejecutar las fases 1 y 2 normales.

Tip: capturar pantalla del display remoto para ver qué pasa sin estar en consola física:

```bash
import -window root /tmp/captura.png
# y desde tu equipo:
scp usuario@equipo:/tmp/captura.png .
```

## Cómo evitar que vuelva a pasar

- No dejar `kwin_x11` con uptime de muchas semanas si trabajás 24/7. Cerrar la sesión cada cierto tiempo.
- Si `fcitx5`/`ibus` se reinicia o crashea y notás algo raro en input, verificar `xinput list` antes de que el problema empeore.
- Aplicar las actualizaciones del sistema cuando avisan; muchos fixes a KWin se han colado con esos updates.

## Créditos

Caso diagnosticado y resuelto en mayo de 2026.

- Equipo: Lenovo IdeaPad 5 14IAL7
- SO: Kubuntu 24.04.4 LTS, kernel 6.14, Plasma sobre X11
- Acceso usado durante el rescate: SSH desde Termux en Android

Si esta guía te sirvió, abrí un issue o PR contando tu caso para enriquecer la documentación.

## Licencia

MIT.
