# CURSO TÉCNICO — Log Maestro
> Nayaär · Agosto 2026
> Documento de referencia acumulativo del curso de fundamentos técnicos

---

## 📌 Contexto del curso

- **Equipo:** iMac 2013 / macOS Catalina 10.15.8 / 16GB RAM / 931GB disco
- **Celular:** Samsung Galaxy A54 5G (Android)
- **Objetivo:** Entender lógica y arquitectura para orquestar herramientas de IA y construir productos digitales
- **Filosofía:** La IA escribe, yo dirijo. No memorizar sintaxis — entender el por qué.

---

## 🗺️ Mapa del curso

### Bloque 1 — Fundamentos
| Semana | Tema | Estado |
|--------|------|--------|
| 1-2 | Terminal y Git | ✅ Completado |
| 3-4 | HTTP y APIs | 🔄 Pendiente |
| 5-6 | Servidor propio (Node.js + Express + Railway) | 🔄 Pendiente |
| 7-8 | WhatsApp Cloud API | 🔄 Pendiente |
| 9-10 | IA vía API (Gemini / Claude) | 🔄 Pendiente |

### Bloque 2 — Ciberseguridad y Ethical Hacking
| Semana | Tema | Estado |
|--------|------|--------|
| 11-12 | Fundamentos de redes y seguridad | 🔄 En progreso (practicado antes de tiempo) |
| 13-14 | OSINT | 🔄 En progreso (practicado antes de tiempo) |
| 15-16 | Ethical Hacking introductorio | 🔄 En progreso (TryHackMe activo) |

---

## 💻 COMANDOS DE TERMINAL (macOS / Linux)

### Navegación básica

| Comando | Significado | Para qué sirve |
|---------|------------|----------------|
| `pwd` | Print Working Directory | Muestra en qué carpeta estás parado |
| `ls` | List | Muestra archivos y carpetas en la ubicación actual |
| `ls -la` | List Long All | Lista detallada incluyendo archivos ocultos, permisos, tamaño y fechas |
| `cd [carpeta]` | Change Directory | Entra a una carpeta |
| `cd ..` | Change Directory up | Regresa un nivel hacia arriba |
| `open .` | Open here | Abre en el Finder la carpeta donde estás parado |
| `open -a [App] [archivo]` | Open with Application | Abre un archivo con una app específica |

### Archivos y carpetas

| Comando | Significado | Para qué sirve |
|---------|------------|----------------|
| `mkdir [nombre]` | Make Directory | Crea una carpeta nueva |
| `touch [nombre]` | Touch | Crea un archivo vacío |
| `rm [archivo]` | Remove | Elimina un archivo |
| `rm -rf [carpeta]` | Remove Recursive Force | Elimina una carpeta con todo su contenido. ⚠️ Sin confirmación |
| `cp [origen] [destino]` | Copy | Copia un archivo |
| `mv [origen] [destino]` | Move | Mueve o renombra un archivo |
| `cat [archivo]` | Concatenate | Muestra el contenido completo de un archivo de un jalón |
| `less [archivo]` | Less | Muestra el contenido página por página, con flechas arriba/abajo. Sal con `q` |
| `more [archivo]` | More | Muestra el contenido página por página, solo hacia adelante. Sal con `q` |
| `find [ruta] -name "[nombre]"` | Find | Busca archivos por nombre en una ruta |
| `ls > archivo.txt` | Redirección | Guarda la salida de un comando en un archivo en vez de mostrarla en pantalla |

### Sistema y permisos

| Comando | Significado | Para qué sirve |
|---------|------------|----------------|
| `sudo [comando]` | Superuser Do | Ejecuta un comando con permisos de administrador |
| `chmod 600 [archivo]` | Change Mode | Cambia permisos: 600 = solo el dueño puede leer y escribir |
| `ps aux` | Process Status | Muestra todos los procesos corriendo en el sistema |
| `df -h /` | Disk Free Human | Muestra espacio disponible en disco en formato legible |
| `man [comando]` | Manual | Muestra la documentación completa de cualquier comando |

