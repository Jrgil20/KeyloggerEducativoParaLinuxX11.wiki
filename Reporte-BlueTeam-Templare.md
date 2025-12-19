<!-- markdownlint-disable MD010 -->
# REPORTE DE INSTALACIÓN — Linux Mint Debian Edition 6 (LMDE 6, Cinnamon) + Firewall

## Datos de Identificación

| Apellido, Nombre | Cédula | Nro. Práctica | Fecha |
| :-: | :-: | :-: | :-: |
| [Apellido, Nombre] | [CI] | [N°] | [DD-MM-YYYY] |

**Grupo:** [Nro.]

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

- **Host/Equipo:** [Laptop/PC o Hipervisor] (CPU: [x], RAM: [x] GB, Disco: [x] GB)
- **Tipo de instalación:** [VM / Bare metal]
- **ISO:** LMDE 6 Cinnamon ( página de descarga: [LMDE 6](https://www.linuxmint.com/edition.php?id=308) )
- **Medio de instalación:** [USB booteable / ISO montada en VM]
- **Red:** [NAT/Bridged/Host‑Only] (IP esperada: [x.x.x.x])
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

- **Idioma:** [Español]
- **Distribución de teclado:** [Latinoamericano/Español]
- (Opcional) conectarse a red durante la instalación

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

- **Nombre del equipo:** [mint-lab-XX]
- **Usuario:** [usuario]
- **Contraseña:** [definir]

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

## FASE 5: VALIDACIÓN FINAL Y EVIDENCIAS (10 minutos)

### Objetivo FASE 5

Recolectar evidencia mínima de que:

1) LMDE 6 quedó instalado, 2) Cinnamon está en uso, 3) UFW está activo.

### Tareas FASE 5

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
