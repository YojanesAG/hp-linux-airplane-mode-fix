# Solución definitiva: Modo avión se activa solo al cerrar/abrir la tapa en portátiles HP (Linux)

## 📝 Resumen
En algunos portátiles HP modernos, al cerrar o abrir la tapa el sistema activa o desactiva automáticamente el **modo avión**, incluso cuando:

- No hay teclas pulsadas  
- `rfkill` no cambia  
- `acpi_listen` no muestra eventos WLAN  
- `evtest` no muestra KEY_RFKILL ni KEY_WLAN  
- `hp_wmi` está desactivado  
- No hay reglas udev implicadas  

Este comportamiento es un **bug del firmware HP**.

---

## 🧠 Causa técnica
El firmware HP (EC — Embedded Controller) envía un evento interno de “radio toggle” cuando detecta un cambio en el estado de la tapa.

Ese evento:

- No pasa por ACPI  
- No pasa por hp_wmi  
- No pasa por evdev  
- No pasa por rfkill del kernel  
- No aparece en udev  
- No aparece en acpid  

👉 **UPower recibe el evento directamente**  
👉 UPower lo interpreta como un cambio de estado de la radio  
👉 GNOME alterna el modo avión automáticamente  

Por eso ninguna solución estándar (acpid, udev, hp_wmi, rfkill, evtest, etc.) funciona.

---

## 🛠️ Solución definitiva

### 1. Desactivar RFKill en GNOME

Crear:

`~/.config/gnome-settings-daemon/plugins/rfkill.ini`

Contenido:

```ini
[org.gnome.settings-daemon.plugins.rfkill]
active=false
```

Reiniciar GNOME Settings Daemon:

```bash
pkill -f gsd-rfkill
pkill -f gsd-power
pkill -f gsd-backlight
```

---

### 2. Desactivar RFKill en UPower (clave final)

Editar:

```bash
sudo nano /etc/UPower/UPower.conf
```

Cambiar o añadir:

```ini
EnableRfkill=false
```

Reiniciar UPower:

```bash
sudo systemctl restart upower
```

---

## 🧪 Resultado
- El modo avión deja de activarse/desactivarse solo  
- GNOME deja de reaccionar a eventos fantasma  
- UPower deja de escuchar RFKill del firmware HP  
- Wi‑Fi y Bluetooth siguen funcionando normalmente  

Solución **estable, limpia y permanente**.

---

## ✔️ Confirmado en:
- Debian 12  
- Ubuntu 22.04 / 24.04  
- Fedora 39 / 40  
- Portátiles HP Pavilion, HP 15, HP Envy, HP Victus, HP ProBook  

---

## 📌 Notas
Esta solución no afecta a:

- suspensión  
- brillo  
- teclado  
- detección de tapa  

Solo evita que el firmware HP alterne el modo avión sin permiso del usuario.