### Red y conectividad

| Comando | Significado | Para qué sirve |
|---------|------------|----------------|
| `ping -c 4 [IP]` | Ping | Envía 4 paquetes de prueba a una IP para ver si responde. `-c` = count |
| `ipconfig getifaddr en1` | IP Config | Muestra tu IP local en la interfaz WiFi (en1) |
| `curl ifconfig.me` | cURL | Muestra tu IP pública (la que ve internet) |
| `curl --interface en1 ifconfig.me` | cURL por interfaz | Muestra tu IP real ignorando el túnel VPN |
| `netstat -nr \| grep default` | Network Statistics | Muestra las rutas de red — útil para ver si el VPN está activo |
| `route -n get default` | Route | Muestra la ruta default y qué interfaz usa |
| `dig [dominio] @[IP]` | Domain Info Groper | Consulta un servidor DNS específico sobre un dominio |
| `dig axfr [dominio] @[IP] +notcp` | AXFR Query UDP | Solicita transferencia de zona DNS por UDP |
| `sudo tcpdump -i [interfaz] port 53` | TCP Dump | Captura tráfico de red en tiempo real en una interfaz específica |
| `host -l [dominio] [IP]` | Host lookup | Alternativa a dig para consultas DNS |

### Firewall (macOS)

| Comando | Para qué sirve |
|---------|----------------|
| `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate` | Ver si el firewall está activo (State=1=activo, State=0=apagado) |
| `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on` | Activar firewall |
| `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate off` | Desactivar firewall |
| `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --listapps` | Ver todas las apps con permisos de firewall |
| `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --remove [ruta]` | Quitar una app del firewall |
| `chmod 600 [archivo]` | Restringir permisos: solo el dueño puede leer/escribir |

---

## 🔧 GIT Y GITHUB

### Conceptos clave

- **Git** — sistema de control de versiones que vive en tu computadora. Guarda "fotos" (commits) de tu proyecto en el tiempo.
- **GitHub** — sitio web donde subes esas fotos a internet para respaldo y colaboración.
- **Commit** — "foto" permanente del estado de tu proyecto en un momento específico, con fecha, hora y mensaje descriptivo.
- **Push** — subir tus commits locales a GitHub.
- **Pull** — bajar cambios de GitHub a tu computadora.
- **Repository (repo)** — carpeta de proyecto con historial de Git.

### Flujo básico

```
Cambias archivos → git add → git commit → git push
```

### Comandos Git

| Comando | Para qué sirve |
|---------|----------------|
| `git init` | Inicializa un repositorio en la carpeta actual. Solo se corre una vez por proyecto |
| `git add [archivo]` | Prepara un archivo para incluirlo en el próximo commit |
| `git add .` | Prepara TODOS los archivos modificados |
| `git commit -m "mensaje"` | Toma la foto con una descripción |
| `git push -u origin main` | Sube los commits a GitHub por primera vez |
| `git push` | Sube commits posteriores |
| `git pull` | Baja cambios de GitHub |
| `git status` | Muestra qué archivos han cambiado |
| `git log` | Muestra el historial de commits |
| `git config --global user.name "Nombre"` | Configura tu nombre para los commits |
| `git config --global user.email "email"` | Configura tu email para los commits |
| `git config --global --list` | Muestra tu configuración actual de Git |
| `git remote add origin [URL]` | Conecta tu repo local con GitHub |
| `git branch -M main` | Renombra la rama principal a "main" |

### GitHub — Token de acceso personal
GitHub ya no acepta contraseñas normales para push desde Terminal. Se usa un **Personal Access Token** como contraseña. Se genera en: github.com → Settings → Developer settings → Personal access tokens → Tokens (classic).

---

## 🛡️ NMAP — Escáner de red

### Conceptos clave

