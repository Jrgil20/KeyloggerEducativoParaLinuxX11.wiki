<!-- markdownlint-disable MD010 -->
# REPORTE DE INSTALACIÓN — Linux Mint Debian Edition 6 (LMDE 6, Cinnamon) + Firewall

## Datos de Identificación

| Apellido, Nombre | Cédula | Nro. Práctica | Fecha |
| :-: | :-: | :-: | :-: |
| Hidalgo, David | 29827224 | 2 | 12-19-2025 |

**Grupo:** 2

---

## Contexto del Escenario

Instalación documentada de **Linux Mint Debian Edition 6 (LMDE 6)** usando el entorno de escritorio **Cinnamon** en un laboratorio controlado (PC físico o máquina virtual). Como hardening post‑instalación, se habilita el **firewall (UFW)** y se verifica su estado.

---

## Objetivos de la Práctica

- Instalar LMDE **6** (edición **Cinnamon**) de forma limpia.
- Verificar versión del sistema, kernel y escritorio instalado.
- Activar y verificar el **firewall UFW** con una política base segura.
- Generar evidencias (capturas y salidas de comandos) con timestamps.

---

## Requisitos Técnicos (Entorno de Laboratorio)

- **Host/Equipo:** \[Laptop/PC o Hipervisor] (CPU: \[x], RAM: \[x] GB, Disco: \[x] GB)
- **Tipo de instalación:** \[VM / Bare metal]
- **ISO:** LMDE 6 Cinnamon ( página de descarga: [LMDE 6](https://www.linuxmint.com/edition.php?id=308) )
- **Medio de instalación:** \[USB booteable / ISO montada en VM]
- **Red:** \[NAT/Bridged/Host‑Only] (IP esperada: \[x.x.x.x])
- **Herramientas (host):** Rufus/Ventoy/Etcher (si USB), VirtualBox/VMware (si VM)
- **Herramientas (target):** `apt`, `ufw`, `systemctl`, `ip`

---

## Verificación previa (antes de instalar)

1. Confirmar integridad del ISO (en host):

    ```bash
    # En Linux (host)
    sha256sum LMDE-6-Cinnamon-64bit.iso
    # Comparar con el SHA256 publicado en la página de LMDE
    ```

    ```powershell
    # En Windows (host)
    Get-FileHash .\LMDE-6-Cinnamon-64bit.iso -Algorithm SHA256
    ```

2. Preparar medio de instalación:

    - **USB:** crear booteable con Rufus/Etcher/Ventoy.
    - **VM:** adjuntar ISO al lector óptico virtual.

3. (Opcional) Ajustes recomendados en VM:

    - 2 CPU, 4 GB RAM (mínimo), 50+ GB disco
    - EFI habilitado (si aplica)
    - Video: 128 MB + aceleración 3D (si disponible)

---

## FASE 1: PREPARACIÓN DEL ENTORNO (10 minutos)

### Objetivo

Dejar listo el medio de instalación y verificar que el hardware/VM funciona correctamente antes de escribir cambios en disco.

### Tareas

#### 1.1 Evidencia de arranque (2 min)

- Iniciar desde USB/ISO.
- Tomar captura del **boot menu** y selección de “Start LMDE” o equivalente.

#### 1.2 Live Session y verificación rápida (8 min)

En la sesión live (sin instalar), ejecutar:

```bash
# Ver red y hora
ip a
date

# Ver entorno gráfico (debe reflejar Cinnamon en la edición correspondiente)
echo $XDG_CURRENT_DESKTOP
```

**Documentar:** si hay problemas de video/red antes de instalar.

---

## FASE 2: INSTALACIÓN DEL SISTEMA (20 minutos)

### Objetivo FASE 2

Completar la instalación de LMDE 6 con Cinnamon, creando un usuario local.

### Tareas FASE 2

#### 2.1 Asistente de instalación (idioma/teclado) (5 min)

- **Idioma:** \[Español]
- **Distribución de teclado:** \[Latinoamericano/Español]
- (Opcional) conectarse a red durante la instalación (si no conectarse después)

**Evidencia:** captura del paso de idioma y teclado.

#### 2.2 Particionado y disco (10 min)

Elegir una opción según el laboratorio:

- **Opción A (recomendada en VM):** “Borrar disco e instalar LMDE”.
- **Opción B (dual boot):** particionado manual.

Sugerencia de particiones (si manual):

- `/` (ext4) ≥ 20 GB
- `swap` (opcional si RAM baja)

**Evidencia:** captura de la pantalla de particiones.

#### 2.3 Usuario y nombre del equipo (5 min)

- **Nombre del equipo:** \[mint-lab-XX]
- **Usuario:** \[usuario]
- **Contraseña:** \[definir]

**Nota:** indicar si se activó cifrado (si fue parte del requerimiento del laboratorio).

---

## FASE 3: POST‑INSTALACIÓN Y ACTUALIZACIONES (15 minutos)

### Objetivo FASE 3

Actualizar el sistema y validar que la instalación quedó correcta.

### Tareas FASE 3

#### 3.1 Verificación de versión y escritorio (5 min)

```bash
# Versión del sistema
cat /etc/os-release
lsb_release -a || true
# En LMDE puede existir /etc/linuxmint/info; usar si está presente
cat /etc/linuxmint/info || true

# Entorno Cinnamon
cinnamon --version
echo $XDG_CURRENT_DESKTOP
```

#### 3.2 Actualización del sistema (10 min)

```bash
sudo apt update
sudo apt -y upgrade
sudo apt -y autoremove
```

---

## FASE 4: HARDENING BÁSICO — FIREWALL (UFW) (10 minutos)

### Objetivo FASE 4

Habilitar el firewall UFW y aplicar una política base.

### Tareas FASE 4

#### 4.1 Instalar/confirmar UFW (2 min)

```bash
sudo apt update
sudo apt -y install ufw
ufw --version
```

#### 4.2 Política base y activación (6 min)

> Si el equipo requiere SSH u otro servicio entrante, abrirlo explícitamente antes o inmediatamente después de habilitar.

```bash
# Política recomendada (desktop/lab general)
sudo ufw default deny incoming
sudo ufw default allow outgoing

# (Opcional) Permitir SSH si aplica
# sudo ufw allow 22/tcp

# Habilitar firewall
sudo ufw enable
```

#### 4.3 Verificación (2 min)

```bash
sudo ufw status verbose
sudo systemctl status ufw --no-pager
```

**Evidencia:** captura/registro de `sudo ufw status verbose`.

---

## FASE 5: INFECCIÓN

### Objetivo FASE 5

Describir, **a alto nivel y con enfoque Blue Team**, cómo se materializa la infección en el laboratorio **desde el vector web** (clicker) hasta el **punto de ejecución** del artefacto, identificando:

- **Precondiciones** (usuario, permisos, contexto de ejecución).
- **Pasos de la cadena** (navegación → descarga → extracción → ejecución).
- **Puntos de control/detección** por fase (navegador, filesystem, procesos, red, persistencia).
- **Evidencias** mínimas a recolectar.

> Nota (seguridad/ética): este reporte describe la cadena de infección **para fines defensivos**. La ejecución de artefactos debe realizarse **solo** con autorización explícita del laboratorio/docente y en entorno aislado. En esta guía no se incluyen instrucciones operativas para “cómo ejecutar” el `.sh`.

### Cadena de infección (alto nivel)

1. **Acceso al vector de entrada (web):** el usuario abre en el navegador la URL del laboratorio (sitio tipo “clicker”).
2. **Interacción y entrega (delivery):** tras completar la interacción requerida por el sitio, se habilita una descarga (artefacto comprimido, típicamente un `.zip` con contraseña).
3. **Descarga local del artefacto:** el archivo se guarda en el directorio de descargas del usuario (p. ej. `~/Downloads/`) con un nombre específico (registrar nombre exacto).
4. **Extracción del contenedor:** el usuario descomprime el `.zip` usando la contraseña provista por el ejercicio (la contraseña **no** se documenta en el reporte). Dentro del contenedor se encuentra un script `.sh`.
5. **Punto de ejecución:** el script `.sh` se ejecuta en el sistema (bajo el usuario actual o escalando privilegios según su contenido). A partir de este punto, el script puede:
    - desplegar archivos/artefactos (en rutas temporales o persistentes),
    - modificar permisos,
    - configurar persistencia (cron/systemd/autostart),
    - realizar comunicaciones de red (descarga de segunda etapa / exfiltración),
    - recolectar información (incluyendo pulsaciones, si el ejercicio simula keylogging).

### Precondiciones y supuestos (documentar)

- Usuario que inicia la descarga: \[usuario]
- Navegador utilizado: \[Firefox/Chromium]
- Contexto: \[VM aislada / host-only / sin acceso a LAN]
- Privilegios durante el “punto de ejecución”: \[usuario normal / elevación requerida / no aplica]

### Puntos de detección / evidencia por etapa

- **Web (vector):** historial del navegador, URL exacta, hora de inicio/fin, nombre del archivo descargado, tamaño del `.zip`.
- **Filesystem (descarga/extracción):** hashes (SHA256) del `.zip` y del `.sh`, ruta exacta de almacenamiento, timestamps (mtime/ctime), permisos del `.sh`.
- **Proceso (ejecución):** nombre del intérprete usado (p. ej. `bash`), árbol de procesos si se genera “segunda etapa”, comandos invocados por el script (si se identifican por análisis estático).
- **Red:** dominios/IPs objetivo (si aparecen en el `.sh`), puertos, intentos de conexión.
- **Persistencia:** entradas en `cron`, unidades `systemd` nuevas o habilitadas, `.desktop` en `~/.config/autostart`, modificaciones a `~/.bashrc`/`~/.profile`.

### Evidencias mínimas sugeridas (Blue Team)

- Captura del sitio y del momento de descarga.
- Hash SHA256 del `.zip` descargado y del `.sh` extraído.
- Listado del contenido del `.zip` (sin ejecutar nada).
- Extractos relevantes del `.sh` (redactando secretos si hubiera).
- Lista de IOCs preliminares: nombres de archivos, rutas, URLs/IPs, servicios/tareas potenciales.

---

## FASE 6: RECREACIÓN CONTROLADA DEL VECTOR DE ENTRADA Y ANÁLISIS ESTÁTICO (15–20 minutos)

### Objetivo FASE 6

Documentar la **cadena de entrega** (payload delivery) del laboratorio desde la web “clicker” y realizar **análisis estático** del artefacto entregado (**.zip con contraseña** y **.sh interno**) **sin ejecutarlo**, registrando evidencias e IOCs.

> Nota de seguridad (Blue Team): en esta fase **no se ejecuta** el `.sh`. Solo se descarga, preserva y analiza su contenido en un entorno controlado.

### Tareas FASE 6

#### 6.1 Evidencia del vector web (5 min)

1. Abrir la URL del laboratorio:  
    `https://jrgil20.github.io/Clicker_payload-delivery-service/`
2. Completar el “clicker” hasta que habilite la descarga.
3. **Capturar evidencia**:
    - pantalla del sitio y del momento de descarga
    - nombre del archivo descargado y ruta (por ejemplo, `~/Downloads/`)

#### 6.2 Preservación del artefacto y huellas (5–7 min)

Mover el archivo a un directorio de cuarentena y calcular hashes:

```bash
mkdir -p ~/cuarentena_lab/payloads
mv ~/Downloads/*.zip ~/cuarentena_lab/payloads/ 2>/dev/null || true
ls -lah ~/cuarentena_lab/payloads

# Hashes para trazabilidad
sha256sum ~/cuarentena_lab/payloads/*.zip | tee ~/cuarentena_lab/payloads/hashes_sha256.txt
```

**Evidencia:** salida de `ls -lah` y `sha256sum`.

#### 6.3 Inspección del ZIP y extracción segura (5–8 min)

1. Listar contenido **sin extraer**:

    ```bash
    unzip -l ~/cuarentena_lab/payloads/*.zip
    ```

2. Extraer en carpeta controlada **solo para lectura/análisis** (usar la contraseña provista por el ejercicio, pero **no incluirla** en el reporte):

    ```bash
    mkdir -p ~/cuarentena_lab/extract
    cd ~/cuarentena_lab/extract
    # Ingresar la contraseña cuando la pida
    unzip ~/cuarentena_lab/payloads/*.zip
    ls -lah
    ```

3. Revisar el `.sh` **sin ejecutarlo**:

    ```bash
    # Reemplazar script.sh por el nombre real encontrado
    sed -n '1,200p' script.sh
    grep -nE 'curl|wget|nc|bash -c|chmod|chown|crontab|systemctl|/etc/systemd|\.bashrc|\.profile|autostart|ssh|ufw|iptables' -n script.sh || true
    ```

**Qué documentar (en texto):**

- nombre exacto del `.sh`
- acciones observadas (por ejemplo: creación/copia de archivos, cambios de permisos, persistencia por `cron`/`systemd`, recolección de teclas, exfiltración)
- rutas/servicios/archivos mencionados (IOCs) **sin ejecutar**

**Evidencia:** capturas o pegado de:

- `unzip -l`
- `ls -lah` del directorio extraído
- fragmentos relevantes del `.sh` (redactando secretos/credenciales si aparecieran)

---

## FASE 7: DETECCIÓN, BÚSQUEDA DE IOCs, CONTENCIÓN Y ERRADICACIÓN (20–30 minutos)

### Objetivo FASE 7

Realizar una **búsqueda defensiva** (threat hunting) basada en lo observado en el `.sh`, validar si habría **persistencia** y **actividad sospechosa**, y definir acciones de **contención y remediación** en LMDE 6.

### Tareas FASE 7

#### 7.1 Hunting rápido (procesos, red, logs) (8–10 min)

```bash
# Procesos y árbol
ps auxf | head -n 50

# Conexiones y puertos
ss -tulpn
ss -tpn | head -n 50

# Logs del sistema (últimos eventos)
journalctl -p warning --since "today" --no-pager | tail -n 200
```

**Evidencia:** salida de `ss -tulpn` y `journalctl`.

#### 7.2 Revisión de persistencia (10–12 min)

```bash
# Cron (usuario y sistema)
crontab -l || true
sudo ls -lah /etc/cron.* /var/spool/cron/crontabs 2>/dev/null || true

# Systemd: servicios/timers instalados o habilitados
systemctl list-unit-files --type=service --no-pager | grep -E 'enabled|generated' | head -n 80
systemctl list-timers --all --no-pager | head -n 80

# Autostart (sesión gráfica)
ls -lah ~/.config/autostart 2>/dev/null || true

# Modificaciones típicas en perfiles
grep -nE 'curl|wget|bash|sh|nc|python|perl' ~/.bashrc ~/.profile 2>/dev/null || true
```

**Qué buscar (alineado al `.sh`):**

- nombres de servicios sospechosos, timers, scripts en `/tmp`, `~/.cache`, `~/.local/bin`, `/usr/local/bin`
- entradas nuevas en `cron`
- comandos “download & execute”
- binarios con permisos inusuales o rutas no estándar

#### 7.3 Contención y erradicación (guía) (5–8 min)

> En un incidente real: **aislar** primero, luego erradicar. En el laboratorio, documentar qué se haría.

Acciones recomendadas (documentar las aplicables):

- **Aislar red** temporalmente (desconectar NIC/VM network) si se detecta comunicación sospechosa.
- **Detener/inhabilitar** servicios/tareas sospechosas (si existen) y **eliminar persistencia** (cron/systemd/autostart) según los IOCs hallados.
- **Eliminar artefactos** identificados (archivos/binaries) y validar permisos/propietarios.
- **Rotar credenciales** del usuario afectado si hubo exposición (passwords/SSH keys).
- **Actualizar** el sistema y reinstalar paquetes alterados si aplica.

#### 7.4 Evidencias finales de Blue Team (2–3 min)

Adjuntar al reporte:

- lista de IOCs (hash del ZIP, nombre del `.sh`, rutas y posibles servicios/tareas encontrados)
- capturas/salidas de:
  - `sha256sum`
  - `unzip -l`
  - revisión de `cron`/`systemd`
  - `ss -tulpn`
  - `journalctl` (eventos relevantes)

---

## FASE 8: VALIDACIÓN FINAL Y EVIDENCIAS (10 minutos)

### Objetivo FASE 8

Recolectar evidencia mínima de que:

1) LMDE 6 quedó instalado, 2) Cinnamon está en uso, 3) UFW está activo.

