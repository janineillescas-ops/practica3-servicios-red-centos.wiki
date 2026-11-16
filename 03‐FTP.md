# Implementación 1 - Servidor FTP con Usuario Restringido (Sin Shell)
 
## 01 Arquitectura y Requisitos
* **Servicio:** Servidor de almacenamiento y transferencia de archivos FTP (`vsftpd-3.0.5-13.el10.x86_64`).
* **Puerto / Protocolo:** `21 / TCP` (Control) y rango de puertos pasivos.
* **Usuario restringido:** `ftp_estudiante` con shell nulo `/sbin/nologin` para impedir acceso interactivo a la consola.
* **Cliente de conexión:** MobaXterm desde Windows Anfitrión hacia CentOS Stream (`192.168.0.125`) en red Bridge.
### Requisitos
| Componente | Requisito |
| :--- | :--- |
| Servidor | CentOS Stream 10 con el paquete `vsftpd` y un usuario administrador con `sudo`. |
| Cliente | Windows con MobaXterm (sesión FTP). |
| Red | VirtualBox con adaptador en modo **Bridge**; cliente y servidor en la red `192.168.0.0`. |
| Firewall | Servicio `ftp` habilitado en `firewalld`. |
| SELinux | Política activa (`Enforcing`) con el booleano de `vsftpd` configurado. |
 
## 02 Despliegue y Configuración
### Instalación de vsftpd
```bash
sudo dnf install -y vsftpd
sudo systemctl enable --now vsftpd
sudo systemctl status vsftpd
```
**Resultado esperado:** `active (running)`.
 
*Figura 1. Paquete `vsftpd` instalado (reinstalación con `dnf reinstall`).*
 
<img width="817" height="697" alt="WhatsApp Image 2026-11-15 at 1 44 52 PM" src="https://github.com/user-attachments/assets/ec5932f8-02ad-48db-a224-b915f6c3357d" />
### Configuración de vsftpd
Edición de `/etc/vsftpd/vsftpd.conf` para restringir usuarios locales enjaulados (*chroot*) y habilitar el entorno de transferencia:
```ini
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
allow_writeable_chroot=YES
userlist_enable=YES
pam_service_name=vsftpd
```
* `anonymous_enable=NO`: desactiva el acceso anónimo.
* `local_enable=YES` y `write_enable=YES`: permiten el acceso y la escritura de los usuarios locales.
* `chroot_local_user=YES`: encierra a cada usuario dentro de su directorio personal.
* `allow_writeable_chroot=YES`: permite que ese directorio sea escribible (si no, `vsftpd` rechaza la sesión).
* `userlist_enable=YES`: activa el control de acceso mediante `/etc/vsftpd/user_list`.
```bash
sudo systemctl restart vsftpd
```
 
*Figura 2. Archivo `/etc/vsftpd/vsftpd.conf` con las directivas aplicadas.*
 
<img width="822" height="773" alt="WhatsApp Image 2026-11-15 at 1 44 52 PM (1)" src="https://github.com/user-attachments/assets/d3fbe78b-3c78-409e-8e82-4d5bb7a92c1f" />
### Creación de usuario sin shell
```bash
sudo useradd -s /sbin/nologin ftp_estudiante
sudo passwd ftp_estudiante
getent passwd ftp_estudiante
```
**Resultado esperado:** la última columna de `getent passwd` muestra `/sbin/nologin`.
 
## 03 Aseguramiento Seguridad SELinux/Firewall
### Firewall y SELinux
```bash
# Regla de cortafuegos para FTP
sudo firewall-cmd --permanent --add-service=ftp
sudo firewall-cmd --reload
 
# Política SELinux para permitir acceso de lectura/escritura en directorios locales
sudo setsebool -P ftpd_full_access on
```
 
*Figura 3. Servicio habilitado, regla de firewall, booleano de SELinux y creación del usuario.*
 
<img width="721" height="310" alt="WhatsApp Image 2026-11-15 at 1 46 56 PM" src="https://github.com/user-attachments/assets/14106278-53f1-4294-9ecf-c2131bcc15dd" />
### Verificación
```bash
sudo firewall-cmd --list-services
getenforce
getsebool ftpd_full_access
ps -eZ | grep vsftpd
```
**Resultado esperado:** la lista de servicios incluye `ftp`; `getenforce` devuelve `Enforcing`; `ftpd_full_access --> on`; y el proceso `vsftpd` corre bajo el dominio `ftpd_t`.
 
