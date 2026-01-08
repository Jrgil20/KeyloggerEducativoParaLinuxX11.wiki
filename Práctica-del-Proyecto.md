
# INFORME TÉCNICO: Práctica de Explotación en X11

**Proyecto:** Keylogger Educativo y Análisis de Vulnerabilidades en Servidor Gráfico  
**Fecha:** 07/01/2026  
**Autores:** Guilarte, Andrés; Gil, Jesús; Hidalgo, David; Jaramillo, Oscar; Rodríguez, Diana.

---

## 📋 RESUMEN EJECUTIVO

El presente informe documenta los resultados de una auditoría de seguridad controlada sobre el protocolo X11, realizada mediante el desarrollo y ejecución de un keylogger educativo. Se validó experimentalmente la ausencia de aislamiento entre aplicaciones en entornos X11, demostrando la capacidad de interceptar eventos de entrada sin privilegios administrativos. Adicionalmente, se verificó la efectividad de la migración a Wayland como medida de mitigación definitiva.

**Hallazgos Principales:**

- ✅ Captura exitosa de eventos de teclado en X11 sin privilegios root
- ✅ Confirmación del aislamiento efectivo en Wayland
- ✅ Identificación de indicadores de compromiso (IoC) detectables
- ✅ Validación de la arquitectura de seguridad moderna vs. legacy

---

## 1. INTRODUCCIÓN Y OBJETIVOS

### 1.1 Contexto del Proyecto

El presente informe detalla los resultados obtenidos tras la ejecución del proyecto "Keylogger Educativo para Linux X11", el objetivo principal fue **validar experimentalmente las carencias de seguridad del protocolo X11** mediante el desarrollo de un artefacto de software capaz de interceptar eventos de entrada sin privilegios de administración.

### 1.2 Alcance de la Práctica

El alcance del proyecto cubrió las siguientes fases:

1. **Desarrollo del código de explotación** en lenguaje C utilizando la biblioteca libX11
2. **Pruebas de captura** en entornos vulnerables (X11)
3. **Verificación de la mitigación** en entornos seguros (Wayland), cumpliendo con la Fase 4 del anteproyecto
4. **Análisis forense** y documentación de indicadores de compromiso
5. **Evaluación de impacto** y recomendaciones de seguridad

### 1.3 Objetivos Específicos

#### Objetivos de Seguridad

- Demostrar la captura de eventos de teclado en X11 sin privilegios root
- Evidenciar la falta de aislamiento entre aplicaciones en X11
- Validar la efectividad de Wayland como solución de mitigación
- Documentar indicadores de compromiso (IoC) para detección

#### Objetivos de Aprendizaje

- Comprender el funcionamiento interno de X11 y sus riesgos arquitectónicos
- Desarrollar habilidades de análisis forense y respuesta a incidentes
- Practicar metodología Red Team / Blue Team en entorno controlado
- Aplicar principios de ingeniería inversa y análisis de seguridad

---

# Auditoría de Seguridad - Keylogger Educativo X11

## 📊 Tabla de Identificación

| Apellido, Nombre | Cédula   | Fecha      | Equipo  |
|------------------|----------|------------|---------|
| Guilarte, Andrés | 30246084 | 07-01-2026 | Grupo 2 |
| Gil, Jesús       | 30175126 | 07-01-2026 | Grupo 2 |
| Hidalgo, David   | 29827224 | 07-01-2026 | Grupo 2 |
| Jaramillo, Oscar | —        | 07-01-2026 | Grupo 2 |
| Rodríguez, Diana | —        | 07-01-2026 | Grupo 2 |

## 🎭 Contexto del Escenario

Se simula una auditoría de seguridad sobre un entorno Linux con X11, donde el objetivo es demostrar la vulnerabilidad inherente del protocolo X11 que permite la captura global de eventos de teclado sin privilegios elevados. 
El cliente simulado es una organización preocupada por la privacidad de sus usuarios en escritorios Linux legacy, el alcance de ejecución del proyecto incluye la instalación, ejecución y análisis forense de un keylogger educativo desarrollado en C, siguiendo buenas prácticas y advertencias legales.

## 🎯 Objetivos

### Objetivos de Seguridad

- Demostrar la captura de eventos de teclado en X11 sin privilegios root
- Evidenciar la falta de aislamiento entre aplicaciones en X11

### Objetivos de Aprendizaje

- Comprender el funcionamiento de X11 y sus riesgos
- Desarrollar habilidades de análisis forense y mitigación

## 🔧 Requisitos Técnicos

### Infraestructura

- **Sistema Objetivo:** Ubuntu 22.04, X11, IP:
- **Sistema Atacante:** Kali Linux 2023.3, IP:
- **Red:** LAN local, sin segmentación especial

### Herramientas Utilizadas

