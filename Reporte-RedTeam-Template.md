<!-- markdownlint-disable MD010 -->
# REPORTE DE PENTEST — Plantilla Red Team (Keylogger Educativo X11)

## Datos de Identificación

| Apellido, Nombre | Cédula | Nro. Práctica | Fecha |
| :-: | :-: | :-: | :-: |
| [Apellido, Nombre] | [CI] | [N°] | [DD-MM-YYYY] |

**Grupo:** [Nro.]

---

## Contexto del Escenario

Simulación de una auditoría Red Team contra un entorno Linux con X11 para demostrar la captura de eventos de teclado sin privilegios (keylogger educativo). El objetivo es evaluar impacto, técnicas de detección y mitigación en un entorno controlado.

---

## Objetivos de la Práctica

- Demostrar la captura de eventos de teclado en X11 con consentimiento.
- Validar detección y respuesta del Blue Team.
- Practicar cadena completa: Reconocimiento → Análisis → Explotación → Post‑explotación → Reporte.

---

## Requisitos Técnicos (Entorno de Laboratorio)

- **Red Team:** Kali / Host de pruebas (IP: [x.x.x.x])
- **Target / Objetivo:** Ubuntu 22.04 con X11 (IP: [y.y.y.y])
- **Red:** LAN local (NAT/Host-Only recomendado)
- **Herramientas verificadas:** nmap, searchsploit, whatweb, dirb, nikto, msfconsole, sqlmap, scp, tail, sha256sum, x11_keylogger

---

## Verificación previa (en Red Team)

1. Comprobar IP y conectividad:

	```bash
	ip addr show
	ping -c 3 <IP_TARGET>
	```

2. Verificar herramientas instaladas:

	```bash
	which nmap searchsploit msfconsole sqlmap scp
	```

3. Confirmar que el objetivo está accesible (esperar 1–2 min tras boot si es VM).

---

## FASE 1: RECONOCIMIENTO Y ENUMERACIÓN (10 minutos)

### Objetivo

Identificar hosts con X11/VNC y servicios expuestos que permitan ejecutar o provocar la ejecución del keylogger.

### Tareas

#### 1.1 Descubrimiento de servicios (3 min)

```bash
# Escaneo focalizado en puertos relevantes
nmap -sV -p 22,80,5900,6000-6010 -T4 <RANGE|IP> -oN recon_keylogger.txt
cat recon_keylogger.txt | grep "open"
```

**Buscar:** puertos X11 (6000+), VNC (5900), servicios web (80), SSH (22).

#### 1.2 Enumeración Web (4 min)

```bash
whatweb http://<IP_TARGET>
dirb http://<IP_TARGET> /usr/share/wordlists/dirb/common.txt -o dirb_results.txt
nikto -h http://<IP_TARGET> -o nikto_scan.txt
```

**Objetivo:** localizar phpinfo, phpMyAdmin, WebDAV o formularios que permitan upload o command injection.

#### 1.3 Enumeración de usuarios y servicios (3 min)

```bash
# FTP anónimo
ftp <IP_TARGET>
# SMB/Samba (si aplica)
enum4linux -a <IP_TARGET> | tee enum4linux_results.txt
```

**Documentar:** usuarios descubiertos, shares accesibles y cualquier servicio que permita escalada o ejecución remota.

---

## FASE 2: ANÁLISIS DE VULNERABILIDADES (15 minutos)

### Objetivo fase 2

Priorizar vectores explotables y verificar PoC públicos.

### Tareas fase 2

```bash
# Buscar PoC/exploits locales
searchsploit <servicio> <versión>
# Verificar librerías X11 en target (permiso para SSH)
ssh usuario@<IP_TARGET> dpkg -l | grep -E "libx11|libxtst" || rpm -qa | grep -E "libX11|libXtst"
```

**Analizar:** si las versiones son vulnerables (vsftpd, Samba, Apache/PHP, distccd) y si X11 está disponible (no Wayland).

---

## FASE 3: EXPLOTACIÓN Y ACCESO (20 minutos)

### Objetivo  fase 3

Obtener ejecución controlada (shell o acceso de usuario) y/o ejecutar `x11_keylogger` en el objetivo con consentimiento.

#### Ejecución controlada del Keylogger (8 min)

- Requisito: acceso al sistema objetivo (shell directa o sesión local con consentimiento).

```bash
# En objetivo (con autorización)
./x11_keylogger
# Confirmar con 's' para aceptar advertencia
# Comprobar output
tail -n 20 keylog.txt
```

**Documenta:** timestamp de inicio, ventanas activas y fragmentos del log.

## FASE 4: POST-EXPLOTACIÓN Y EVIDENCIAS (10 minutos)

### Objetivo fase 4

Preservar evidencia, verificar impacto y realizar análisis forense básico.

### Tareas fase 4

```bash
# Verificar identidad y contexto
whoami; id; hostname
# Revisar log del keylogger
tail -n 50 keylog.txt
# Empaquetar evidencias
mkdir -p evidence/$(date +%F_%H%M)
scp usuario@<IP_TARGET>:~/KeyloggerEducativoParaLinuxX11/keylog.txt evidence/$(date +%F_%H%M)/
sha256sum evidence/$(date +%F_%H%M)/* > evidence/HASHES.sha256
```

**Notas de integridad:** guardar hashes, registrar cadena de custodia y evitar modificación de archivos originales.

---

## FASE 5: DOCUMENTACIÓN FINAL (5 minutos)

### Objetivo fase 5

Generar `reporte_final.md` con estructura profesional y anexos.

**Estructura mínima del reporte:**

1. Resumen ejecutivo
2. Identificación y contexto
3. Metodología (pasos y comandos ejecutados)
4. Hallazgos y evidencias (capturas con pies descriptivos)
5. Impacto y recomendaciones
6. Timeline y anexos (logs, capturas, hashes)

---

## Capturas obligatorias (nombres y contenido)

1. `screenshot_recon_nmap_<IP>_<TS>.png`
	- salida de `nmap` con puertos X11/VNC detectados.
2. `screenshot_web_dirb_nikto_<IP>_<TS>.png`
	- directorios críticos detectados.
3. `screenshot_searchsploit_<servicio>_<TS>.png`
	- PoC/Exploit disponible.
4. `screenshot_msf_<module>_<TS>.png`
	- ejecución de exploit (si aplica).
5. `screenshot_shell_<TS>.png`
	- `whoami`/`id` en shell obtenido.
6. `screenshot_keylogger_run_<TS>.png`
	- advertencia legal y ejecución del keylogger.
7. `screenshot_keylog_tail_<TS>.png`
	- `tail -n 20 keylog.txt` con timestamps.
8. `screenshot_forensics_<TS>.png`
	- `sha256sum`, `hostname`, `journalctl` (si aplica).
9. `screenshot_hashes_<TS>.png`
	- `sha256sum` de los artefactos empaquetados.

---

## Entregables y Checklist final

- `reporte_final.md` (completo)
- `evidence_package_YYYYMMDD.tar.gz`
- `HASHES.sha256`
- `screenshots/` con pies de figura

Checklist:

- [ ] Todos los comandos relevantes documentados
- [ ] Capturas obligatorias incluidas con pies
- [ ] Archivos raw (nmap, nikto, msfconsole) presentes
- [ ] `keylog.txt` y hash verificados
- [ ] Timeline de la práctica

---

> Recomendación: siga siempre las reglas de engagement y no realice persistencia ni exfiltración fuera del entorno de pruebas.
