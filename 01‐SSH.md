# Implementación 4 - Administración Remota y Control de Acceso (SSH)

## 01 Arquitectura y Requisitos
* **Servicio:** Servidor OpenSSH (`sshd`).
* **Puerto / Protocolo:** `22 / TCP`.
* **Cliente:** MobaXterm desde Windows Anfitrión hacia CentOS Stream (`192.168.0.125`) en red Bridge.

## 02 Despliegue y Configuración
```bash
sudo systemctl enable --now sshd
sudo systemctl status sshd
<img width="673" height="140" alt="WhatsApp Image 2026-11-15 at 5 09 26 PM" src="https://github.com/user-attachments/assets/14633462-44e1-4da4-9220-29dcc557d20b" />
<img width="811" height="767" alt="WhatsApp Image 2026-11-15 at 5 12 28 PM" src="https://github.com/user-attachments/assets/d9c2fdea-5508-4751-bb0c-daa93412a8eb" />
<img width="760" height="260" alt="WhatsApp Image 2026-11-15 at 5 21 44 PM" src="https://github.com/user-attachments/assets/d12e846d-df32-4480-ab57-72e11c308a5d" />
<img width="1600" height="671" alt="WhatsApp Image 2026-11-15 at 5 24 17 PM" src="https://github.com/user-attachments/assets/c7bffb1d-d403-43a6-ba40-340f289ec003" />
<img width="447" height="245" alt="WhatsApp Image 2026-11-15 at 5 50 14 PM" src="https://github.com/user-attachments/assets/69c4669e-4e2e-4481-bfa8-6a820cfda44f" />
<img width="1423" height="536" alt="WhatsApp Image 2026-11-15 at 5 50 15 PM" src="https://github.com/user-attachments/assets/96f1bbaf-28c1-4575-9827-ae049db24540" />
