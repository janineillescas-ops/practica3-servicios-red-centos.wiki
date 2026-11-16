# Implementación 3 - Sincronización Horaria (NTP) entre Host Windows y CentOS
 
## 01 Arquitectura y Requisitos
* **Servicio:** Servidor de tiempo NTP (`chronyd` / `chrony-4.9-1.el10.x86_64`).
* **Puerto / Protocolo:** `123 / UDP`.
* **Topología:** Servidor CentOS Stream (`192.168.0.125`) en red Bridge sincronizando el reloj del equipo anfitrión Windows.
### Requisitos
| Componente | Requisito |
| :--- | :--- |
| Servidor | CentOS Stream 10 con el paquete `chrony` instalado y acceso `root`/`sudo`. |
| Cliente | Equipo anfitrión Windows con el servicio Hora de Windows (`w32time`) y CMD como Administrador. |
| Red | VirtualBox con adaptador en modo **Bridge**; servidor y cliente en la red `192.168.0.0`. |
| Firewall | Puerto `123/UDP` habilitado en `firewalld` (servicio `ntp`). |
 
> **Nota sobre herramientas:** la guía de laboratorio cita `ntpq -p`. En CentOS Stream 10 el servicio es `chronyd`, por lo que su equivalente de verificación es `chronyc` (`chronyc sources`, `chronyc tracking`, `chronyc clients`).
 
## 02 Despliegue y Configuración
### Configuración del servidor NTP en CentOS
```bash
sudo dnf install -y chrony
sudo systemctl enable --now chronyd
```
En `/etc/chrony.conf` se habilitaron las consultas desde la red local y el estrato local:
```ini
allow 192.168.0.0/16
local stratum 10
```
* `allow`: autoriza a los equipos de la red indicada a consultar la hora a este servidor.
* `local stratum 10`: permite que el servidor siga entregando hora aunque no tenga una fuente externa disponible.
```bash
sudo systemctl restart chronyd
```
 
*Figura 1. Instalación del paquete `chrony`.*
 
<img width="813" height="520" alt="WhatsApp Image 2026-11-15 at 5 08 32 PM" src="https://github.com/user-attachments/assets/49f4f06f-14c3-4485-82ff-7693fb966aa2" />
*Figura 2. Habilitación de `chronyd`, regla de firewall y fecha del servidor.*
 
<img width="673" height="140" alt="WhatsApp Image 2026-11-15 at 5 09 26 PM" src="https://github.com/user-attachments/assets/9aa2b022-8b98-4118-b6b9-efdea9a41f52" />
*Figura 3. Archivo `/etc/chrony.conf` con las directivas `allow` y `local stratum`.*
 
<img width="811" height="767" alt="WhatsApp Image 2026-11-15 at 5 12 28 PM" src="https://github.com/user-attachments/assets/d79fc805-69b5-4dc7-8aaf-08b55cce21c5" />
Verificación del servicio:
```bash
systemctl status chronyd
```
**Resultado esperado:** `active (running)`.
 
<!-- PENDIENTE: captura de systemctl status chronyd -->
 
## 03 Aseguramiento Seguridad SELinux/Firewall
### Firewall
```bash
# Permitir consultas NTP (UDP 123) en Firewalld
sudo firewall-cmd --permanent --add-service=ntp
sudo firewall-cmd --reload
 
# Verificación
sudo firewall-cmd --list-services
```
**Resultado esperado:** la lista incluye `ntp`.
 
<!-- PENDIENTE: captura de firewall-cmd --list-services -->
 
### SELinux
`chronyd` se ejecuta confinado por la política por defecto de SELinux y el puerto `123/UDP` ya está etiquetado como puerto NTP, por lo que **no se requieren cambios** en SELinux. Se verifica con:
```bash
getenforce
ps -eZ | grep chronyd
sudo semanage port -l | grep ntp
```
**Resultado esperado:** `Enforcing`, el proceso `chronyd` bajo el dominio `chronyd_t`, y el puerto `123` UDP con el tipo `ntp_port_t`.
 
