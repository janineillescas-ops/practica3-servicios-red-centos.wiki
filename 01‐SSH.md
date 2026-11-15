# Implementación 4 - Administración Remota y Control de Acceso (SSH)

## 01 Arquitectura y Requisitos
* **Servicio:** Servidor OpenSSH (`sshd`).
* **Puerto / Protocolo:** `22 / TCP`.
* **Cliente:** MobaXterm desde Windows Anfitrión hacia CentOS Stream (`192.168.0.125`) en red Bridge[cite: 14, 15].

## 02 Despliegue y Configuración
```bash
sudo systemctl enable --now sshd
sudo systemctl status sshd
