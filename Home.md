# Runbook Técnico: Despliegue y Aseguramiento de Servicios en Red (CentOS Stream)

**Institución:** Universidad de Cuenca — UCuenca Tec[cite: 15]  
**Asignatura:** Sistemas Operativos I — Linux (NRC 4292 — TICS-00087)[cite: 15]  
**Docente:** Ing. Jonnathan F. Nivicela A.[cite: 15]  
**Integrantes:** Jessenia Quinde, Janine Illescas  
**Servidor:** CentOS Stream 10 (`192.168.0.125` — Adaptador Bridge en VirtualBox)

---

## Diagrama de Arquitectura y Topología

```text
+-----------------------------------+          Red Local (Bridge)          +----------------------------------------+
|       EQUIPO ANFITRIÓN            |           192.168.0.0/24             |         SERVIDOR VIRTUALIZADO          |
|         Windows 10/11             | <----------------------------------> |      CentOS Stream 10 (VirtualBox)     |
|                                   |                                      |          IP: 192.168.0.125             |
| - Cliente SSH/FTP: MobaXterm      |  --- TCP 22 (SSH Admin) ---------->  | - sshd (Administración remota)         |
| - Cliente NTP: w32time (CMD)      |  --- UDP 123 (Sync Horaria) ------>  | - chronyd (Servidor Stratum 10)        |
| - Cliente FTP: MobaXterm Pasivo   |  --- TCP 21 + Pasivo (Archivos) -->  | - vsftpd (Jaula chroot + /sbin/nologin)|
| - Cliente Web: Navegador          |  --- TCP 80 (HTTP Web) ----------->  | - httpd (Apache + SELinux content_t)   |
+-----------------------------------+                                      +----------------------------------------+