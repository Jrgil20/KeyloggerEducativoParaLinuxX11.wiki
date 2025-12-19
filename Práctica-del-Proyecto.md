# Auditoría de Seguridad - Keylogger Educativo X11

## 📊 Tabla de Identificación

| Apellido, Nombre | Cédula   | Fecha      | Equipo  |
|------------------|----------|------------|---------|
| Gil, Jesús       | 10       | 19-12-2025 | Grupo 2 |
| Hidalgo, David   | 29827224 | 19-12-2025 | Grupo 2 |

## 🎭 Contexto del Escenario

Se simula una auditoría de seguridad sobre un entorno Linux con X11, donde el objetivo es demostrar la vulnerabilidad inherente del protocolo X11 que permite la captura global de eventos de teclado sin privilegios elevados. El cliente simulado es una organización preocupada por la privacidad de sus usuarios en escritorios Linux legacy. El alcance incluye la instalación, ejecución y análisis forense de un keylogger educativo desarrollado en C, siguiendo buenas prácticas y advertencias legales.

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


## 🔍 METODOLOGÍA Y PROCEDIMIENTO

La metodología se divide en **dos roles**: **Red Team (Atacante)** — responsable de desplegar y ejecutar el keylogger dentro de un entorno controlado y autorizado; y **Blue Team (Defensor)** — encargado de preparar la máquina objetivo, detectar la actividad y mitigar riesgos. A continuación se describe en detalle la fase del **Red Team** (organizada según el esquema de la `Práctica 9`) y, posteriormente, la fase del **Blue Team**.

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

- Busque: puertos X11 (6000+), VNC (5900), sesiones activas de Xorg/Wayland, y clientes X (`xlsclients`).

---

#### Fase 2 — Análisis de Vulnerabilidades y Preparación de Exploit

- Objetivo: validar que la sesión X11 permite la captura (extensiones disponibles) y que la máquina objetivo está en un estado de prueba apropiado.

```bash
# Comprobar tipo de sesión (Wayland vs X11)
echo $XDG_SESSION_TYPE

# Verificar presencia de librerías y extensiones
ssh usuario@<IP_TARGET> dpkg -l | grep -E "libx11|libxtst" || rpm -qa | grep -E "libX11|libXtst"
# (Opcional) Buscar archivos binarios y permisos
ssh usuario@<IP_TARGET> ps aux | grep -E "Xorg|Xwayland"
```

- Si la sesión es Wayland (`echo $XDG_SESSION_TYPE` → `wayland`), documentar y evitar ejecutar el keylogger (Wayland aísla input por diseño).

---

#### Fase 3 — Explotación y Acceso (Ejecución Controlada)

- Objetivo: compilar/ejecutar `x11_keylogger` en la máquina objetivo con confirmación legal y recopilar evidencias.

```bash
# En la máquina objetivo (con consentimiento)
./x11_keylogger
# Confirmar con 's' para aceptar advertencia

# En el Red Team: monitorear el archivo de log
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

## 📈 Conclusiones

### Resumen Ejecutivo

El keylogger educativo demuestra que X11 carece de mecanismos de aislamiento, permitiendo la captura global de eventos de teclado sin privilegios. Se recomienda migrar a Wayland y fortalecer el monitoreo de procesos.

### Conclusiones Técnicas

- X11 es inseguro por diseño para entornos modernos
- La migración a Wayland es la única solución robusta
- El monitoreo activo y la educación del usuario son esenciales

## 📚 Referencias

- [README.md](../README.md)
- [SEGURIDAD.md](../SEGURIDAD.md)
- [Wayland Security Model](https://wayland.freedesktop.org/docs/html/ch04.html#sect-Wayland-Security)
- [CWE-200](https://cwe.mitre.org/data/definitions/200.html)

## 📎 Anexos

### Anexo A: Logs Completos

- keylog.txt (registro de eventos)

### Anexo B: Scripts Utilizados

- demo.sh (automatización de pruebas)

---

### Anexo C: Plantilla de Reporte Red Team (Resumen y Capturas Requeridas)

- [Reporte-RedTeam-Template.md](../Reporte-RedTeam-Template.md)
