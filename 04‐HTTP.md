# Implementación 2 - Despliegue HTTP y personalización de la página de prueba
 
## 01 Arquitectura y Requisitos
* **Servicio:** Servidor web Apache (`httpd-2.4.63-18.el10.x86_64`).
* **Puerto / Protocolo:** `80 / TCP`.
* **Directorio web raíz:** `/var/www/html/`.
* **Cliente:** Navegador web del equipo anfitrión Windows hacia CentOS Stream (`192.168.0.125`) en red Bridge.
### Requisitos
| Componente | Requisito |
| :--- | :--- |
| Servidor | CentOS Stream 10 con el paquete `httpd` y un usuario administrador con `sudo`. |
| Cliente | Navegador web en Windows. |
| Red | VirtualBox con adaptador en modo **Bridge**; cliente y servidor en la red `192.168.0.0`. |
| Firewall | Servicio `http` habilitado en `firewalld`. |
| SELinux | Política activa (`Enforcing`) y contenido web con la etiqueta `httpd_sys_content_t`. |
| Contenido | Imagen institucional `logopag.png` y los nombres de las estudiantes para la página personalizada. |
 
## 02 Despliegue y Configuración
### Instalación del servidor web
```bash
sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo systemctl status httpd
```
**Resultado esperado:** `active (running)`.
 
*Figura 1. Instalación de `httpd` y sus dependencias.*
 
<img width="822" height="667" alt="WhatsApp Image 2026-11-15 at 2 18 04 PM" src="https://github.com/user-attachments/assets/3521d57a-0387-4c25-a4b5-1dfdbe97deb3" />
### Personalización del contenido y edición del código HTML
Se incorporó la imagen institucional (`logopag.png`) dentro del directorio raíz `/var/www/html/` y se modificó `/var/www/html/index.html` incluyendo explícitamente los nombres y apellidos de las estudiantes (**Janine Illescas, Jessenia Quinde**):
```bash
sudo mv /home/jessenia/Documentos/logopag.png /var/www/html/logopag.png
sudo nano /var/www/html/index.html
```
En el HTML se hicieron dos cambios: el título `<h1>` muestra los nombres de las estudiantes, y la barra superior carga la imagen con `<img src="logopag.png" ...>`.
 
*Figura 2. Edición de `/var/www/html/index.html` con `nano`.*
 
<img width="820" height="805" alt="WhatsApp Image 2026-11-15 at 4 57 20 PM" src="https://github.com/user-attachments/assets/7eaed6f8-fc21-4270-8b68-c162c7746232" />
## 03 Aseguramiento Seguridad SELinux/Firewall
### Firewall, permisos y contexto SELinux
```bash
# Apertura de puerto HTTP en Firewalld
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
 
# Permisos de lectura y contexto SELinux adecuado
sudo chown apache:apache /var/www/html/logopag.png
sudo chmod 644 /var/www/html/logopag.png
sudo restorecon -Rv /var/www/html/
```
Al mover la imagen desde `/home`, el archivo conservó la etiqueta `user_home_t`. El comando `restorecon` la cambió a `httpd_sys_content_t`, que es la que Apache puede leer (se ve en la captura).
 
*Figura 3. Regla de firewall, permisos y reetiquetado SELinux de `logopag.png`.*
 
<img width="823" height="400" alt="WhatsApp Image 2026-11-15 at 4 44 48 PM" src="https://github.com/user-attachments/assets/34d311fc-ef81-4861-b86f-c800f30746d3" />
### Verificación
```bash
sudo firewall-cmd --list-services
getenforce
ps -eZ | grep httpd
ls -lZ /var/www/html/
```
**Resultado esperado:** la lista de servicios incluye `http`; `getenforce` devuelve `Enforcing`; el proceso `httpd` corre bajo el dominio `httpd_t`; y los archivos de `/var/www/html/` muestran permisos `-rw-r--r--` (644) y la etiqueta `httpd_sys_content_t`. Si algún archivo no cumple, se corrige con `chmod 644` y `restorecon -Rv /var/www/html/`.
 
### Matriz de puertos y firewall
| Servicio | Puerto | Protocolo | Regla Firewalld | Contexto SELinux |
| :--- | :--- | :--- | :--- | :--- |
| HTTP (`httpd`) | 80 | TCP | `--add-service=http` (permanente) | dominio `httpd_t`; contenido `httpd_sys_content_t` |
| HTTPS | 443 | TCP | No habilitado | No aplica: en esta práctica no se configuró HTTPS |
 
> **Nota de seguridad:** HTTP no cifra el tráfico. En producción se habilitaría HTTPS (puerto 443) con un certificado válido.
 
## 04 Pruebas de Aceptación y Troubleshooting
### Caso de prueba 1: acceso desde el navegador
Acceso desde el navegador del equipo anfitrión Windows a http://192.168.0.125, visualizando la página personalizada con los nombres y el logotipo institucional.
 
*Figura 4. Página personalizada vista desde el navegador de Windows.*
 
<img width="917" height="917" alt="WhatsApp Image 2026-11-15 at 4 58 18 PM" src="https://github.com/user-attachments/assets/603d5e98-827e-4c20-9609-c0d04600eac5" />
**Resultado:** prueba exitosa. El servidor responde y muestra la página personalizada con la imagen.
 
### Caso de prueba 2: códigos de estado HTTP con `curl`
```bash
curl -I http://192.168.0.125
curl -I http://192.168.0.125/logopag.png
```
**Resultado esperado:** ambas respuestas devuelven `HTTP/1.1 200 OK`. La segunda indica `Content-Type: image/png`.
 
### Verificación del puerto
```bash
sudo ss -tlnp | grep :80
```
**Resultado esperado:** el proceso `httpd` escuchando en el puerto `80/TCP`.
 
### Plan de contingencia / Troubleshooting
| Incidente / Problema Común | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| Error `403 Forbidden` o imagen no visible en `/var/www/html/`. | Etiqueta SELinux heredada (`user_home_t`) al mover archivos desde `/home` o permisos insuficientes. | Aplicar `chmod 644` y restaurar contexto SELinux con `sudo restorecon -Rv /var/www/html/`. |
| El sitio no carga desde Windows (tiempo de espera agotado). | Servicio `http` sin abrir en `firewalld`, `httpd` detenido o la VM no está en modo Bridge. | Ejecutar `sudo firewall-cmd --permanent --add-service=http` y `--reload`, comprobar `systemctl status httpd` y revisar el adaptador de red de VirtualBox. |
| El servicio FTP no puede escribir en el directorio web. | SELinux no permite que el demonio `ftpd_t` escriba en archivos con etiqueta `httpd_sys_content_t`. | Revisar el bloqueo con `sudo ausearch -m avc -ts recent` y habilitar el booleano `sudo setsebool -P ftpd_full_access on`, como en la página `03-FTP`. |