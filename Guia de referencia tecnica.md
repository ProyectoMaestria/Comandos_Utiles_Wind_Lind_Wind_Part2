# Guía de referencia técnica

**Windows Server, discos, Debian, red y GitHub — resumen de sesión**
Preparado para Eduardo · 14 de diciembre de 2026

Compendio de los procedimientos resueltos en esta sesión, listos para reutilizar. En los comandos de disco, verifica siempre el disco/partición antes de ejecutar, y en una VM toma un snapshot previo como red de seguridad.

---

## 1. Recuperar el serial de Windows Server (licencia educativa)

Las llaves del programa educativo de Azure viven en tu cuenta, no en tus apuntes. Mientras el estatus de estudiante esté activo: portal.azure.com → buscar **Education** → menú **Software** → elegir el producto → botón **View Key**.

Si ya perdiste el acceso (p. ej. tras graduarte) pero tienes la máquina instalada, el serial se recupera del propio disco **sin necesidad de la contraseña**, con **ShowKeyPlus** (gratuito, GitHub): te muestra la "Installed Key".

- Con el disco conectado como secundario en otro PC, ShowKeyPlus lee el hive offline en `X:\Windows\System32\config\SOFTWARE`.
- El método `wmic ... OA3xOriginalProductKey` NO sirve aquí: solo recupera llaves OEM grabadas en la BIOS, no las escritas a mano.
- El software ya instalado y activado sigue funcionando aunque el acceso al programa termine.

---

## 2. Limpiar y formatear un disco con diskpart (reutilizable)

Secuencia completa para dejar un disco en limpio y formateado en NTFS (ej. para guardar VMs). En cmd **como administrador**:

```
diskpart
list disk
select disk 0            <- ajusta el numero; NO el del sistema en uso
online disk              <- solo si aparece "Desconectado" (flecha abajo)
attributes disk clear readonly
detail disk              <- CONFIRMA que es el disco correcto
clean                    <- borra todas las particiones
convert gpt
create partition primary
list partition
select partition 1       <- la grande; si hay "Reservada/MSR" ~16MB, esa NO
format fs=ntfs label="VMs" quick
assign
exit
```

- Detalle que da el error "parámetro incorrecto": el `quick` va **al final** y el label entre comillas: `format fs=ntfs label="VMs" quick`.
- `online disk` y `attributes disk clear readonly` solo hacen falta si el disco está Desconectado.
- "primary" no significa booteable: en GPT es solo el comando para crear una partición normal.

---

## 3. Diferenciar dos discos idénticos y no formatear el equivocado

El número de disco (0, 1, 2...) lo asigna el firmware por orden de puerto, no por tamaño ni instalación, y **puede cambiar** si mueves cables. Con discos idénticos, identifica por **contenido**, no por número:

- En Administración de discos (`diskmgmt.msc`): el disco cuyo volumen diga **(C:) Arranque, Archivo de paginación** es el del sistema en uso: NO se toca.
- En diskpart: `select disk X` + `detail disk` para ver sus particiones antes de `clean`.
- A prueba de sustos: desconecta físicamente el disco que quieres conservar y deja solo el objetivo.

---

## 4. Instalar Windows Server 2025 (edición y arranque)

- Elige **Standard** en el setup para que cuadre con una llave Standard (si eliges Datacenter, la rechaza).
- Español o inglés es indiferente para la activación.
- No hace falta crear particiones a mano: selecciona el disco en bruto y el instalador crea EFI, recovery y principal.
- En equipos viejos (Haswell/i5 4ª gen) vigila el modo de arranque: si el USB bootea en UEFI va a GPT; si la board está en Legacy/BIOS pedirá MBR. Lo define cómo booteas el USB.

---

## 5. Terminal de GNOME en modo oscuro

El terminal tiene su propio perfil de colores, no hereda el tema. Primero identifica cuál es:

```
ps -o comm= -p $(ps -o ppid= -p $$)
```

- **gnome-terminal**: Preferencias → Perfil → pestaña Colores → desmarca "Usar colores del tema del sistema" → elige un esquema oscuro.
- **kgx / gnome-console**: no tiene colores propios, sigue el tema del sistema:

