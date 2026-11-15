# Runbook Técnico: Práctica 3 — La Línea de Comando para Levantar Servicios en Red (CentOS Stream)

**Institución:** Universidad de Cuenca — UCuenca Tec  
**Asignatura:** Sistemas Operativos I — Linux (NRC 4292 — TICS-00087)  
**Docente:** Ing. Jonnathan F. Nivicela A.  
**Integrantes:** Jessenia Quinde, Janine Illescas  
**Entorno:** CentOS Stream 10 (`192.168.0.125` — Adaptador Bridge en Oracle VM VirtualBox)  

---

## 5.1. Diagrama de Arquitectura y Topología

```text
+-----------------------------------+          Red Local (Bridge)          +----------------------------------------+
|       EQUIPO ANFITRIÓN            |           192.168.0.0/24             |         SERVIDOR VIRTUALIZADO          |
|         Windows 10/11             | <----------------------------------> |      CentOS Stream 10 (VirtualBox)     |
|                                   |                                      |          IP: 192.168.0.125             |
| - Cliente FTP: MobaXterm Pasivo   |  --- TCP 21 + Pasivo (Archivos) -->  | - vsftpd (Jaula chroot + /sbin/nologin)|
| - Cliente Web: Navegador          |  --- TCP 80 (HTTP Web) ----------->  | - httpd (Apache + SELinux content_t)   |
| - Cliente NTP: w32time (CMD)      |  --- UDP 123 (Sync Horaria) ------>  | - chronyd (Servidor Stratum 10)        |
| - Cliente SSH: MobaXterm Admin    |  --- TCP 22 (SSH Admin) ---------->  | - sshd (Administración remota)         |
+-----------------------------------+                                      +----------------------------------------+