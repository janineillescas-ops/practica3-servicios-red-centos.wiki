<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Implementación 3 - Sincronización Horaria (NTP) entre Host Windows y CentOS</h1>
<h2>01 Arquitectura y Requisitos</h2>
<ul>
<li><strong>Servicio:</strong> Servidor de tiempo NTP (<code>chronyd</code> / <code>chrony-4.9-1.el10.x86_64</code>).</li>
<li><strong>Puerto / Protocolo:</strong> <code>123 / UDP</code>.</li>
<li><strong>Topología:</strong> Servidor CentOS Stream (<code>192.168.0.125</code>) en red Bridge sincronizando el reloj del equipo anfitrión Windows.</li>
</ul>
<h3>Requisitos</h3>

Componente | Requisito
-- | --
Servidor | CentOS Stream 10 con el paquete chrony instalado y acceso root/sudo.
Cliente | Equipo anfitrión Windows con el servicio Hora de Windows (w32time) y CMD como Administrador.
Red | VirtualBox con adaptador en modo Bridge; servidor y cliente en la red 192.168.0.0.
Firewall | Puerto 123/UDP habilitado en firewalld (servicio ntp).

</body></html><!--EndFragment-->
</body>
</html>