<!-- PENDIENTE: captura de getenforce, ps -eZ y semanage -->
 
### Matriz de puertos y firewall
| Servicio | Puerto | Protocolo | Regla Firewalld | Contexto SELinux |
| :--- | :--- | :--- | :--- | :--- |
| NTP (`chronyd`) | 123 | UDP | `--add-service=ntp` (permanente) | `ntp_port_t` / dominio `chronyd_t` |
 
## 04 Pruebas de Aceptación y Troubleshooting
### Desconfiguración intencional y validación de sincronización
1. En Windows se desactivó la hora automática y se alteró manualmente la fecha/hora (`14:03` — `12 de agosto de 2026`).
*Figura 4. Hora automática desactivada y fecha alterada manualmente en Windows.*
 
<img width="1423" height="536" alt="WhatsApp Image 2026-11-15 at 5 50 15 PM" src="https://github.com/user-attachments/assets/5d09d681-3649-4e33-80f0-2884f81ea9a1" />
2. Desde CMD como Administrador en Windows se sincronizó contra `192.168.0.125`:
*Figura 5. Apertura de CMD desde Ejecutar.*
 
<img width="447" height="245" alt="WhatsApp Image 2026-11-15 at 5 50 14 PM" src="https://github.com/user-attachments/assets/28b0e5f7-871f-4f40-ab11-6f609d2b2efe" />
```cmd
sc config w32time start= auto
net start w32time
w32tm /config /manualpeerlist:"192.168.0.125" /syncfromflags:manual /reliable:yes /update
w32tm /resync /force
w32tm /query /status
```
3. Se verificó `Origen: 192.168.0.125` y la corrección automática del reloj de Windows (`17:19` — `15/11/2026`).
*Figura 6. Resultado de `w32tm /query /status`: origen `192.168.0.125` y sincronización correcta.*
 
<img width="1600" height="671" alt="WhatsApp Image 2026-11-15 at 5 24 17 PM" src="https://github.com/user-attachments/assets/095851a1-a39a-478c-9ef7-64490aa1ac2e" />
**Resultado:** la prueba es **exitosa**. El reloj de Windows pasó de una fecha alterada a la hora real, tomando como fuente al servidor CentOS.
 
### Verificación en el servidor CentOS
```bash
chronyc tracking
chronyc sources
chronyc clients
sudo ss -ulnp | grep 123
```
| Comando | Resultado esperado |
| :--- | :--- |
| `chronyc tracking` | Muestra el estrato (`Stratum`) y el desfase actual del servidor. |
| `chronyc sources` | Lista las fuentes de tiempo que usa el servidor. |
| `chronyc clients` | Muestra la IP del equipo Windows que consultó al servidor. |
| `ss -ulnp \| grep 123` | El proceso `chronyd` escuchando en el puerto `123/UDP`. |
 
<!-- PENDIENTE: captura de chronyc tracking/sources/clients y ss -ulnp -->
 
### Plan de contingencia / Troubleshooting
| Incidente / Problema Común | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| `Error de sistema 1058` al iniciar `w32time` en Windows. | El servicio Hora de Windows deshabilitado en el sistema anfitrión. | Ejecutar `sc config w32time start= auto` y luego `net start w32time`. |
| Windows indica que no tiene información de hora disponible. | Puerto `123/UDP` bloqueado en CentOS o falta de directiva `allow` en `/etc/chrony.conf`. | Configurar `allow 192.168.0.0/16`, reiniciar `chronyd` y abrir `--add-service=ntp`. |
| Los navegadores rechazan certificados SSL/TLS o fallan las sesiones. | Desfase de hora entre cliente y servidor: el certificado parece no vigente o ya vencido. | Verificar con `chronyc tracking`, forzar la corrección con `w32tm /resync /force` en Windows y confirmar la zona horaria. |
| `chronyc sources` no muestra fuentes o `chronyd` aparece detenido. | Servicio `chronyd` inactivo o sin conectividad hacia la fuente configurada. | Revisar con `systemctl status chronyd`, iniciar con `systemctl enable --now chronyd` y comprobar la red. |
 