
<img width="833" height="578" alt="WhatsApp Image 2026-11-15 at 2 06 29 PM" src="https://github.com/user-attachments/assets/a87b73fc-4fb5-4e24-bfb2-b36ebeff1c29" />
<img width="1077" height="703" alt="WhatsApp Image 2026-11-15 at 2 05 15 PM" src="https://github.com/user-attachments/assets/c6649753-f9cc-4e52-8c2b-561030c9ad16" />
# Implementación 4 - Administración Remota y Control de Acceso (SSH)

## 01 Arquitectura y Requisitos
* **Servicio:** Servidor OpenSSH (`sshd`).
* **Puerto / Protocolo:** `22 / TCP`.
* **Cliente:** MobaXterm desde Windows Anfitrión hacia CentOS Stream (`192.168.0.125`) en red Bridge.

## 02 Despliegue y Configuración
```bash
sudo systemctl enable --now sshd
sudo systemctl status sshd
```

## 03 Aseguramiento Seguridad SELinux/Firewall
```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```
* **Control de acceso por cuenta:** Las cuentas destinadas exclusivamente a FTP (`ftp_estudiante`) utilizan `/sbin/nologin`, bloqueando cualquier inicio de sesión interactivo por SSH.

## 04 Pruebas de Aceptación y Troubleshooting
* **Caso de Prueba (QA):** Intento de acceso por SSH desde MobaXterm con `ftp_estudiante` hacia `192.168.0.125:22`, resultando en rechazo inmediato (`This account is currently not available`).

<img width="833" height="578" alt="WhatsApp Image 2026-11-15 at 2 06 29 PM" src="https://github.com/user-attachments/assets/a87b73fc-4fb5-4e24-bfb2-b36ebeff1c29" />
<img width="1077" height="703" alt="WhatsApp Image 2026-11-15 at 2 05 15 PM" src="https://github.com/user-attachments/assets/c6649753-f9cc-4e52-8c2b-561030c9ad16" />
(AQUÍ ARRASTRA TUS 2 CAPTURAS DE SSH)

| Incidente / Problema Común | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| Sin conectividad SSH entre Windows y la VM CentOS. | Adaptador de red en VirtualBox configurado como NAT en vez de Puente (Bridge) o puerto 22 cerrado. | Configurar red en modo **Bridge** en VirtualBox y permitir `--add-service=ssh` en `firewalld`. |