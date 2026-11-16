# Implementación 4 - Administración Remota y Control de Acceso (SSH)
 
## 01 Arquitectura y Requisitos
* **Servicio:** Servidor OpenSSH (`sshd`, paquete `openssh-server`).
* **Puerto / Protocolo:** `22 / TCP`.
* **Cliente:** MobaXterm desde Windows Anfitrión hacia CentOS Stream (`192.168.0.125`) en red Bridge.
### Requisitos
| Componente | Requisito |
| :--- | :--- |
| Servidor | CentOS Stream 10 con `openssh-server` instalado y un usuario administrador con `sudo`. |
| Cliente | Windows con MobaXterm (sesión SSH). |
| Red | VirtualBox con adaptador en modo **Bridge**; cliente y servidor en la red `192.168.0.0`. |
| Firewall | Servicio `ssh` (puerto `22/TCP`) habilitado en `firewalld`. |
 
## 02 Despliegue y Configuración
```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
sudo systemctl status sshd
```
**Resultado esperado:** `active (running)`.
 
## 03 Aseguramiento Seguridad SELinux/Firewall
### Firewall
```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
 
# Verificación
sudo firewall-cmd --list-services
```
**Resultado esperado:** la lista incluye `ssh`.
 
### SELinux
SELinux debe estar activo y el puerto `22/TCP` debe estar etiquetado como puerto SSH. Se verifica con:
```bash
getenforce
ps -eZ | grep sshd
sudo semanage port -l | grep ssh
```
**Resultado esperado:** `Enforcing`, el proceso `sshd` bajo el dominio `sshd_t`, y el puerto `22` TCP con el tipo `ssh_port_t`. No se requieren cambios mientras se use el puerto estándar.
 
### Endurecimiento de `sshd`
Se editó `/etc/ssh/sshd_config` para reducir el riesgo ante ataques de fuerza bruta:
```ini
PermitRootLogin no
MaxAuthTries 3
DenyUsers ftp_estudiante
```
* `PermitRootLogin no`: impide el acceso directo del usuario `root` por SSH.
* `MaxAuthTries 3`: limita los intentos de autenticación por conexión.
* `DenyUsers ftp_estudiante`: refuerza que la cuenta de FTP no pueda entrar por SSH.
Antes de reiniciar se valida la sintaxis, y se mantiene abierta una sesión SSH de respaldo para no perder el acceso por un error de configuración:
```bash
sudo sshd -t
sudo systemctl restart sshd
```
 
### Control de acceso por cuenta
Las cuentas destinadas exclusivamente a FTP (`ftp_estudiante`) utilizan `/sbin/nologin`, bloqueando cualquier inicio de sesión interactivo por SSH. Se verifica con:
```bash
getent passwd ftp_estudiante
```
**Resultado esperado:** la última columna muestra `/sbin/nologin`.
 
### Matriz de puertos y firewall
| Servicio | Puerto | Protocolo | Regla Firewalld | Contexto SELinux |
| :--- | :--- | :--- | :--- | :--- |
| SSH (`sshd`) | 22 | TCP | `--add-service=ssh` (permanente) | `ssh_port_t` / dominio `sshd_t` |
 
## 04 Pruebas de Aceptación y Troubleshooting
### Caso de prueba 1: acceso con cuenta de servicio (debe fallar)
Intento de acceso por SSH desde MobaXterm con `ftp_estudiante` hacia `192.168.0.125:22`, resultando en rechazo inmediato (`This account is currently not available`). La sesión se cierra porque el shell asignado es `/sbin/nologin`.
 
*Figura 1. Sesión SSH configurada hacia 192.168.0.125, puerto 22, con el usuario `ftp_estudiante`.*
 
<img width="1077" height="703" alt="WhatsApp Image 2026-11-15 at 2 05 15 PM" src="https://github.com/user-attachments/assets/c6649753-f9cc-4e52-8c2b-561030c9ad16" />
*Figura 2. Rechazo del login SSH para `ftp_estudiante` por tener shell `/sbin/nologin`.*
 
<img width="833" height="578" alt="WhatsApp Image 2026-11-15 at 2 06 29 PM" src="https://github.com/user-attachments/assets/a87b73fc-4fb5-4e24-bfb2-b36ebeff1c29" />
**Resultado:** prueba exitosa. La cuenta de servicio no obtiene acceso a la terminal.
 
### Caso de prueba 2: acceso con usuario administrador (debe funcionar)
Desde MobaXterm se abre una sesión SSH hacia `192.168.0.125:22` con el usuario administrador y se ejecuta:
```bash
whoami
hostname
```
**Resultado esperado:** la sesión abre y los comandos muestran el usuario administrador y el nombre del servidor.
 
### Verificación del puerto en el servidor
```bash
sudo ss -tlnp | grep :22
```
**Resultado esperado:** el proceso `sshd` escuchando en el puerto `22/TCP`.
 
### Plan de contingencia / Troubleshooting
| Incidente / Problema Común | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| Sin conectividad SSH entre Windows y la VM CentOS. | Adaptador de red en VirtualBox configurado como NAT en vez de Puente (Bridge) o puerto 22 cerrado. | Configurar red en modo **Bridge** en VirtualBox y permitir `--add-service=ssh` en `firewalld`. |
| `Permission denied` o `This account is currently not available` al iniciar sesión. | Contraseña incorrecta, `PermitRootLogin no` al intentar entrar como `root`, o cuenta con shell `/sbin/nologin`. | Entrar con el usuario administrador y revisar el shell con `getent passwd <usuario>`. Si la cuenta debe tener terminal, cambiarlo con `usermod -s /bin/bash <usuario>`. |
| Tras cambiar el puerto de SSH, la conexión falla aunque `sshd` esté activo. | SELinux solo permite a `sshd` usar puertos etiquetados como `ssh_port_t`, y el firewall no tiene abierto el nuevo puerto. | Etiquetar el puerto con `semanage port -a -t ssh_port_t -p tcp <puerto>` y abrirlo en `firewalld`. |