- **Puerto** — "puerta" de comunicación en un dispositivo. Cada servicio usa un puerto específico.
- **Puerto abierto** — hay un servicio activo escuchando conexiones.
- **Puerto cerrado** — no hay servicio, pero responde inmediatamente diciendo "no hay nada".
- **Puerto filtrado** — un firewall bloquea la respuesta. nmap espera timeout de cada puerto (tarda más).
- **TCP** — protocolo de red orientado a conexión. El más común. nmap lo escanea por default.
- **UDP** — protocolo sin conexión. Más rápido pero menos confiable. DNS usa UDP (puerto 53).

### Comandos nmap

| Comando | Para qué sirve |
|---------|----------------|
| `nmap [IP]` | Escaneo básico TCP de los 1000 puertos más comunes |
| `nmap -Pn [IP]` | Escanea sin ping previo — útil cuando el firewall bloquea ICMP |
| `nmap -sU -p 53 [IP]` | Escanea el puerto 53 por UDP |
| `nmap -sV [IP]` | Detecta versiones de servicios en puertos abiertos |

### Puertos comunes

| Puerto | Protocolo | Servicio |
|--------|-----------|---------|
| 22 | TCP | SSH — acceso remoto por Terminal |
| 53 | UDP/TCP | DNS — resolución de nombres de dominio |
| 80 | TCP | HTTP — web sin cifrar |
| 443 | TCP | HTTPS — web cifrada |
| 5060 | UDP | SIP — llamadas VoIP (intercomunicadores Akuvox) |
| 9090 | TCP | Panel de administración de router |

### Puertos del router de Megacable (`192.168.100.1`)
```
53/tcp   → DNS
80/tcp   → Panel de administración web
8022/tcp → Acceso remoto de Megacable (filtrado)
9090/tcp → Interfaz de administración
9091/tcp → Servicio interno
```

---

## 🔍 DNS — Sistema de nombres de dominio

### Conceptos clave

- **DNS** — traduce nombres de dominio (google.com) a IPs (142.250.x.x). Tu router es un servidor DNS local.
- **Registro A** — dirección IPv4 del dominio.
- **Registro AAAA** — dirección IPv6 del dominio.
- **Registro MX** — servidor de correo del dominio.
- **Registro NS** — servidores de nombres que controlan el dominio.
- **Registro SOA** — registro maestro de la zona DNS.
- **TTL** — Time To Live — tiempo en segundos que el dato vive en caché antes de actualizarse.
- **AXFR** — transferencia de zona DNS completa. A veces revela todos los registros de un dominio.
- **DNS Hijacking** — atacante cambia el servidor DNS de tu red para redirigirte a sitios falsos.

### robots.txt
Archivo público en cualquier servidor web (`dominio.com/robots.txt`). Le dice a Google qué no indexar — pero cualquier humano puede leerlo. A veces contiene información sensible por descuido del administrador.

---

## 🔐 SEGURIDAD DE RED

### Tu mapa de IPs
```
187.243.219.133  → IP pública Megacable (la ve internet sin VPN)
159.26.98.241    → IP ProtonVPN EE.UU. (la ve internet con VPN activo)
192.168.100.1    → Tu router Megacable
192.168.100.73   → Tu iMac
192.168.100.24   → Tu Samsung A54
171.25.193.81    → Nodo de salida Tor (Suecia, operado por DFRI)
```

### Capas de protección de tu red
1. **NAT del router** — bloquea conexiones entrantes no solicitadas desde internet
2. **Firewall de macOS** — bloquea conexiones entrantes al iMac (State=1 confirmado)
3. **Firewall de Android** — activo por default, todos los puertos filtrados
4. **ProtonVPN** — cifra todo el tráfico, cambia tu IP pública, protege contra DNS hijacking
5. **Tor Browser** — 3 capas de cifrado, anonimato avanzado (dentro de Kali)