### Matriz de puertos y firewall
| Servicio | Puerto | Protocolo | Regla Firewalld | Contexto SELinux |
| :--- | :--- | :--- | :--- | :--- |
| FTP (control) | 21 | TCP | `--add-service=ftp` (permanente) | dominio `ftpd_t` |
| FTP (datos, modo activo) | 20 | TCP | incluido en el servicio `ftp` | dominio `ftpd_t` |
| FTP (datos, modo pasivo) | rango dinámico (en la prueba, puerto `11039`) | TCP | gestionado por el servicio `ftp` de `firewalld` | dominio `ftpd_t` |
 
El puerto de datos del modo pasivo se calcula con la respuesta del servidor: en `227 Entering Passive Mode (192,168,0,125,43,31)` el puerto es `43 × 256 + 31 = 11039`.
 
### Consideraciones de seguridad
* **FTP no cifra el tráfico:** usuario, contraseña y archivos viajan en texto plano. En producción se recomienda SFTP o FTPS.
* **`allow_writeable_chroot=YES`:** debilita la protección del *chroot*. Se aplicó porque el directorio personal es escribible. La alternativa más segura es dejar la raíz del *chroot* sin escritura y crear dentro un subdirectorio escribible.
* **`ftpd_full_access=on`:** concede al demonio acceso amplio a archivos. Para limitarlo, SELinux ofrece booleanos más específicos, como `ftp_home_dir`, que solo permite el acceso a los directorios personales.
* **Cuenta de servicio:** `ftp_estudiante` usa `/sbin/nologin`, por lo que solo sirve para transferir archivos y no obtiene terminal.
## 04 Pruebas de Aceptación y Troubleshooting
### Caso de prueba 1: conexión FTP en modo pasivo
Se estableció sesión FTP desde MobaXterm (`192.168.0.125:21`) con `ftp_estudiante`. El registro muestra `227 Entering Passive Mode` y el listado del directorio termina con `226 Directory send OK`, lo que confirma el acceso.
 
*Figura 4. Configuración de la sesión FTP en MobaXterm (host, usuario y puerto 21).*
 
<img width="1131" height="737" alt="WhatsApp Image 2026-11-15 at 1 59 02 PM" src="https://github.com/user-attachments/assets/6974ee73-8264-4acf-bb68-2e58b391c787" />
*Figura 5. Sesión FTP activa: modo pasivo y listado del directorio raíz del usuario.*
 
<img width="880" height="865" alt="WhatsApp Image 2026-11-15 at 1 59 42 PM" src="https://github.com/user-attachments/assets/c8b34bae-c38f-4b7e-bb31-a0ecf74af06b" />
### Caso de prueba 2: subida y descarga de archivos
Desde MobaXterm se sube un archivo de prueba al servidor y luego se descarga. En el servidor se comprueba que llegó:
```bash
ls -l /home/ftp_estudiante
```
**Resultado esperado:** el archivo subido aparece en el directorio y la descarga se completa sin errores.
 
### Caso de prueba 3: bloqueo de consola
Al intentar iniciar sesión por terminal (SSH) con `ftp_estudiante`, el sistema denegó el acceso (`This account is currently not available`). La evidencia está en la página `01-SSH`.
 
### Verificación del servicio
```bash
sudo ss -tlnp | grep :21
```
**Resultado esperado:** el proceso `vsftpd` escuchando en el puerto `21/TCP`.
 
### Plan de contingencia / Troubleshooting
| Incidente / Problema Común | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| `500 OOPS: vsftpd: refusing to run with writable root inside chroot()` | Protección de `vsftpd` ante directorios raíz enjaulados con permisos de escritura. | Incluir `allow_writeable_chroot=YES` en `/etc/vsftpd/vsftpd.conf` y reiniciar `vsftpd`. |
| Denegación al listar o subir archivos tras autenticar. | Restricción del booleano de SELinux para el demonio `ftpd_t`. | Ejecutar `sudo setsebool -P ftpd_full_access on`. Para ver el bloqueo: `sudo ausearch -m avc -ts recent`. |
| La conexión autentica pero el listado se queda colgado o expira. | El modo pasivo necesita un puerto de datos que el firewall no deja pasar. | Confirmar que `ftp` está en `firewall-cmd --list-services` y recargar el firewall. Si se fija un rango pasivo con `pasv_min_port` y `pasv_max_port`, abrir ese rango en `firewalld`. |
| `530 Login incorrect` al conectar. | Contraseña incorrecta o usuario listado en `/etc/vsftpd/ftpusers` o `/etc/vsftpd/user_list`. | Verificar la contraseña con `passwd` y revisar que el usuario no esté en esas listas de denegación. |
 