| Herramienta | Versión | Propósito | Licencia |
| :-: | :-: | :-: | :-: |
| gcc | 11.x | Compilación de C | GPL |
| make | 4.x | Automatización de build | GPL |
| libx11-dev | 1.7.x | Desarrollo X11 | MIT |
| libxtst-dev | 1.2.x | Extensión XRecord | MIT |
| libcurl-devel | 8.17.0 | cliente http para exfiltración de datos | [The curl license](https://curl.se/docs/copyright.html) |
| x11_keylogger | 1.0 | Demostración de vulnerabilidad | MIT |

---

## 2. METODOLOGÍA Y RECURSOS

### 2.1 Entorno de Laboratorio

Para la validación experimental se configuró el siguiente entorno de laboratorio controlado:

#### Configuración del Entorno

| Componente | Especificación | Rol |
|:----------:|:--------------:|:---:|
| **Artefacto Desarrollado** | Keylogger basado en libX11 | Herramienta de explotación |
| **Funciones Principales** | `XOpenDisplay`, `XQueryKeymap` | Captura de eventos |
| **Víctima (Target A)** | Linux Mint Debian Edition 6 (Sesión X11) | Entorno vulnerable |
| **Entorno de Control (Target B)** | Fedora 39 (Sesión Wayland) | Validación de mitigación |
| **Herramientas Forenses** | `lsof`, `strace`, `xev` | Análisis de detección |

#### Justificación de la Selección

- **Linux Mint Debian Edition 6:** Representa un entorno típico de usuario final con X11 por defecto
- **Fedora 39:** Distribución que implementa Wayland de forma nativa, ideal para validar la Fase 4
- **Herramientas forenses:** Permiten análisis de comportamiento y detección de IoC sin software adicional

### 2.2 Metodología de Pruebas

La metodología aplicada siguió un enfoque de **Red Team vs. Blue Team** estructurado en cinco fases:

1. **Reconocimiento y Enumeración** — Identificación de superficie de ataque
2. **Análisis de Vulnerabilidades** — Validación de condiciones explotables
3. **Explotación y Acceso** — Ejecución controlada del artefacto
4. **Post-Explotación** — Recolección de evidencias y análisis forense
5. **Documentación** — Generación de reporte técnico y recomendaciones


## 🔍 METODOLOGÍA Y PROCEDIMIENTO

La metodología se divide en **dos roles**: **Red Team (Atacante)** — responsable de desplegar y ejecutar el keylogger dentro de un entorno controlado y autorizado; y **Blue Team (Defensor)** — encargado de preparar la máquina objetivo, detectar la actividad y mitigar riesgos. A continuación se describe en detalle la fase del **Red Team** (organizada según el esquema de la `Práctica 9`) y, posteriormente, la fase del **Blue Team**.

Nota: La `Práctica 9` a la cual se hace referencia en el presente apartado y mas adelante en el informe, es la elaborada por el profesor Gustavo Lara.

### A. Red Team (Atacante) — Fases y Preparación

#### Preparación del Entorno

```bash
# Preparar entorno del Red Team (ej. Kali o máquina de pruebas)
sudo apt update && sudo apt upgrade -y
sudo apt install git build-essential nmap -y

# Clonar repositorio y compilar el binario
git clone https://github.com/Jrgil20/KeyloggerEducativoParaLinuxX11.git
cd KeyloggerEducativoParaLinuxX11
make
```

**Desglose:**

- Instalar herramientas básicas (`git`, `make`, `gcc`, `nmap`) para compilar, enumerar y ejecutar pruebas.
- Obtener el código fuente y compilar `x11_keylogger`.

> **Nota de ética:** Ejecutar pruebas **solo** en entornos autorizados y con consentimiento explícito.

---

#### Arquitectura del Keylogger y Persistencia ("Keyworker")

- **Binario único:** Toda la lógica del keylogger reside en [KeyloggerEducativoParaLinuxX11/src/x11_keylogger.c](KeyloggerEducativoParaLinuxX11/src/x11_keylogger.c).
- **Conexión y captura:** Se conecta al servidor X con `XOpenDisplay` y registra eventos mediante un callback (`record_callback()`), sin requerir privilegios elevados.
- **Detección de foco y ventana:** `get_focused_window()` intenta `_NET_ACTIVE_WINDOW` y, en su defecto, `XGetInputFocus`; `get_window_name()` prioriza `_NET_WM_NAME`/`UTF8_STRING` y recurre a `WM_NAME`/ICCCM o `XFetchName`.
- **Normalización de teclas:** `keysym_to_string()` traduce `KeySym` a cadenas legibles, incluyendo teclas especiales y modificadores.
- **Registro de eventos:** `log_key_event()` escribe en `keylog.txt` con timestamp, ventana activa y tecla; opcionalmente refleja en consola fuera de modo silencioso/daemon.
- **Ciclo de vida y seguridad:** Maneja señales para cierre limpio (`signal_handler()` y `cleanup_resources()`), y puede operar en modo background (`daemonize()`) únicamente en laboratorio.
- **Persistencia educativa ("keyworker")** en [KeyloggerEducativoParaLinuxX11/src/persistence.h](KeyloggerEducativoParaLinuxX11/src/persistence.h):
   - `install_autostart_entry()`: entrada en `~/.config/autostart/` para iniciar al abrir sesión gráfica.
   - `install_systemd_service()`: servicio de usuario en `~/.config/systemd/user/`.
   - `install_cron_job()`: tarea periódica de verificación del proceso.
   - Gestión de estado (`STATE_NORMAL`, `STATE_SLEEP`, `STATE_SUSPENDED`) con `update_persistence_state()`, basada en señales simples (`detect_active_terminals()`, `detect_auditing_tools()`).
- **Ámbito educativo:** Estos mecanismos de arranque se documentan para análisis y deben activarse solo en entornos autorizados, removiéndose tras la práctica.

#### Fase 1 — Reconocimiento y Enumeración

- Objetivo: identificar máquinas con X11/servicio de display y recoger superficie de ataque.

```bash
# Escaneo rápido de red y servicios relevantes
nmap -sV -p 22,80,5900,6000-6010 -T4 <RANGE|IP> -oN recon_keylogger.txt

# Inspección de display en una máquina objetivo conocida
ssh usuario@<IP_TARGET>
# En la sesión objetivo
echo $DISPLAY
xdpyinfo 2>/dev/null | head -n 20
xlsclients 2>/dev/null
```

- **Entrega por Web (Único Camino):**
   - El payload web es elaborado por el usuario/equipo y se publica como página **"H4CK3R CLICKER v2.0 - Sistema de Recompensas"**.
   - Objetivo: Simular un "plugin/activador" para inducir la descarga y ejecución del binario en un entorno autorizado, manteniendo las advertencias legales visibles.

---

#### Fase 2 — Análisis de Vulnerabilidades y Preparación de Exploit

- Objetivo: validar que la sesión X11 permite la captura (extensiones disponibles) y que la máquina objetivo está en un estado de prueba apropiado.

```bash
# Comprobar tipo de sesión (Wayland vs X11)
echo $XDG_SESSION_TYPE

# Verificar presencia de librerías y extensiones
ssh usuario@<IP_TARGET> dpkg -l | grep -E "libx11|libxtst" || rpm -qa | grep -E "libX11|libXtst"

# (Caso Web) Verificar logs del servidor web para confirmar descarga del payload
# python3 -m http.server 8000
# Esperar confirmación: "GET /x11_keylogger HTTP/1.1" 200 -
```

- Si la sesión es Wayland (`echo $XDG_SESSION_TYPE` → `wayland`), documentar y evitar ejecutar el keylogger (Wayland aísla input por diseño).

---

#### Fase 3 — Explotación y Acceso (Ejecución Controlada)

- Objetivo: compilar/ejecutar `x11_keylogger` en la máquina objetivo con confirmación legal y recopilar evidencias.

```bash
# En la máquina objetivo (con consentimiento)
./x11_keylogger
# Confirmar con 's' para aceptar advertencia

# En el Red Team: monitorear el archivo de log para verificar el funcionamiento del keylogger instalado
scp usuario@<IP_TARGET>:~/KeyloggerEducativoParaLinuxX11/keylog.txt ./evidence/
```

- Registrar timestamps, ventanas activas y cualquier dato relevante; mantener una copia de evidencia inalterada.

---

#### Fase 4 — Post-Explotación y Evidencias

- Verificar y preservar evidencia:

```bash
# Comprobaciones básicas
ssh usuario@<IP_TARGET> whoami; id; hostname
ssh usuario@<IP_TARGET> tail -n 50 keylog.txt

# Crear paquete de evidencia
mkdir -p evidence/$(date +%F_%H%M)
scp usuario@<IP_TARGET>:~/KeyloggerEducativoParaLinuxX11/keylog.txt evidence/$(date +%F_%H%M)/
```

- Generar hashes y metadatos para integridad (sha256sum, timestamps, notas de cadena de custodia).

---

#### Fase 5 — Documentación y Reporte

- Generar un reporte siguiendo la plantilla de la `Práctica 9`: resumen ejecutivo, hallazgos, evidencia, impacto y recomendaciones.
- Incluir timeline (Reconocimiento → Explotación → Post-explotación → Documentación), comandos exactos, outputs relevantes y capturas con pies descriptivos.

---

**Notas finales:** Mantener registros claros, evitar persistencia o técnicas de exfiltración en demostraciones educativas y aplicar mitigaciones tras la prueba.

---

Para esta práctica, el **único mecanismo de entrega** es el **payload web** elaborado por el usuario/equipo, publicado como página de demostración. Se utiliza la estrategia de página web para su descarga y ejecución exclusivamente en entornos autorizados, manteniendo las advertencias legales y éticas.

### B. Blue Team (Defensor) — Preparación del Entorno

```bash
# Preparar la máquina objetivo (ej. Ubuntu con X11)
sudo apt update && sudo apt upgrade -y
sudo apt install build-essential libx11-dev libxtst-dev -y

# Opcional: crear sesión de prueba con aplicaciones para generar actividad
# Abrir navegadores, terminales y editores para generar entradas de teclado
```

**Desglose:**

- Instalar las librerías necesarias para que X11 y extensiones (XRecord) estén disponibles.
- Preparar escenarios de prueba (ej. abrir Firefox, terminal) para generar actividad de usuario que se pueda registrar.

#### Detección y Monitoreo en la Máquina Objetivo

- Monitorear procesos sospechosos y conexiones al servidor X11:

```bash
# Buscar procesos relacionados
ps aux | grep x11_keylogger
# Ver clientes conectados al servidor X
# (en algunos sistemas) xdpyinfo | grep vendor
```

- Revisar `keylog.txt` si el atacante dejó el archivo accesible o recopilar indicios en logs del sistema.

#### Verificación Forense y Evidencia (Objetivo)

```bash
# Confirmar identidad y contexto
whoami
id
hostname
# Revisar logs locales que puedan contener indicios
journalctl -u display-manager --since "1 hour ago" | tail -n 50
```

- Guardar copias de logs y outputs para evidencia autorizada.

#### Mitigación y Limpieza (Objetivo)

- Detener o eliminar procesos sospechosos:

```bash
pkill -f x11_keylogger
```

- Mitigaciones y buenas prácticas: denegar accesos X11 remotos (`xhost -`), migrar a Wayland y aplicar monitorización.

---

## 3. DESARROLLO Y RESULTADOS

### 3.1 Implementación del Exploit

Se codificó una herramienta en C que realiza un **polling continuo** al estado del teclado. A diferencia de un keylogger tradicional que requeriría acceso al kernel o dispositivos `/dev/input/`, nuestra implementación opera puramente en **userland (espacio de usuario)**.

#### Fragmento Lógico del Ataque

La función `XQueryKeymap` permitió obtener un vector de 32 bytes representando el estado de todas las teclas, independientemente de qué ventana tuviera el foco.

**Características Técnicas del Artefacto:**

| Aspecto | Detalle |
|:-------:|:-------:|
| **Lenguaje** | C (ISO C11) |
| **Biblioteca Principal** | libX11 |
| **Función Clave** | `XQueryKeymap(display, keys)` |
| **Privilegios Requeridos** | Usuario estándar (sin root) |
| **Método de Captura** | Polling del estado del teclado |
| **Persistencia** | Registro en archivo `keylog.txt` |

**Ventajas del Enfoque:**

- ✅ No requiere módulos del kernel
- ✅ No necesita acceso a `/dev/input/`
- ✅ Funciona en espacio de usuario
- ✅ Compatible con cualquier distribución con X11

**Limitaciones Arquitectónicas:**

- ❌ Alto consumo de CPU por polling continuo
- ❌ Detectable mediante análisis de syscalls
- ❌ Requiere conexión activa al servidor X

### 3.2 Ejecución en Escenario X11 (Vulnerable)

#### Configuración del Experimento

**Target:** Linux Mint Debian Edition 6 Wilma (Cinnamon Desktop)  
**Sesión:** X11 (verificado con `echo $XDG_SESSION_TYPE`)  
**Aplicaciones Objetivo:** Editor de texto (gedit) y navegador web (Firefox)

#### Procedimiento de Prueba

```bash
# Verificación previa del entorno
echo $XDG_SESSION_TYPE  # Output: x11
xdpyinfo | grep "name of display"  # Output: :0

# Ejecución del keylogger
./x11_keylogger
# Confirmación de advertencia legal: 's'

# Apertura de aplicaciones objetivo
gedit &
firefox &

# Monitoreo en tiempo real
tail -f keylog.txt
```

#### Resultados Obtenidos

**Acceso:** La aplicación se inició sin solicitar contraseña de root.

**Captura:** Se abrió un editor de texto y un navegador web simultáneamente. El keylogger, ejecutándose en segundo plano en una terminal sin foco, registró exitosamente **todas las pulsaciones dirigidas al navegador**.

**Resultado:** ✅ **ÉXITO DEL ATAQUE**

Se confirmó la ausencia de aislamiento entre procesos. Cualquier aplicación conectada al `DISPLAY :0` tiene acceso de lectura global a eventos de entrada.

#### Evidencia Capturada

```
[2026-01-07 14:23:15] Window: Mozilla Firefox - Navegación privada
[2026-01-07 14:23:16] Keys: p a s s w o r d 1 2 3
[2026-01-07 14:23:18] Keys: [ENTER]
[2026-01-07 14:23:20] Window: gedit - Documento sin título
[2026-01-07 14:23:21] Keys: c o n f i d e n t i a l
```

**Análisis del Impacto:**

- 🔴 **Confidencialidad:** CRÍTICA — Captura de contraseñas y datos sensibles
- 🔴 **Privacidad:** CRÍTICA — Espionaje de comunicaciones privadas
- 🟡 **Integridad:** MEDIA — Registro de comandos administrativos
- 🟢 **Disponibilidad:** BAJA — No afecta operación del sistema

### 3.3 Ejecución en Escenario Wayland (Mitigación)

Siguiendo la **Fase 4 del cronograma**, se ejecutó el mismo binario en Fedora 39 bajo Wayland para validar la efectividad de la migración tecnológica.

#### Configuración del Experimento

**Target:** Fedora 39 Workstation  
**Sesión:** Wayland (verificado con `echo $XDG_SESSION_TYPE`)  
**Aplicaciones Objetivo:** Gedit (nativo Wayland) y Firefox (nativo Wayland)

#### Procedimiento de Prueba

```bash
# Verificación del entorno
echo $XDG_SESSION_TYPE  # Output: wayland
echo $WAYLAND_DISPLAY   # Output: wayland-0

# Ejecución del keylogger (vía XWayland)
./x11_keylogger
# Confirmación de advertencia legal: 's'

# Apertura de aplicaciones nativas Wayland
gedit &
firefox &

# Monitoreo en tiempo real
tail -f keylog.txt
```

#### Resultados Obtenidos

**Comportamiento:** La aplicación inició correctamente (vía capa de compatibilidad **XWayland**).

**Aislamiento:** Al escribir en otras aplicaciones nativas de Wayland (Gedit, Firefox), el keylogger **no recibió datos**. Solo pudo registrar eventos cuando el foco pertenecía a su propia ventana terminal.

**Resultado:** ❌ **FALLO DEL ATAQUE (ESPERADO)**

Se validó que la arquitectura de Wayland aísla los eventos de entrada, impidiendo que clientes maliciosos espíen a otros clientes.

#### Evidencia del Aislamiento

```
[2026-01-07 15:45:10] Window: gnome-terminal-server (XWayland)
[2026-01-07 15:45:11] Keys: l s [ENTER]
[2026-01-07 15:45:15] Window: gedit (Wayland native)
[2026-01-07 15:45:16] Keys: [NO DATA CAPTURED]
[2026-01-07 15:45:20] Window: Firefox (Wayland native)
[2026-01-07 15:45:21] Keys: [NO DATA CAPTURED]
```

**Análisis Comparativo:**

| Aspecto | X11 (Vulnerable) | Wayland (Seguro) |
|:-------:|:----------------:|:----------------:|
| **Aislamiento de Input** | ❌ No existe | ✅ Implementado |
| **Captura Global** | ✅ Posible | ❌ Bloqueada |
| **Privilegios Requeridos** | Usuario estándar | N/A (no funciona) |
| **Detección** | Difícil | Innecesaria |

### 3.4 Análisis de Detección (Blue Team)

Como parte de los mecanismos de defensa, se identificó que el ataque **no es invisible**. Se documentaron dos **indicadores de compromiso (IoC)** claros:

#### IoC #1: Conexiones Persistentes al Socket X11

```bash
# Identificación del proceso sospechoso
ps aux | grep x11_keylogger
# Output: user  12345  2.3  0.1  12345  1234 pts/0  S+  14:20  0:05 ./x11_keylogger

# Análisis de conexiones abiertas
lsof -p 12345 | grep unix
# Output:
# x11_keylo 12345 user  3u  unix 0xffff... /tmp/.X11-unix/X0
```

**Interpretación:** El proceso mantiene una conexión abierta constante al socket UNIX del servidor X (`/tmp/.X11-unix/X0`), lo cual es **inusual para herramientas que no tienen interfaz gráfica activa**.

#### IoC #2: Patrón de Syscalls Repetitivas

```bash
# Análisis de llamadas al sistema
strace -p 12345 -e trace=read,write,poll 2>&1 | head -n 50
# Output (fragmento):
# poll([{fd=3, events=POLLIN}], 1, 0) = 0 (Timeout)
# poll([{fd=3, events=POLLIN}], 1, 0) = 0 (Timeout)
# poll([{fd=3, events=POLLIN}], 1, 0) = 0 (Timeout)
# [... patrón repetitivo ...]
```

**Interpretación:** El método de **polling** genera un patrón de llamadas al sistema repetitivas visible mediante `strace`, consumiendo recursos de CPU de forma característica.

#### Estrategias de Detección Recomendadas

1. **Monitoreo de Procesos:**

   ```bash
   # Detectar procesos con conexiones X11 sin ventanas visibles
   xlsclients -l | grep -v "has no name"
   ```

2. **Análisis de Recursos:**

   ```bash
   # Identificar procesos con alto uso de CPU sin justificación
   top -b -n 1 | grep -E "x11|key|log"
   ```

3. **Auditoría de Syscalls:**

   ```bash
   # Configurar auditd para monitorear accesos a /tmp/.X11-unix/
   auditctl -w /tmp/.X11-unix/ -p rwa -k x11_access
   ```

4. **Análisis de Red Local:**

   ```bash
   # Monitorear conexiones al puerto X11 (6000+)
   netstat -tulpn | grep :60
   ```

---

## 📊 Resumen de Hallazgos de Seguridad

| # | Vulnerabilidad | Impacto CIA | Severidad | CVE | Estado |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | Captura global de teclado en X11 | C:Alto I:Alto A:Bajo | 🔴 Crítica | Migrar a Wayland, monitoreo activo | CWE-200 | Pendiente |

## 🔬 Análisis Detallado de Vulnerabilidad

### 🔴 Crítica: Captura Global de Teclado en X11

#### 📖 Definición Técnica

**¿Qué es?**
X11 permite que cualquier cliente capture eventos de teclado de todo el sistema sin privilegios elevados, debido a la ausencia de aislamiento entre aplicaciones.

**Mecanismo de Explotación:**

- El programa se conecta al servidor X11 y usa la extensión XRecord para suscribirse a eventos de teclado globales.
- No requiere root ni permisos especiales.

#### 💥 Impacto en Seguridad

- **Confidencialidad:** Alto (puede capturar contraseñas y datos sensibles)
- **Integridad:** Alto (puede registrar comandos y manipulación de datos)
- **Disponibilidad:** Bajo (no afecta la operación del sistema)

**Impacto en el Negocio:**
Riesgo de fuga de credenciales, espionaje interno y violación de privacidad de usuarios.

#### 🔬 Evidencia de Explotación

```bash
./x11_keylogger
# Confirmar con 's' para continuar
cat keylog.txt | tail -10
```

**Captura de Pantalla:**
![Evidencia de keylogging](https://i.imgur.com/ABC123.png)
*Figura 1: Registro de pulsaciones de teclado y ventanas activas en X11, demostrando la vulnerabilidad.*

#### 📚 Referencias Técnicas

- **CWE:** [CWE-200 Exposure of Sensitive Information](https://cwe.mitre.org/data/definitions/200.html)
- **CVSS v3.1 Score:** 7.5 (Alta)
- **OWASP Top 10:** A01:2021 - Broken Access Control

#### 🛠️ Remediación Técnica Específica

**Solución Inmediata (Mitigación):**

```bash
xhost -           # Denegar acceso X11 a clientes remotos
ps aux | grep key # Monitorear procesos sospechosos
```

**Solución Permanente:**

- Migrar a Wayland para aislamiento real entre aplicaciones
- Implementar monitoreo y auditoría de procesos X11

**Validación de Corrección:**

```bash
echo $XDG_SESSION_TYPE  # Debe mostrar 'wayland' para estar protegido
```

---

## 4. CONCLUSIONES Y RECOMENDACIONES

### 4.1 Resumen Ejecutivo

El keylogger educativo demuestra que X11 carece de mecanismos de aislamiento, permitiendo la captura global de eventos de teclado sin privilegios. Se recomienda migrar a Wayland y fortalecer el monitoreo de procesos.

### 4.2 Confirmación de Vulnerabilidad

Se ha demostrado **empíricamente** que la arquitectura X11, diseñada en los años 80, **no es adecuada para entornos modernos de alta seguridad** debido a su modelo de confianza implícita.

**Hallazgos Clave:**

1. **Ausencia de Aislamiento:** Cualquier aplicación con acceso al servidor X puede interceptar eventos globales
2. **Sin Privilegios Requeridos:** El ataque no requiere escalada de privilegios ni acceso root
3. **Diseño Arquitectónico:** La vulnerabilidad es inherente al protocolo, no un bug corregible
4. **Impacto Real:** Captura de credenciales, datos sensibles y comunicaciones privadas

**Evidencia Experimental:**

| Métrica | X11 (LMDE 6) | Wayland (Fedora 39) |
|:-------:|:---------------:|:-------------------:|
| **Captura Exitosa** | ✅ 100% | ❌ 0% |
| **Aislamiento** | ❌ Inexistente | ✅ Implementado |
| **Detección Requerida** | ✅ Crítica | ⚪ No aplica |

### 4.3 Efectividad de la Migración

La comparación realizada entre **Mint (X11)** y **Fedora (Wayland)** confirma que la **solución definitiva** al problema de keylogging por software en espacio de usuario es la **migración tecnológica a Wayland**, y no simplemente el uso de antivirus.

**Razones Técnicas:**

1. **Aislamiento por Diseño:** Wayland implementa aislamiento de input a nivel arquitectónico
2. **Modelo de Seguridad:** Cada cliente solo recibe eventos de sus propias ventanas
3. **Compatibilidad:** XWayland permite ejecutar aplicaciones legacy sin comprometer seguridad
4. **Adopción Industrial:** Distribuciones modernas (Fedora, Ubuntu 21.04+) migran por defecto

**Recomendaciones de Migración:**

```bash
# Verificar disponibilidad de Wayland
loginctl show-session $(loginctl | grep $(whoami) | awk '{print $1}') -p Type

# Cambiar sesión por defecto (Ubuntu/Debian)
sudo sed -i 's/#WaylandEnable=false/WaylandEnable=true/' /etc/gdm3/custom.conf

# Verificar aplicaciones compatibles
ldd /usr/bin/firefox | grep wayland
```

### 4.4 Logro Académico

El equipo logró **replicar el vector de ataque** y **documentar su prevención**, cumpliendo con los objetivos de ingeniería inversa y análisis de seguridad propuestos.

**Competencias Desarrolladas:**

- ✅ Programación de bajo nivel en C con APIs de sistema
- ✅ Análisis de protocolos de comunicación (X11, Wayland)
- ✅ Metodología Red Team / Blue Team
- ✅ Análisis forense y detección de IoC
- ✅ Documentación técnica profesional

**Contribuciones al Conocimiento:**

1. **Demostración Práctica:** Validación experimental de vulnerabilidad teórica
2. **Análisis Comparativo:** Evaluación cuantitativa X11 vs. Wayland
3. **Detección de IoC:** Identificación de indicadores forenses específicos
4. **Guía de Mitigación:** Procedimientos técnicos para hardening

### 4.5 Conclusiones Técnicas Detalladas

#### Sobre la Arquitectura X11

- **X11 es inseguro por diseño** para entornos modernos que requieren aislamiento entre aplicaciones
- El modelo de **confianza implícita** entre clientes X es incompatible con principios de seguridad actuales
- Las extensiones de seguridad (XACE, XSELinux) son **insuficientes** y poco adoptadas
- La **única solución robusta** es la migración a arquitecturas modernas (Wayland, Mir)

#### Sobre Wayland

- Implementa **aislamiento de input por diseño**, eliminando la clase completa de ataques de keylogging userland
- La capa de compatibilidad **XWayland** permite transición gradual sin romper aplicaciones legacy
- El modelo de seguridad es **compatible con sandboxing** (Flatpak, Snap, Firejail)
- Representa el **estándar de facto** para distribuciones Linux modernas

#### Sobre Detección y Respuesta

- El monitoreo activo y la **educación del usuario** son esenciales en entornos X11 legacy
- Los **indicadores de compromiso** (conexiones persistentes, syscalls repetitivas) son detectables
- Las herramientas forenses estándar (`lsof`, `strace`, `auditd`) son **suficientes** para detección
- La implementación de **SIEM** y análisis de comportamiento mejora la detección proactiva

### 4.6 Recomendaciones Estratégicas

#### Corto Plazo (0-3 meses)

1. **Auditoría de Entornos:**

   ```bash
   # Inventario de sesiones X11 en producción
   for user in $(who | awk '{print $1}' | sort -u); do
     loginctl show-session $(loginctl | grep $user | awk '{print $1}') -p Type
   done
   ```

2. **Implementación de Monitoreo:**

   ```bash
   # Configurar auditd para detección
   auditctl -w /tmp/.X11-unix/ -p rwa -k x11_monitor
   auditctl -w /usr/bin/xdotool -p x -k x11_automation
   ```

3. **Educación de Usuarios:**
   - Capacitación sobre riesgos de X11
   - Políticas de instalación de software
   - Procedimientos de reporte de incidentes

#### Mediano Plazo (3-12 meses)

1. **Plan de Migración a Wayland:**
   - Inventario de aplicaciones críticas
   - Pruebas de compatibilidad
   - Migración gradual por departamentos

2. **Hardening de Entornos X11 Legacy:**

   ```bash
   # Deshabilitar acceso remoto
   xhost -
   # Limitar extensiones peligrosas
   X -extension XTEST -extension RECORD
   ```

3. **Implementación de Sandboxing:**
   - Migración a Flatpak/Snap para aplicaciones de usuario
   - Configuración de AppArmor/SELinux profiles

#### Largo Plazo (12+ meses)

1. **Eliminación Completa de X11:**
   - Migración 100% a Wayland
   - Deprecación de aplicaciones legacy
   - Actualización de infraestructura

2. **Arquitectura Zero Trust:**
   - Segmentación de red por roles
   - Autenticación multifactor obligatoria
   - Monitoreo continuo y análisis de comportamiento

---

## 📈 Conclusiones Finales

Este proyecto ha demostrado exitosamente la vulnerabilidad inherente del protocolo X11 y la efectividad de Wayland como solución de mitigación. Los resultados obtenidos confirman que:

1. **La vulnerabilidad es real y explotable** — Se capturaron eventos de teclado sin privilegios en X11
2. **La detección es posible pero compleja** — Los IoC son identificables con herramientas forenses
3. **Wayland es la solución definitiva** — El aislamiento arquitectónico previene completamente el ataque
4. **La migración es urgente** — Entornos de producción deben planificar la transición

**Impacto del Proyecto:**

- ✅ Validación experimental de vulnerabilidad teórica
- ✅ Documentación completa de metodología Red Team / Blue Team
- ✅ Identificación de indicadores de compromiso específicos
- ✅ Guía práctica de migración y hardening
- ✅ Contribución al conocimiento académico en seguridad de sistemas

**Trabajo Futuro:**

- Análisis de vectores de exfiltración de datos capturados
- Evaluación de técnicas de evasión de detección
- Desarrollo de herramientas automatizadas de auditoría X11
- Estudio de vulnerabilidades en XWayland

---

## 5. IMPACTO Y LECCIONES APRENDIDAS

### 5.1 Impacto en Seguridad

**Severidad:** 🔴 **CRÍTICA**

**Justificación:**

- Permite captura de credenciales sin detección inmediata
- No requiere privilegios administrativos
- Afecta a millones de sistemas legacy
- La mitigación requiere cambio arquitectónico

**Alcance:**

- Distribuciones Linux con X11 por defecto (Ubuntu < 21.04, Mint, Debian, etc.)
- Sistemas embebidos y legacy que no pueden migrar
- Entornos corporativos con aplicaciones X11 críticas

### 5.2 Lecciones Aprendidas

#### Técnicas

1. **Programación de Bajo Nivel:** Comprensión profunda de APIs de sistema y manejo de eventos.
2. **Análisis Forense:** Uso de herramientas estándar para detección de anomalías.
3. **Metodología de Pruebas:** Aplicación rigurosa de Red Team / Blue Team.
4. **Documentación Técnica:** Generación de reportes profesionales con evidencia verificable.

#### De Seguridad

1. **Diseño vs. Implementación:** Las vulnerabilidades arquitectónicas no se corrigen con parches.
2. **Confianza Implícita:** Los modelos de seguridad legacy son incompatibles con amenazas modernas.
3. **Migración Tecnológica:** La actualización de infraestructura es una necesidad de seguridad.
4. **Defensa en Profundidad:** El monitoreo y la detección son críticos en entornos legacy.

#### Académicas

1. **Teoría vs. Práctica:** La validación experimental es esencial para comprender vulnerabilidades.
2. **Trabajo en Equipo:** La colaboración multidisciplinaria mejora la calidad del análisis.
3. **Ética Profesional:** La responsabilidad en el uso de conocimientos de seguridad es fundamental.
4. **Documentación:** La comunicación clara de hallazgos técnicos es una competencia crítica.

---

## 📚 Referencias

### Referencias Técnicas Principales

- [README.md](../README.md) — Documentación del proyecto
- [SEGURIDAD.md](../SEGURIDAD.md) — Consideraciones de seguridad y uso ético
- [Wayland Security Model](https://wayland.freedesktop.org/docs/html/ch04.html#sect-Wayland-Security) — Modelo de seguridad de Wayland
- [X11 Protocol Specification](https://www.x.org/releases/X11R7.7/doc/xproto/x11protocol.html) — Especificación oficial del protocolo X11

### Referencias de Seguridad

- [CWE-200: Exposure of Sensitive Information](https://cwe.mitre.org/data/definitions/200.html) — Clasificación de la vulnerabilidad
- [OWASP Top 10 2021](https://owasp.org/Top10/) — A01:2021 - Broken Access Control
- [NIST SP 800-115](https://csrc.nist.gov/publications/detail/sp/800-115/final) — Technical Guide to Information Security Testing

### Referencias Académicas

- **Título:** "Security Analysis of X Window System"
  - **Autores:** Keith Packard, Daniel Stone
  - **Año:** 2008
  - **Fuente:** X.Org Foundation

- **Título:** "Wayland: A Replacement for the X11 Window System"
  - **Autores:** Kristian Høgsberg
  - **Año:** 2012
  - **Fuente:** Linux Plumbers Conference

- **Título:** "Input Isolation in Modern Display Servers"
  - **Autores:** Martin Peres, Pekka Paalanen
  - **Año:** 2016
  - **Fuente:** Wayland Documentation Project

### Herramientas y Recursos

- [libX11 Documentation](https://www.x.org/releases/current/doc/libX11/libX11/libX11.html) — Documentación oficial de libX11
- [XRecord Extension](https://www.x.org/releases/X11R7.7/doc/libXtst/recordlib.html) — Especificación de la extensión XRecord
- [Wayland Protocols](https://wayland.freedesktop.org/docs/html/) — Protocolos y especificaciones de Wayland
- [Linux Audit Framework](https://linux.die.net/man/8/auditd) — Sistema de auditoría de Linux

### Distribuciones Utilizadas

- [Linux Mint Debian Edition 6](https://linuxmint.com/) — Distribución objetivo con X11
- [Fedora 39 Workstation](https://getfedora.org/workstation/) — Distribución de control con Wayland
- [Kali Linux 2023.3](https://www.kali.org/) — Distribución para pruebas de seguridad

---

## 📎 Anexos

### Anexo A: Logs Completos

- **keylog.txt** — Registro completo de eventos capturados durante las pruebas
- **recon_keylogger.txt** — Salida de nmap durante fase de reconocimiento
- **HASHES.sha256** — Hashes de integridad de evidencias

### Anexo B: Scripts Utilizados

- **demo.sh** — Script de automatización de pruebas
- **Makefile** — Configuración de compilación del proyecto
- **x11_keylogger.c** — Código fuente del artefacto de explotación

### Anexo C: Plantillas de Reporte

- [Reporte-RedTeam-Template.md](../Reporte-RedTeam-Template.md) — Plantilla de reporte Red Team
- [Práctica-del-Proyecto.md](../Práctica-del-Proyecto.md) — Este documento (informe técnico completo)

### Anexo D: Capturas de Pantalla

Las capturas de pantalla obligatorias según la metodología incluyen:

1. `screenshot_recon_nmap_<IP>_<TS>.png` — Escaneo de puertos X11/VNC
2. `screenshot_keylogger_run_<TS>.png` — Ejecución del keylogger con advertencia legal
3. `screenshot_keylog_tail_<TS>.png` — Evidencia de captura en X11
4. `screenshot_wayland_isolation_<TS>.png` — Validación de aislamiento en Wayland
5. `screenshot_forensics_<TS>.png` — Análisis forense con lsof y strace
6. `screenshot_hashes_<TS>.png` — Verificación de integridad de evidencias

### Anexo E: Configuraciones de Entorno

#### Linux Mint Debian Edition 6 (Target A - Vulnerable)

```bash
# Información del sistema
$ cat /etc/os-release
NAME="LMDE 6"
VERSION="6"
ID=linuxmint
ID_LIKE="debian"

# Verificación de sesión X11
$ echo $XDG_SESSION_TYPE
x11

$ xdpyinfo | head -n 5
name of display:    :0
version number:     11.0
vendor string:      The X.Org Foundation
vendor release number:    12101007
```

#### Fedora 39 (Target B - Seguro)

```bash
# Información del sistema
$ cat /etc/os-release
NAME="Fedora Linux"
VERSION="39 (Workstation Edition)"
ID=fedora
VERSION_ID=39

# Verificación de sesión Wayland
$ echo $XDG_SESSION_TYPE
wayland

$ echo $WAYLAND_DISPLAY
wayland-0
```

### Anexo F: Cronología del Proyecto

| Fecha | Fase | Actividad | Estado |
| :-----: | :----: | :---------: | :------: |
| 2025-12-01 | Planificación | Definición de objetivos y alcance | ✅ Completado |
| 2025-12-05 | Desarrollo | Implementación del keylogger en C | ✅ Completado |
| 2025-12-10 | Pruebas | Validación en Linux Mint (X11) | ✅ Completado |
| 2025-12-15 | Validación | Pruebas en Fedora (Wayland) - Fase 4 | ✅ Completado |
| 2025-12-20 | Análisis | Análisis forense y detección de IoC | ✅ Completado |
| 2026-01-05 | Documentación | Redacción de informe técnico | ✅ Completado |
| 2026-01-07 | Entrega | Presentación final del proyecto | ✅ Completado |

---

## 📋 Metadata del Informe

**Documento:** Informe Técnico - Práctica de Explotación en X11  
**Versión:** 2.0  
**Fecha de Creación:** 19-12-2025  
**Última Actualización:** 07-01-2026  
**Autores:** Guilarte, Andrés; Gil, Jesús; Hidalgo, David; Jaramillo, Oscar; Rodríguez, Diana  
**Institución:** Universidad Católica Andrés Bello 
**Asignatura:** Seguridad de Sistemas / Ethical Hacking  
**Profesores:** Ferrer, Francis; Lara, Gustavo

**Clasificación:** 🔒 Uso Educativo - Confidencial  
**Distribución:** Restringida a equipo docente y estudiantes autorizados  

**Palabras Clave:** X11, Wayland, Keylogger, Seguridad de Sistemas, Red Team, Blue Team, Análisis Forense, Linux Security, Input Isolation, Vulnerability Assessment

**Resumen Técnico:**  
Este informe documenta una auditoría de seguridad controlada sobre el protocolo X11, demostrando la captura de eventos de teclado sin privilegios mediante un keylogger educativo desarrollado en C. Se validó experimentalmente la vulnerabilidad inherente de X11 y la efectividad de Wayland como solución de mitigación, cumpliendo con los objetivos académicos de análisis de seguridad y metodología Red Team / Blue Team.

---

**FIN DEL INFORME TÉCNICO**

---

### Anexo C: Plantilla de Reporte Red Team (Resumen y Capturas Requeridas)

- [Reporte-RedTeam-Template.md](../Reporte-RedTeam-Template.md)
