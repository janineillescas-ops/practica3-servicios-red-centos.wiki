# Implementación 1 - Servidor FTP con Usuario Restringido (Sin Shell)

## 01 Arquitectura y Requisitos
* **Servicio:** Servidor de almacenamiento y transferencia de archivos FTP (`vsftpd-3.0.5-13.el10.x86_64`).
* **Puerto / Protocolo:** `21 / TCP` (Control) y rango de puertos pasivos.
* **Usuario restringido:** `ftp_estudiante` con shell nulo `/sbin/nologin` para impedir acceso interactivo a la consola.
* **Cliente de conexión:** MobaXterm desde Windows Anfitrión hacia CentOS Stream (`192.168.0.125`) en red Bridge.

## 02 Despliegue y Configuración
### Instalación y configuración de vsftpd
```bash
sudo dnf install -y vsftpd
sudo systemctl enable --now vsftpd
```
Edición de `/etc/vsftpd/vsftpd.conf` para restringir usuarios locales enjaulados (*chroot*) y habilitar el entorno de transferencia:
```ini
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
allow_writeable_chroot=YES
pam_service_name=vsftpd
```

### Creación de usuario sin shell
```bash
sudo useradd -s /sbin/nologin ftp_estudiante
sudo passwd ftp_estudiante
```

(AQUÍ ARRASTRA TUS 2 CAPTURAS DE FTP EN CENTOS: 1) dnf install vsftpd, 2) nano /etc/vsftpd/vsftpd.conf)
<img width="822" height="773" alt="WhatsApp Image 2026-11-15 at 1 44 52 PM (1)" src="https://github.com/user-attachments/assets/fde32ba2-f55b-42c2-97a1-c179fbe8089d" />
<img width="817" height="697" alt="WhatsApp Image 2026-11-15 at 1 44 52 PM" src="https://github.com/user-attachments/assets/aa7dc27e-8802-4dd3-9b1e-df3e3bc53bfb" />
## 03 Aseguramiento Seguridad SELinux/Firewall
```bash
# Regla de cortafuegos para FTP
sudo firewall-cmd --permanent --add-service=ftp
sudo firewall-cmd --reload

# Política SELinux para permitir acceso de lectura/escritura en directorios locales
sudo setsebool -P ftpd_full_access on
```

(AQUÍ ARRASTRA TU CAPTURA 3 DE FTP: firewall-cmd, setsebool y useradd ftp_estudiante)
<img width="721" height="310" alt="WhatsApp Image 2026-11-15 at 1 46 56 PM" src="https://github.com/user-attachments/assets/f24155d0-d410-493e-8c77-749eacc7109e" />
## 04 Pruebas de Aceptación y Troubleshooting
### Conexión mediante MobaXterm
* **Validación de transferencia:** Se estableció sesión FTP en modo pasivo desde MobaXterm (`192.168.0.125:21`) con `ftp_estudiante`, confirmando el acceso (`227 Entering Passive Mode`) y transferencia de archivos.
* **Validación de bloqueo de consola:** Al intentar iniciar sesión por terminal con `ftp_estudiante`, el sistema denegó el acceso (`This account is currently not available`).

(AQUÍ ARRASTRA TUS 2 CAPTURAS DE MOBAXTERM FTP: 4) Configuración sesión FTP, 5) Conexión FTP exitosa en modo pasivo)
<img width="1131" height="737" alt="WhatsApp Image 2026-11-15 at 1 59 02 PM" src="https://github.com/user-attachments/assets/d21480f2-65a9-4450-998d-6db94371098e" />
<img width="880" height="865" alt="WhatsApp Image 2026-11-15 at 1 59 42 PM" src="https://github.com/user-attachments/assets/9cc91296-6331-46bc-8f00-00a217679225" />
<img width="822" height="667" alt="WhatsApp Image 2026-11-15 at 2 18 04 PM" src="https://github.com/user-attachments/assets/4a7a0879-caf1-4e6d-a8ff-c99f6cb78bd8" />
<img width="797" height="631" alt="WhatsApp Image 2026-11-15 at 2 21 54 PM" src="https://github.com/user-attachments/assets/9b9330c9-6706-41a7-a3b8-fd24a7f71951" />
| Incidente / Problema Común | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| `500 OOPS: vsftpd: refusing to run with writable root inside chroot()` | Protección de `vsftpd` ante directorios raíz enjaulados con permisos de escritura. | Incluir `allow_writeable_chroot=YES` en `/etc/vsftpd/vsftpd.conf` y reiniciar `vsftpd`. |
| Denegación al listar o subir archivos tras autenticar. | Restricción del booleano de SELinux para el demonio `ftpd_t`. | Ejecutar `sudo setsebool -P ftpd_full_access on`. |