### Tareas FASE 8

```bash
# Identidad y kernel
whoami
hostname
uname -a

# Red e IP
ip a

# Escritorio (Cinnamon)
echo $XDG_CURRENT_DESKTOP
cinnamon --version

# Firewall
sudo ufw status verbose
```

---

## Capturas obligatorias (nombres y contenido)

1. `screenshot_boot_menu_<TS>.png`
    - menú de arranque desde USB/ISO.
2. `screenshot_installer_language_keyboard_<TS>.png`
    - idioma y teclado.
3. `screenshot_partitioning_<TS>.png`
    - particionado (auto o manual).
4. `screenshot_first_login_cinnamon_<TS>.png`
    - primer inicio en escritorio Cinnamon.
5. `screenshot_system_info_version_<TS>.png`
    - versión (`cat /etc/os-release` o “System Info”).
6. `screenshot_ufw_enable_status_<TS>.png`
    - `sudo ufw enable` y `sudo ufw status verbose`.
7. `screenshot_updates_done_<TS>.png`
    - Update Manager o salida de `apt upgrade`.

---

## Entregables y Checklist final

- `reporte_instalacion_lmde6.md`
- `screenshots/` con capturas obligatorias
- (Opcional) `logs/` con salidas pegadas de comandos

Checklist:

- [ ] ISO verificado (SHA256)
- [ ] Instalación completada sin errores
- [ ] Cinnamon verificado (`cinnamon --version`)
- [ ] Sistema actualizado (`apt update && apt upgrade`)
- [ ] UFW habilitado y en estado activo
- [ ] Evidencias (capturas) con timestamps

---

> Recomendación: mantener el sistema actualizado y revisar reglas UFW según el rol del equipo (desktop vs servidor). Si se habilita SSH u otros servicios, permitir solo lo necesario.
