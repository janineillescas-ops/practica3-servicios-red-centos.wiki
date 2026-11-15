# Implementación 3 - Sincronización Horaria (NTP) entre Host Windows y CentOS

## 01 Arquitectura y Requisitos
* **Servicio:** Servidor de tiempo NTP (`chronyd` / `chrony-4.9-1.el10.x86_64`).
* **Puerto / Protocolo:** `123 / UDP`.
* **Topología:** Servidor CentOS Stream (`192.168.0.125`) en red Bridge sincronizando el reloj del equipo anfitrión Windows.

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
```bash
sudo systemctl restart chronyd
```

(AQUÍ ARRASTRA TUS 3 CAPTURAS DE CENTOS NTP: 1) dnf install chrony, 2) nano /etc/chrony.conf, 3) systemctl restart chronyd e ip a)
<img width="813" height="520" alt="WhatsApp Image 2026-11-15 at 5 08 32 PM" src="https://github.com/user-attachments/assets/49f4f06f-14c3-4485-82ff-7693fb966aa2" />
<img width="673" height="140" alt="WhatsApp Image 2026-11-15 at 5 09 26 PM" src="https://github.com/user-attachments/assets/9aa2b022-8b98-4118-b6b9-efdea9a41f52" />
<img width="811" height="767" alt="WhatsApp Image 2026-11-15 at 5 12 28 PM" src="https://github.com/user-attachments/assets/d79fc805-69b5-4dc7-8aaf-08b55cce21c5" />
## 03 Aseguramiento Seguridad SELinux/Firewall
```bash
# Permitir consultas NTP (UDP 123) en Firewalld
sudo firewall-cmd --permanent --add-service=ntp
sudo firewall-cmd --reload
```

## 04 Pruebas de Aceptación y Troubleshooting
### Desconfiguración intencional y validación de sincronización
1. En Windows se desactivó la hora automática y se alteró manualmente la fecha/hora (`14:03` — `12 de agosto de 2026`).
2. Desde CMD como Administrador en Windows se sincronizó contra `192.168.0.125`:
```cmd
sc config w32time start= auto
net start w32time
w32tm /config /manualpeerlist:"192.168.0.125" /syncfromflags:manual /reliable:yes /update
w32tm /resync /force
w32tm /query /status
```
3. Se verificó `Origen: 192.168.0.125` y la corrección automática del reloj de Windows (`17:19` — `15/11/2026`).

(AQUÍ ARRASTRA TUS 3 CAPTURAS DE WINDOWS NTP: 4) Fecha y hora alterada 14:03, 5) Ventana Ejecutar cmd, 6) CMD con w32tm /query /status y reloj corregido)
<img width="1600" height="671" alt="WhatsApp Image 2026-11-15 at 5 24 17 PM" src="https://github.com/user-attachments/assets/095851a1-a39a-478c-9ef7-64490aa1ac2e" />
<img width="447" height="245" alt="WhatsApp Image 2026-11-15 at 5 50 14 PM" src="https://github.com/user-attachments/assets/28b0e5f7-871f-4f40-ab11-6f609d2b2efe" />
<img width="1423" height="536" alt="WhatsApp Image 2026-11-15 at 5 50 15 PM" src="https://github.com/user-attachments/assets/5d09d681-3649-4e33-80f0-2884f81ea9a1" />

| Incidente / Problema Común | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| `Error de sistema 1058` al iniciar `w32time` en Windows. | El servicio Hora de Windows deshabilitado en el sistema anfitrión. | Ejecutar `sc config w32time start= auto` y luego `net start w32time`. |
| Windows indica que no tiene información de hora disponible. | Puerto `123/UDP` bloqueado en CentOS o falta de directiva `allow` en `/etc/chrony.conf`. | Configurar `allow 192.168.0.0/16`, reiniciar `chronyd` y abrir `--add-service=ntp`. |