### VPN vs Tor
| | VPN | Tor |
|-|-----|-----|
| Velocidad | Rápida | Lenta |
| Anonimato | Medio (proveedor sabe quién eres) | Alto (nadie conoce origen y destino simultáneamente) |
| Costo | Gratis (ProtonVPN free) o pago | Gratis |
| Uso | Privacidad diaria | Anonimato avanzado |
| DNS | ProtonVPN maneja DNS cifrado | DNS dentro del circuito Tor |

---

## 🕵️ OSINT — Inteligencia de fuentes abiertas

### Herramientas usadas

**Shodan** (`shodan.io`) — buscador de dispositivos conectados a internet. Muestra IPs, puertos abiertos, versiones de firmware, y a veces credenciales expuestas. Clasifica dispositivos como "honeypot" cuando detectan comportamiento anómalo.

**VirusTotal** (`virustotal.com`) — analiza archivos con 70+ motores antivirus simultáneamente. Primera línea de defensa para archivos sospechosos.

**exiftool** — lee metadatos de prácticamente cualquier tipo de archivo.

### exiftool — comandos

| Comando | Para qué sirve |
|---------|----------------|
| `exiftool [archivo]` | Muestra todos los metadatos del archivo |
| `exiftool -all= [archivo]` | Borra todos los metadatos del archivo |

### Metadatos por tipo de archivo

**Fotos de celular (JPG/HEIC con GPS activo):**
- Marca y modelo del celular
- Fecha y hora exacta
- Zona horaria → revela país/región
- Coordenadas GPS (si el permiso está activo)
- MCC Data → código de red celular (revela país aunque GPS esté apagado)
- Versión de firmware del celular

**Documentos Office (Word/Excel/PowerPoint):**
- Nombre del autor (tomado de la cuenta de Windows/Office)
- Último editor
- Fecha de creación y modificación
- Software y versión usada
- A veces: ruta de carpeta del proyecto, nombre de computadora

**PDFs generados desde macOS (Quartz):**
- No incrustan nombre de usuario
- Sí muestran versión de macOS usada
- Fecha de creación

**Archivos de audio (AIFF/WAV/MP3):**
- Etiquetas ID3: artista, álbum, título, año
- Software usado para exportar (Logic Pro, Pro Tools, etc.)
- Fecha de modificación

### Por qué las redes sociales eliminan metadatos
WhatsApp, Instagram, Facebook, TikTok, Twitter/X eliminan metadatos deliberadamente al procesar imágenes para:
1. Reducir tamaño de archivo (menos costo de almacenamiento)
2. Privacidad del usuario (evitar filtrar ubicación GPS de todos los usuarios)

**Excepción:** Telegram si envías como **archivo/documento** (no como imagen) conserva metadatos completos.

---

## 🐉 KALI LINUX

### Instalación
- **Herramienta:** VirtualBox 6.1.50 (última versión compatible con macOS Catalina)
- **Imagen:** Kali Linux 2026.2 preconfigurada para VirtualBox (`.vbox` + `.vdi`)
- **RAM asignada:** 4096 MB
- **Disco virtual:** 80 GB
- **Credenciales default:** usuario `kali`, contraseña `kali` (cambiada en sesión)
- **Host key** (liberar mouse): `Left ⌘`

### Diferencias Mac vs Kali Linux
| | Mac (zsh) | Kali Linux (bash/zsh) |
|-|-----------|-----------------------|
| Copiar | `Cmd+C` | `Ctrl+C` |
| Pegar | `Cmd+V` | `Ctrl+V` |
| Instalar paquetes | `brew install` | `apt install` |
| Carpeta home | `/Users/a1986STUDIOS` | `/home/kali` |
| Comandos base | Iguales (`ls`, `cd`, `pwd`, `sudo`, etc.) | Iguales |

### apt — gestor de paquetes de Linux
```bash
sudo apt update          # actualiza la lista de paquetes disponibles
sudo apt install [paquete] -y   # instala un paquete sin preguntar
sudo apt upgrade         # actualiza todos los paquetes instalados
```

