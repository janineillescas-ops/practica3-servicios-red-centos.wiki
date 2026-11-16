# Implementación 2 - Despliegue HTTP y personalización de la página de prueba

## 01 Arquitectura y Requisitos
* **Servicio:** Servidor web Apache (`httpd-2.4.63-18.el10.x86_64`).
* **Puerto / Protocolo:** `80 / TCP`.
* **Directorio web raíz:** `/var/www/html/`.

## 02 Despliegue y Configuración
### Instalación del servidor web
```bash
sudo dnf install -y httpd
sudo systemctl enable --now httpd
```

### Personalización del contenido y edición del código HTML
Se incorporó la imagen institucional (`logopag.png`) dentro del directorio raíz `/var/www/html/` y se modificó `/var/www/html/index.html` incluyendo explícitamente los nombres y apellidos de las estudiantes (**Janine Illescas, Jessenia Quinde**):
```bash
sudo mv /home/jessenia/Documentos/logopag.png /var/www/html/logopag.png
sudo nano /var/www/html/index.html
```

(AQUÍ ARRASTRA TUS 3 CAPTURAS DE HTTP: 1) Instalación httpd inicio, 2) Instalación httpd fin, 3) nano /var/www/html/index.html)

<img width="820" height="805" alt="WhatsApp Image 2026-11-15 at 4 57 20 PM" src="https://github.com/user-attachments/assets/7eaed6f8-fc21-4270-8b68-c162c7746232" />

## 03 Aseguramiento Seguridad SELinux/Firewall
```bash
# Apertura de puerto HTTP en Firewalld
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# Permisos de lectura y contexto SELinux adecuado
sudo chown apache:apache /var/www/html/logopag.png
sudo chmod 644 /var/www/html/logopag.png
sudo restorecon -Rv /var/www/html/
```

(AQUÍ ARRASTRA TU CAPTURA 4 DE HTTP: firewall-cmd, chmod 644 y restorecon -Rv /var/www/html/)
<img width="823" height="400" alt="WhatsApp Image 2026-11-15 at 4 44 48 PM" src="https://github.com/user-attachments/assets/34d311fc-ef81-4861-b86f-c800f30746d3" />
## 04 Pruebas de Aceptación y Troubleshooting
* **Validación web:** Acceso desde el navegador del equipo anfitrión Windows a `[http://192.168.0.125](http://192.168.0.125)`, visualizando la página personalizada con los nombres y el logotipo institucional.

(AQUÍ ARRASTRA TU CAPTURA 5 DE HTTP: Navegador web cargando la página con "Janine Illescas, Jessenia Quinde" y el logo)
<img width="917" height="917" alt="WhatsApp Image 2026-11-15 at 4 58 18 PM" src="https://github.com/user-attachments/assets/603d5e98-827e-4c20-9609-c0d04600eac5" />
| Incidente / Problema Común | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| Error `403 Forbidden` o imagen no visible en `/var/www/html/`. | Etiqueta SELinux heredada (`user_home_t`) al mover archivos desde `/home` o permisos insuficientes. | Aplicar `chmod 644` y restaurar contexto SELinux con `sudo restorecon -Rv /var/www/html/`. |

