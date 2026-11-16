# Runbook Técnico: Práctica 3 — La Línea de Comando para Levantar Servicios en Red (CentOS Stream)
 
**Institución:** Universidad de Cuenca — UCuenca Tec  
**Asignatura:** Sistemas Operativos I — Linux (NRC 4292 — TICS-00087)  
**Docente:** Ing. Jonnathan F. Nivicela A.  
**Integrantes:** Jessenia Quinde, Janine Illescas  
**Entorno:** CentOS Stream 10 (`192.168.0.125` — Adaptador Bridge en Oracle VM VirtualBox)
 
---
 
## Objetivo
Documentar el despliegue, el aseguramiento (Firewalld y SELinux) y la validación de cuatro servicios de red sobre CentOS Stream: FTP, HTTP, NTP y SSH, junto con su plan de contingencia.
 
## Índice de servicios
| Implementación | Servicio | Puerto | Página |
| :--- | :--- | :--- | :--- |
| 1 | FTP (`vsftpd`) con usuario sin shell | 21/TCP + pasivo | [03-FTP](https://github.com/janineillescas-ops/practica3-servicios-red-centos/wiki/03%E2%80%90FTP) |
| 2 | HTTP (`httpd`) con página personalizada | 80/TCP | [04-HTTP](https://github.com/janineillescas-ops/practica3-servicios-red-centos/wiki/04%E2%80%90HTTP) |
| 3 | NTP (`chronyd`) con Windows como cliente | 123/UDP | [02-NTP](https://github.com/janineillescas-ops/practica3-servicios-red-centos/wiki/02%E2%80%90NTP) |
| 4 | SSH (`sshd`) y control de acceso | 22/TCP | [01-SSH](https://github.com/janineillescas-ops/practica3-servicios-red-centos/wiki/01%E2%80%90SSH) |
 
---
 
## Diagrama de Arquitectura y Topología
 
```text
+-----------------------------------+                                     +--------------------------------------------------+
|          EQUIPO ANFITRIÓN         |          Red Local (Bridge)         |              SERVIDOR VIRTUALIZADO               |
|           Windows 10/11           |            192.168.0.0/24           |          CentOS Stream 10 (VirtualBox)           |
|                                   |   <------------------------------>  |                IP: 192.168.0.125                 |
| - Cliente FTP: MobaXterm Pasivo   | -- TCP 21 + Pasivo (Archivos) -->   | - vsftpd (Jaula chroot + /sbin/nologin)          |
| - Cliente Web: Navegador          | -- TCP 80 (HTTP Web) ---------->    | - httpd (Apache + SELinux httpd_sys_content_t)   |
| - Cliente NTP: w32time (CMD)      | -- UDP 123 (Sync Horaria) ------>   | - chronyd (Servidor local Stratum 10)            |
| - Cliente SSH: MobaXterm Admin    | -- TCP 22 (SSH Admin) --------->    | - sshd (Administración remota)                   |
+-----------------------------------+                                     +--------------------------------------------------+
```
 
## Matriz de Puertos y Firewall (Firewalld / SELinux)
| Servicio | Puerto | Protocolo | Regla Firewalld | SELinux |
| :--- | :--- | :--- | :--- | :--- |
| SSH | 22 | TCP | `--add-service=ssh` | Puerto `ssh_port_t`; dominio `sshd_t` (sin cambios) |
| NTP | 123 | UDP | `--add-service=ntp` | Puerto `ntp_port_t`; dominio `chronyd_t` (sin cambios) |
| FTP (control) | 21 | TCP | `--add-service=ftp` | Dominio `ftpd_t`; booleano `ftpd_full_access` activado |
| FTP (datos, modo activo) | 20 | TCP | incluido en el servicio `ftp` | Dominio `ftpd_t` |
| FTP (datos, modo pasivo) | rango dinámico | TCP | gestionado por el servicio `ftp` | Dominio `ftpd_t` |
| HTTP | 80 | TCP | `--add-service=http` | Contenido con etiqueta `httpd_sys_content_t` (`restorecon`) |
| HTTPS | 443 | TCP | No habilitado | No aplica: no se configuró HTTPS en esta práctica |
 
El detalle de configuración, pruebas y troubleshooting de cada servicio está en su página correspondiente.
 