### Herramientas instaladas en Kali esta sesión
- `tor` + `torbrowser-launcher` — red Tor y navegador
- Tor Browser 15.0.19 — descargado manualmente desde torproject.org

### Carpeta compartida Mac ↔ Kali
Configurada en VirtualBox → Settings → Shared Folders → Downloads  
Accesible en Kali en: `/media/sf_Downloads/`

---

## 🧅 TOR

### Qué es
Red de anonimato creada por la **Marina de los Estados Unidos** en los 90 (investigadores Paul Syverson, Michael Reed, David Goldschlag). Liberado como software open source en 2002.

Funciona con 3 capas de cifrado anidadas — cada nodo solo puede descifrar su propia capa y no conoce simultáneamente el origen y el destino.

### Dark web vs Deep web
- **Deep web** — contenido no indexado por Google: tu email, tu banco, intranets. NO es oscura ni misteriosa.
- **Dark web** — solo accesible via Tor. Dominos `.onion`. Contiene tanto contenido legítimo (NYT, DuckDuckGo, SecureDrop) como ilegal.
- **Tor** — la herramienta para acceder, no es sinónimo de dark web.

### Sitios .onion legítimos probados
```
check.torproject.org        → verificar conexión Tor y ver IP del nodo de salida
duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion → DuckDuckGo
```

### Nodo de salida usado (agosto 2026)
```
IP: 171.25.193.81
País: Suecia 🇸🇪
Operador: DFRI (Digital Freedom Initiative — ONG sueca de privacidad)
Ancho de banda: 159 MiB/s total (8 relays)
```

### Configuración de seguridad recomendada
En Tor Browser → Escudo → **Safest** — desactiva JavaScript globalmente. Los sitios legítimos funcionan sin él.

---

## 📱 ADB — Android Debug Bridge

### Qué es
Herramienta oficial de Google para comunicarse con un dispositivo Android desde una computadora. Parte del Android SDK. Permite control casi completo del dispositivo.

### Requisitos para conectar
1. Modo desarrollador activado (Ajustes → Acerca del teléfono → Número de compilación → 7 taps)
2. Depuración inalámbrica activada
3. Mismo WiFi que la computadora
4. Emparejar con código de 6 dígitos (una sola vez por computadora)

**⚠️ Siempre apagar depuración inalámbrica cuando no se use.**

### Instalación en Mac
```bash
brew install android-platform-tools
adb version  # verificar instalación
```

### Comandos ADB

#### Conexión
```bash
adb pair [IP:puerto]          # emparejar dispositivo (primera vez)
adb connect [IP:puerto]       # conectar al dispositivo
adb devices                   # ver dispositivos conectados
adb kill-server               # reiniciar el servidor ADB
```

#### Gestión de apps
```bash
adb -s [IP] shell pm list packages        # todas las apps instaladas
adb -s [IP] shell pm list packages -3     # solo apps de terceros (no sistema)
adb -s [IP] shell pm uninstall --user 0 [paquete]  # desinstalar app sin root
```

#### Apps borradas esta sesión
| Paquete | App | Razón |
|---------|-----|-------|
| `com.celltick.lockscreen` | Start (pantalla de bloqueo) | Nunca instalada, permisos sospechosos, posiblemente preinstalada por operador |
| `m2m.mobile` | M2M Mobile (llamadas internacionales) | Ya no se usa |
| `com.sec.android.app.kidshome` | Modo Niños Samsung | No se usa |

#### Exploración del sistema
```bash
adb -s [IP] shell                          # entrar al shell del Android
adb -s [IP] shell getprop ro.product.model  # modelo del dispositivo
adb -s [IP] shell getprop ro.build.version.release  # versión Android
adb -s [IP] shell dumpsys battery          # estado de batería
adb -s [IP] shell ps | head -30            # procesos activos
adb -s [IP] shell ls /sdcard/DCIM/        # carpetas de fotos
```

