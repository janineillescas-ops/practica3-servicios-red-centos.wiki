# Implementación 4 - Administración Remota y Control de Acceso (SSH)

## 01 Arquitectura y Requisitos
* **Servicio:** Servidor OpenSSH (`sshd`).
* **Puerto / Protocolo:** `22 / TCP`.
* **Cliente:** MobaXterm desde Windows Anfitrión hacia CentOS Stream (`192.168.0.125`) en red Bridge.

## 02 Despliegue y Configuración
```bash
sudo systemctl enable --now sshd
sudo systemctl status sshd

sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload

<img width="673" height="140" alt="WhatsApp Image 2026-11-15 at 5 09 26 PM" src="https://github.com/user-attachments/assets/632dca42-a707-487f-8e23-33077bcc75bd" />
<img width="811" height="767" alt="WhatsApp Image 2026-11-15 at 5 12 28 PM" src="https://github.com/user-attachments/assets/7300f731-3c03-494c-ae3d-6cd7d5f11b48" />
<img width="760" height="260" alt="WhatsApp Image 2026-11-15 at 5 21 44 PM" src="https://github.com/user-attachments/assets/d7fbdbce-d239-4d2b-a1c4-57249ee7fea7" />
<img width="1600" height="671" alt="WhatsApp Image 2026-11-15 at 5 24 17 PM" src="https://github.com/user-attachments/assets/207b0003-47c2-4c2c-af46-62d90448c043" />
<img width="447" height="245" alt="WhatsApp Image 2026-11-15 at 5 50 14 PM" src="https://github.com/user-attachments/assets/de900d37-bcd8-4659-889f-ff9e61434dd8" />
<img width="1423" height="536" alt="WhatsApp Image 2026-11-15 at 5 50 15 PM" src="https://github.com/user-attachments/assets/beadc583-9695-40ea-ab12-ceeeb9a3346b" />
