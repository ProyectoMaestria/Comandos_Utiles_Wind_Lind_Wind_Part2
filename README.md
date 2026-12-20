# Comandos Útiles Windows / Linux — Parte 2

Continuación de la guía anterior.
Esta parte se centra en:

1. **Equivalencias directas** entre comandos de Linux y Windows CMD.
2. **Transferencia de archivos entre sistemas con `scp`** (incluyendo redes Tailscale).

### Indice
- [Windows_linux](#windows_linux)
- [Ipconfig](#ipconfig)
- [Copiar_scp](#copiar_scp)
- [Alternativas_scp](#alternativas_scp)
- [Comandos_Buscar_legible](#comandos_Buscar_legible)
- [Expresiones_Regulares](#expresiones_Regulares)
---


## Windows_linux
### 1. Equivalencias de comandos: Linux ↔ Windows CMD

| Linux                | Windows CMD                                       | Qué hace |
|----------------------|---------------------------------------------------|----------|
| `ls`                 | `dir`                                             | Listar archivos del directorio |
| `ls -a`              | `dir /a`                                          | Listar incluyendo ocultos |
| `cd`                 | `cd`                                              | Cambiar de directorio |
| `pwd`                | `cd` (solo, sin argumentos)                       | Ver directorio actual |
| `rm archivo`         | `del /q archivo`                                  | Borrar un archivo sin confirmación |
| `rm -rf carpeta`     | `rmdir /s /q carpeta`                             | Borrar carpeta y su contenido |
| `mkdir`              | `mkdir`                                           | Crear carpeta |
| `cp`                 | `copy`                                            | Copiar archivo |
| `cp -r origen dst`   | `xcopy /E /I origen destino`                      | Copiar carpeta recursivamente |
| `mv`                 | `move`                                            | Mover / renombrar |
| `cat archivo`        | `type archivo`                                    | Mostrar contenido de un archivo |
| `clear`              | `cls`                                             | Limpiar pantalla |
| `df -h`              | `wmic logicaldisk get name,freespace,size`        | Ver espacio libre por disco |
| `ifconfig` / `ip a`  | `ipconfig`                                        | Ver interfaces de red |
| `ip a` (completo)    | `ipconfig /all`                                   | Info completa de red |
| `ping 8.8.8.8`       | `ping 8.8.8.8` (en Win usa `ping -t` para loop)   | Ping |
| `ps` / `top`         | `tasklist`                                        | Listar procesos |
| `kill -9 PID`        | `taskkill /F /PID 1234`                           | Matar proceso por PID |
| `killall nombre`     | `taskkill /F /IM nombre.exe`                      | Matar proceso por nombre |
| `netstat -tulpn`     | `netstat -ano`                                    | Puertos y conexiones |
| `grep`               | `findstr`                                         | Buscar texto |
| `whoami`             | `whoami`                                          | Usuario actual |
| `hostname`           | `hostname`                                        | Nombre del equipo |
| `uname -a`           | `ver` / `systeminfo`                              | Info del sistema |
| `reboot`             | `shutdown /r /t 0`                                | Reiniciar ahora |
| `shutdown now`       | `shutdown /s /t 0`                                | Apagar ahora |
| `man comando`        | `comando /?`                                      | Ayuda del comando |

### Notas útiles

- **Ping continuo**
  - Linux: por defecto no se detiene (`Ctrl+C` para parar).
  - Windows: por defecto manda 4 paquetes; usar `ping -t 8.8.8.8` para dejarlo corriendo.
- **Buscar texto en archivos**
  - Linux: `grep "palabra" archivo.txt`
  - Windows: `findstr "palabra" archivo.txt`
- **Listar ocultos**
  - Linux: `ls -a`
  - Windows: `dir /a` (todos) o `dir /a:h` (solo ocultos).

---

## Ipconfig 
	
| Comando        | Argumento | Que Hace ?                         |
|----------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ipconfig`     | /release  | Suelta la IP que el router (DHCP) le dio a tu PC. Tras ejecutarlo quedas sin IP (0.0.0.0) y sin internet momentáneamente.                                                                                           |
|                | /renew    | Pide una IP nueva al router. Es el paso que suele ir después de /release. También resuelve el caso en que Windows no consiguió IP y muestra una 169.254.x.x.                                                        |
|                | /flushdns | Vacía la caché DNS de Windows (la memoria que guarda "dominio → IP" de los últimos sitios visitados). Útil cuando un sitio cambió de servidor y tu PC sigue yendo al viejo, o cuando no resuelve un dominio nuevo.  |
| `libre`        | Libre     |                                                                                                                                                                                                                     |
| `libre`        | Libre     |                                                                                                                                                                                                                     |



---

### Comandos
## 2. Comando y explicacion
| Linux                         | Qué hace                                                               |
|-------------------------------|------------------------------------------------------------------------|
| `apt install net-tools -y`    | Instala comandos com ifconfig, y todo el paquete adicional de red.     |
| ` *** `                       | ******                                                                 |
| ` *** `                       | ******                                                                 |

---

| Windows CMD          | Qué hace                           |
|----------------------|------------------------------------|
| `libre`              | Libre                              |
| `libre`              | Libre                              |
| `libre`              | Libre                              |



---

### Copiar_scp
## 3. Copiar archivos entre sistemas con `scp`

`scp` (Secure Copy) funciona sobre SSH, así que necesita **servidor SSH activo** en la máquina destino.

### 3.1 Sintaxis general
```bash
scp [opciones] origen destino
```

Formatos de ruta remota:
```
usuario@IP:/ruta/destino/
usuario@host:/ruta/destino/
```

Flags útiles:
- `-r` → copiar carpetas (recursivo).
- `-P 2222` → usar un puerto SSH distinto al 22.
- `-i llave.pem` → usar llave privada específica.

---

### 3.2 De **Linux → Windows**

Desde la máquina Linux, copiar un archivo a la carpeta `Downloads` del usuario `worm` en Windows:

```bash
scp archivo.deb worm@IP-del-windows:C:/Users/worm/Downloads/
```

> En Windows, OpenSSH acepta rutas con `/`.
> Si el nombre tiene espacios: envuelve toda la ruta remota en comillas → `"worm@IP:C:/Users/worm/Mis Documentos/"`.

---

### 3.3 De **Windows → Linux** (por Tailscale o LAN)

Desde PowerShell en Windows hacia una VM Linux por IP de Tailscale:

```powershell
scp C:\Users\worm\Downloads\archivo.deb root@100.x.x.x:/tmp/
```

> Importante: PowerShell admite tanto `\` como `/` en la ruta local.
> El usuario remoto (`root`) debe tener permisos sobre `/tmp/` (o la carpeta destino).

---

### 3.4 Ejemplos reales

Copiar un archivo cualquiera a una ruta remota:
```bash
scp archivo.txt usuario@IP:/ruta/destino/
```

Copiar **desde un remoto hacia local** (nota: se omitió el `destino` local, por defecto va al directorio actual):
```bash
scp wormdefender@100.117.110.35:/home/wormdefender/Documentos  .
```
> El `.` al final = “carpeta actual”. Si se omite, `scp` da error de sintaxis.

Subir un zip al servidor por Tailscale:
```bash
scp Worm_Defender-instaladores.zip wormdefender@100.117.110.35:/home/wormdefender/Documentos
```

---

### 3.5 Checklist antes de usar `scp`

- [ ] SSH activo en el destino (`sudo systemctl status ssh` en Linux).
- [ ] Puerto 22 (o el que uses) abierto / accesible (Tailscale lo soluciona sin tocar firewall).
- [ ] Usuario remoto tiene permisos de **escritura** en la ruta destino.
- [ ] Si la autenticación es por llave, pasarla con `-i`.
- [ ] Para carpetas, agregar `-r`.

---
### Alternativas_scp
## 4. Alternativas rápidas a `scp`

- **`rsync`** (Linux ↔ Linux o con WSL):
  ```bash
  rsync -avz archivo.zip usuario@IP:/ruta/destino/
  ```
  Ventaja: solo copia diferencias, retoma transferencias y es mucho más rápido para carpetas grandes.

- **SFTP interactivo**:
  ```bash
  sftp usuario@IP
  # luego: put archivo.zip   /   get archivo.zip   /   ls   /   cd
  ```

- **Tailscale + explorador de archivos**:
  Con Tailscale montada y SSH activo, se puede usar WinSCP (Windows) o el explorador de archivos (`sftp://usuario@IP`) para arrastrar archivos sin escribir comandos.

### Expresiones_Regulares
## 5. version propia Expresiones Regulares
  ```bash
  d*[A-Za-z]{2,}\d*[A-Za-z]{2,}\d*[A-Za-z]{3,}\d*\w*
  ```

### 6.Comandos_Buscar_legible
## Y algo muy útil para ver tamaños legibles:

```bash
  find . -type f -size +100M -exec ls -lh {} \;
```

### Abreviaturas_teclado
## 7. Abrevituras de teclado

| Que caracter genera           | Combinación                                                            |
|-------------------------------|------------------------------------------------------------------------|
| " | "                         | " Alt + 124 "                                                          |
| ` *** `                       | ******                                                                 |
| ` *** `                       | ******                                                                 |

---

### Revisar_Certificado_SSL/TLS_SITIO_WEB
## 8. Revisar sitio web

## certificado SSL/TLS de un sitio web: el que hace que salga el candado en https://. Se conecta a securizame.com como lo haría un navegador, descarga su certificado y te muestra lo importante. No modifica nada, solo consulta.

## Qué hace cada parte : Primera línea, conectarse y pedir el certificado:

```bash
  echo | openssl s_client -connect securizame.com:443 -servername securizame.com 2>/dev/null | \  openssl x509 -noout -issuer -dates -subject -ext subjectAltName
```


| Parte                         | Qué Hace                                                                                                                                          |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| echo |                        | Manda una entrada vacía para que la conexión se cierre sola en vez de quedarse esperando.                                                         |
| openssl s_client              | Abre una conexión TLS como si fuera un cliente (un navegador).                                                                                    |
| -connect securizame.com:443   | Servidor y puerto. El 443 es el puerto de HTTPS.                                                                                                  |
| -servername securizame.com    | Activa SNI: le dice al servidor qué dominio quieres. Hace falta porque un mismo servidor puede alojar muchos sitios, cada uno con su certificado. |
| 2>/dev/null                   | Oculta los mensajes técnicos de la conexión.                                                                                                      |
| | (al final)                  | Pasa el resultado al siguiente comando.                                                                                                           |


## Segunda Linea, leer el certificado: 

| Parte               | Qué Muestra                                                                                                                                          |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| openssl x509        | Lee e interpreta el certificado.                                                                                                                  |
| -noout              | No imprime el certificado en bruto (ese bloque largo de letras).                                                                                  |
| -issuer             | Quién lo emitió, por ejemplo Let's Encrypt, DigiCert o Sectigo.                                                                                   |
| -dates              | Activa SNI: le dice al servidor qué dominio quieres. Hace falta porque un mismo servidor puede alojar muchos sitios, cada uno con su certificado. |
| -subject            | Oculta los mensajes técnicos de la conexión.                                                                                                      |
| -ext subjectAltName | Todos los dominios que cubre, por ejemplo securizame.com y www.securizame.com.                                                                    |

## Para qué sirve
Saber si un certificado está por vencer o ya venció. Es la causa más común del error "conexión no segura".
Comprobar que el certificado cubre el dominio correcto.
Ver qué entidad lo emitió, algo útil en auditorías de seguridad o para detectar certificados sospechosos.


📜
## Licencia

Creative Commons Attribution 4.0 International (CC BY 4.0)

You are free to:
- Share
- Adapt
- Redistribute

Under the following terms:
- Attribution — You must give appropriate credit.

https://creativecommons.org/licenses/by/4.0/

---
🧠
## Conclusión
Un breve resumen de los comandos que mas se pueden y que he utilizado, realizo este readme para tener mas cerca los comandos que puedo necesitar tener a mano y recordarlos de forma rapida y sencilla.