#### Control remoto
```bash
# Tomar screenshot y guardar en Mac
adb -s [IP] shell screencap /sdcard/screenshot.png && adb -s [IP] pull /sdcard/screenshot.png ~/Desktop/

# Transferir archivos
adb -s [IP] pull /sdcard/DCIM/Screenshots/ ~/Desktop/Screenshots/   # celular → Mac
adb -s [IP] push ~/Desktop/archivo.pdf /sdcard/Download/            # Mac → celular

# Escribir texto
adb -s [IP] shell input text "texto a escribir"

# Simular tap en coordenadas
adb -s [IP] shell input tap [X] [Y]

# Simular tecla Enter (código 66)
adb -s [IP] shell input keyevent 66

# Abrir cámara
adb -s [IP] shell am start -a android.media.action.IMAGE_CAPTURE

# Abrir URL en navegador
adb -s [IP] shell am start -a android.intent.action.VIEW -d "https://url.com"

# Apagar/encender pantalla
adb -s [IP] shell input keyevent 26   # apagar
adb -s [IP] shell input keyevent 82   # encender
```

#### Coordenadas del Samsung A54 — botón de enviar WhatsApp
```
X: 981    Y: 1251
```

### Equivalente para iPhone
**libimobiledevice** — open source pero muy limitado. Apple restringe deliberadamente el acceso al sistema en iOS.

---

## 🏠 HOMEBREW

Gestor de paquetes para Mac — equivalente a `apt` de Linux o App Store pero para herramientas de Terminal.

```bash
brew install [herramienta]        # instalar herramienta de Terminal
brew install --cask [app]         # instalar aplicación gráfica
brew --version                    # verificar instalación
```

**⚠️ Nota:** Homebrew 6.x ya no soporta macOS Catalina oficialmente. Algunas instalaciones fallan (Git). Funciona para herramientas simples (p7zip, android-platform-tools).

---

## 🛠️ HERRAMIENTAS INSTALADAS

| Herramienta | Dónde | Comando | Para qué |
|-------------|-------|---------|----------|
| nmap 7.99 | Mac | `nmap` | Escáner de red y puertos |
| exiftool 13.55 | Kali | `exiftool` | Leer/borrar metadatos de archivos |
| Homebrew 6.0.14 | Mac | `brew` | Gestor de paquetes |
| p7zip 17.06 | Mac | `7z x` | Descomprimir archivos .7z |
| android-platform-tools 37.0.1 | Mac | `adb` | Control de dispositivos Android |
| VirtualBox 6.1.50 | Mac | App | Máquinas virtuales |
| Kali Linux 2026.2 | VirtualBox | VM | Sistema operativo de ethical hacking |
| Tor Browser 15.0.19 | Kali | App | Navegación anónima via red Tor |
| ProtonVPN 5.0.349 | Mac | App | VPN gratuita con tier ilimitado |
| Git 2.24.3 | Mac | `git` | Control de versiones |

---

## 🎯 RETOS COMPLETADOS EN TRYHACKME

### 1. Pickle Rick
- **Tipo:** Web exploitation + command execution
- **Técnicas usadas:** Information disclosure (código fuente HTML + robots.txt), panel de comandos web, navegación Linux, `less` como alternativa a `cat` bloqueado, `sudo` para acceso a /root
- **Flags encontradas:** 3/3 ✅

### 2. DNS Enumeration (givemetheflag.com)
- **Tipo:** DNS reconnaissance
- **Técnicas usadas:** `nmap` TCP (puerto 53 cerrado), `nmap -sU` UDP (puerto 53 abierto), `dig` con `+notcp` para forzar UDP, diagnóstico por capas
- **Aprendizaje clave:** DNS usa UDP por default en puerto 53. `filtered` vs `closed`. `+notcp` fuerza consulta UDP en `dig`.
- **Flag encontrada:** 1/1 ✅