```
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

---

## 6. Instalar Google Chrome en Debian

Chrome no está en los repos de Debian. La vía limpia (y con actualizaciones automáticas) es el .deb oficial:

```
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install ./google-chrome-stable_current_amd64.deb
```

- El `./` hace que apt resuelva las dependencias solo.
- Ese .deb agrega el repo y la llave de Google, así que se actualiza con `apt update && apt upgrade`.
- Úsalo con tu usuario normal (no root). Solo amd64.

---

## 7. Configurar Git en Debian

```
sudo apt install git
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --global core.editor nano
git config --global credential.helper store
git config --global --list
```

- Usa el **mismo correo** que tienes en GitHub para que te atribuya los commits.

---

## 8. Token de GitHub y autenticación por terminal

Crear un **fine-grained token**: github.com → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token. Elige el repo privado y en permisos pon **Contents: Read and write** (eso cubre push y pull). Cópialo: solo se muestra una vez.

- Agrega **Workflows: Read and write** SOLO si vas a modificar archivos en `.github/workflows/`.

Autenticación: al primer `clone`/`push` por HTTPS, git pide usuario (tu nombre de GitHub) y contraseña (**pega el token**). Con `credential.helper store` no vuelve a pedirlo.

- Alternativa clásica: Tokens (classic) con scope `repo`.
- Para largo plazo sin tokens que expiran: SSH (`ssh-keygen -t ed25519` y subir la llave pública a GitHub).
- No metas el token en la URL del remoto: queda en texto plano en `.git/config`.

---

## 9. Diagnóstico de red lenta en Debian (caso real: OpenVPN DCO)

Síntoma: YouTube lento y el speedtest fallaba, con el enlace Ethernet a 1 Gbps y ping limpio. Pasos de diagnóstico:

```
Get-NetAdapter | Format-Table Name, Status, LinkSpeed   # (ver velocidad negociada)
ping -n 50 192.168.x.1      # perdida/latencia al router (local vs upstream)
ping -f -l 1472 8.8.8.8     # prueba de MTU (si falla y 1400 pasa -> MTU baja)
```

**Causa en este caso:** el adaptador **OpenVPN Data Channel Offload (DCO)**. Aunque aparecía "Disconnected", su driver en modo kernel seguía en la ruta de datos rompiendo el offload (LSO/segmentación): los paquetes pequeños pasaban (ping ok) pero las transferencias grandes morían. Deshabilitar ese adaptador devolvió los ~950 Mb.

- Tailscale (Up) no era el problema: vive fuera de la ruta normal a internet salvo que uses exit node.
- Si necesitas esa VPN: actualiza OpenVPN, o añade `disable-dco` en el `.ovpn`.

---

## 10. Ampliar el disco de una VM y que Debian lo reconozca

Tras expandir el disco en VMware, el espacio libre queda al final. Dentro de Debian:

```
lsblk                                   # confirmar que el disco ya muestra el nuevo tamano
echo 1 | sudo tee /sys/block/sda/device/rescan   # si aun no lo ve (o reiniciar)
```

Luego se crece la partición y el filesystem. Nota clave de la sesión: ser VM **no** cambia el problema de adyacencia (el espacio libre sigue al final); solo facilita hacerlo seguro con snapshot o añadir un disco nuevo.

---

## 11. Liberar espacio en / (root) en Debian

Diagnóstico por carpeta sin salir del filesystem de root (flag `-x`):

```
sudo du -h -x --max-depth=1 / 2>/dev/null | sort -hr | head -15
```

Limpiezas seguras que más espacio dieron (de 85% a 61% en esta sesión):

**Locales de idioma** (~1 GB). localepurge con modo `USE_DPKG` solo evita instalaciones futuras; para borrar los existentes:

```
sudo find /usr/share/locale -mindepth 1 -maxdepth 1 -type d \
  ! -name 'en*' ! -name 'es*' ! -name 'C*' -exec rm -rf {} +
```

**Kernels viejos** (cada uno ~400 MB). Ver cuáles hay y quitar los viejos (deja el actual, confirma con `uname -r`):

```
dpkg -l | grep linux-image
sudo apt purge linux-image-6.1.0-13-amd64 linux-image-6.1.0-15-amd64
sudo apt autoremove --purge
sudo apt clean
```

- No borres a mano en `/usr/lib` ni `/usr/share` (salvo locales): se limpia quitando paquetes. `/usr/lib/x86_64-linux-gnu` son dependencias del sistema: NO se tocan.

---

## 12. Pasar el espacio libre a /home con parted

Disco MBR con partición extendida (sda2 contiene swap y /home). Se agranda la extendida y luego la lógica. **Toma snapshot en VMware primero.** El modo `-s` (script) NO funciona porque responde "No" al aviso de partición en uso; hay que hacerlo **interactivo** y escribir **Yes**:

```
sudo parted /dev/sda
  print free
  resizepart 2 100%     -> responder: Yes
  resizepart 6 100%     -> responder: Yes
  quit
sudo partprobe /dev/sda
sudo resize2fs /dev/sda6
df -h /home
```

- Solo crece hacia el espacio libre: no mueve datos, es de bajo riesgo (y el snapshot cubre el resto).
- Darle el espacio a / (root) en cambio exige mover particiones (GParted live, offline): por eso se optó por /home, que tiene el espacio libre pegado detrás.
