<html>
<body>
<!--StartFragment--><html><head></head><body><h2 dir="ltr" data-path-to-node="7" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Matriz de Puertos, Firewalld y SELinux</h2>
Servicio | Demonio | Puerto / Protocolo | Regla Firewalld | Políticas SELinux y Endurecimiento
-- | -- | -- | -- | --
FTP | vsftpd | 21 / TCP + Pasivos | --add-service=ftp | Usuario ftp_estudiante con /sbin/nologin, chroot_local_user=YES y setsebool -P ftpd_full_access on.
HTTP | httpd | 80 / TCP | --add-service=http | Propietario apache:apache, permisos 644 y contexto httpd_sys_content_t (restorecon).
NTP | chronyd | 123 / UDP | --add-service=ntp

</body></html><!--EndFragment-->
</body>
</html>