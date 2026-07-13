Informe de configuración de DMZ con Cisco Packet Tracer


1)	 Objetivo del laboratorio

Diseñar, implementar y validar una Zona Desmilitarizada (DMZ) Utilizando un Router Cisco. El propósito principal es exponer de forma segura un servidor web interno hacia internet mediante NAT estático, garantizando la seguridad de la LAN corporativa a través de despliegue estratégico de Listas de control de Access (ACLs)

2)	 Topología implementada



- Cantidad de redes: 3 subredes lógicas e independientes
- Dispositivos usados: 1x Router Cisco (Router_FW), 3x Switches Cisco 2960, 2x Computadoras finales (PC_Internak, PC_eXTERNAL) Y 1X Servidor genérico (Server-PT Web_DMZ).
Breve descripción de la función de cada zona:
-LAN interna G0/0: Aloja a los usuarios locales de la organización. Es una zona de alta confianza que debe estar completamente aislada de la DMZ.
-DMZ G0/1: Zona de confianza intermedia. Contiene el servidor web que requiere visibilidad externa, pero con restricciones severas para que un compromiso del servidor no afecte la LAN
- Red Externa / Internet G0/2: Zona pública e insegura. Representa a los clientes externos que acceden legítimamente al servicio HTTP.
 



3)	Plan de Direccionamiento IP

| Dispositivo             | IP              | Máscara           | Gateway           |

PC_Internal	                    192.168.1.10	255.255.255.0	192.168.1.1
Server_DMZ	                    192.168.2.10	255.255.255.0	192.168.2.1
PC_External	                    192.168.3.10	255.255.255.0	192.168.3.1
Router_FW Gi0/0	                192.168.1.1	    255.255.255.0	N/A
Router_FW Gi0/1	                192.168.2.1	    255.255.255.0	N/A
Router_FW Gi0/2	                192.168.3.1	    255.255.255.0	N/A


4)	Configuración aplicada 
•	Interfaces del Router: Configuración básica de IPs y levantamiento de los estados físicos (no shutdown).
•	NAT Estático: Mapeo de uno a uno de la IP privada del servidor web hacia la IP pública de la interfaz WAN externa.
interface GigabitEthernet0/1
 ip nat inside
interface GigabitEthernet0/2
 ip nat outside
!
ip nat inside source static 192.168.2.10 192.168.3.1
•	Seguridad y filtrado (ACLs Extendidas con Nombre)
! ACL Externa: Permite únicamente HTTP (Puerto 80) hacia la IP pública
ip access-list extended INTERNET_A_DMZ
 permit tcp any host 192.168.3.1 eq 80
!
! ACL DMZ: Permite tráfico web de retorno (established) y bloquea conexiones nuevas hacia la LAN
ip access-list extended SEGURIDAD_DMZ
 permit tcp 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255 established
 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
 permit ip any any
!
! Aplicación en Interfaces
interface GigabitEthernet0/2
 ip access-group INTERNET_A_DMZ in
interface GigabitEthernet0/1
 ip access-group SEGURIDAD_DMZ in

5)	Verificaciones realizadas
•	Conectividad básica de Gateways: Validada con éxito al inicio tras corregir la asignación de IP
•	Acceso Web desde Internet (PC_External a 192.168.3.1): EXITOSO. La página web carga correctamente gracias al NAT y la ACL perimetral. 
•	Protección ICMP externa (Ping de PC_External a 192.168.3.1): BLOQUEADO. Duevuelde “Destination host unreachable, confirmando que el Firewall descarta proactivamente el tráfico no deseado. 
•	Acceso Web desde la LAN (PC_Internal a 192.168.2.10): EXITOSO. Funciona correctamente graias a la regla “esablished” en la ACL de la DMZ que permite los paquetes de respuesta HTTP
•	Bloqueo de la DMZ a la LAN (Ping de Server_DMZ a PC_Internal): BLOQUEADO. El ping devuelv “Destination host unreachable” confirmando que el Firewall descarta proactivamente el trafico no deseado. 


6)	Conclusiones y Recomendaciones
Este laboratorio demostró la importancia crítica del orden de las reglas en el firewall sin estad. Se aprendió que el bloqueo estricto de una subred hacia otra puede romper la comunicación bidireccional legítimamente (como las respuestas HTTP) a menos que se implemente la validación de conexiones preexistentes con la palabra clave “established”
Como recomendación de Ciberseguridad, se aconseja verificar periódicamente el orden de la tabla de control mediante “Show Access-lists” para evitar “reglas fantasmas” o desordenadas que alteren las políticas de la organización. 