---

## 📚 CONCEPTOS CLAVE

### MTU y tamaño de paquetes
- **MTU** (Maximum Transmission Unit) = tamaño máximo de un paquete de red = 1500 bytes estándar Ethernet
- WireGuard usa 1420 bytes (80 bytes para el encabezado de cifrado)
- **Jumbo Frames** = hasta 9000 bytes, solo en redes internas controladas

### WireGuard
Protocolo de VPN moderno y rápido. Más simple y eficiente que OpenVPN. ProtonVPN lo usa internamente. Se aprenderá a montar propio en Semana 5-6.

### Criptografía de clave pública (simplificado)
Usa números primos enormes. Ejemplo: `17 × 11 = 187` (público), pero factorizar 187 → 17 y 11 (privado) es trivial. Con números de 2048 dígitos es computacionalmente imposible de factorizar. Tor aplica esto 3 veces en cadena.

### NAT (Network Address Translation)
El router traduce entre la IP pública (la de Megacable, una sola para toda la casa) y las IPs privadas de cada dispositivo interno. Bloquea conexiones entrantes no solicitadas — por eso no pueden "entrar" a tu Mac directamente con tu IP pública.

### ISP (Internet Service Provider)
Proveedor de Servicio de Internet. En tu caso: Megacable. Quien te da la conexión y por donde pasa todo tu tráfico (sin VPN).

### Shell
El programa que interpreta y ejecuta comandos en una Terminal. Tu Mac usa `zsh`, Linux usa `bash` o `sh`, Android usa `sh`. `adb shell` = "dame acceso a la Terminal interna del Android".

---

## 🔑 GITHUB

- **Usuario:** holasomosseda
- **Repo del curso:** `curso_terminal`
- **URL:** `https://github.com/holasomosseda/curso_terminal`
- **Primer commit:** `b001388` — "primera sesion: comandos basicos de terminal"

---

## 📝 LOG DE SESIONES

### Sesión 1 — Terminal básica
- Primer `pwd`, `ls`, `cd`, `cd ..`
- `mkdir curso_terminal`, `touch sesion_01.md`
- `open -a TextEdit sesion_01.md`

### Sesión 2 — Git y GitHub
- `git init`, `git add`, `git commit`, `git push`
- Personal Access Token de GitHub
- Primer push exitoso a `github.com/holasomosseda/curso_terminal`

### Sesión 3 — nmap, Homebrew, TryHackMe (Pickle Rick)
- Instalación de nmap vía `.dmg` oficial
- Enlace simbólico: `sudo ln -s /Applications/nmap.app/.../nmap /usr/local/bin/nmap`
- Escaneo del router: 4 puertos abiertos
- Reto Pickle Rick completado en TryHackMe

### Sesión 4 — DNS, Firewall, Shodan, VirtualBox, Kali, Tor, ProtonVPN
- `dig` con UDP (`+notcp`) — reto DNS TryHackMe completado
- Consulta DNS al propio router (`dig any google.com @192.168.100.1`)
- Instalación VirtualBox 6.1.50 en Catalina (con aprobación de extensión en Security)
- Kali Linux 2026.2 instalado y funcionando
- ProtonVPN instalado y conectado
- Tor Browser instalado en Kali y primera conexión a red Tor
- Nodo de salida identificado: DFRI, Suecia

### Sesión 5 — exiftool, ADB, metadatos
- exiftool en Kali con archivos reales (PDF Akuvox, XLSX demo, fotos, audio hebreo)
- ADB instalado en Mac, Samsung A54 conectado por WiFi
- Apps borradas: celltick.lockscreen, m2m.mobile, kids home
- Control remoto del celular: screenshot, texto en WhatsApp, tap con coordenadas, abrir cámara, explorar sistema de archivos
- Carpetas en hebreo borradas con wildcard

---

*Última actualización: Agosto 2026*
