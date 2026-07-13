# Configuración de una DMZ Segura en Cisco Packet Tracer

Este repositorio contiene la simulación, documentación y el informe técnico de la implementación de una **Zona Desmilitarizada (DMZ)** utilizando un router Cisco ISR. 

El proyecto demuestra cómo exponer servicios públicos (como un servidor web) a Internet de forma segura mediante la aplicación de **NAT Estático** y la segmentación estricta del tráfico a través de **Listas de Control de Acceso (ACLs) extendidas**.

---

##  Objetivo del Laboratorio

El propósito de esta práctica es diseñar y asegurar una red empresarial dividida en tres zonas con distintos niveles de confianza:
1. **LAN Interna:** Zona de alta confianza (dispositivos internos corporativos). Debe estar completamente aislada de la DMZ.
2. **DMZ (Zona Desmilitarizada):** Zona de confianza intermedia. Aloja el servidor web accesible desde el exterior, pero con restricciones severas para evitar que un atacante salte hacia la LAN en caso de compromiso.
3. **Red Externa (Internet):** Zona de nula confianza. Representa a los usuarios externos de la red pública.

---

## 📂 Contenido del Repositorio
* 📄 `README.md`: Este archivo con la descripción general del proyecto.
* 📂 **`/simulation`**
  * `DMZ_Lab_Configured.pkt`: Archivo de simulación de Cisco Packet Tracer listo para ejecutar, con la topología, direccionamiento, NAT y ACLs completamente configurados y validados.
* 📂 **`/docs`**
  * `Informe_Configuracion_DMZ.md`: Informe técnico completo y detallado con el plan de direccionamiento, resumen de comandos CLI aplicados, pruebas de verificación y conclusiones de seguridad.
  * 📂 **`/evidencias`**
  * Capturas de pantallas adjuntando evidencias de las pruebas realizadas

---

## 🛠️ Tecnologías y Conceptos Implementados

* **Cisco IOS CLI:** Configuración avanzada de interfaces en routers ISR.
* **NAT Estático (Inside/Outside):** Mapeo de la dirección IP privada del servidor web (`192.168.2.10`) a la IP pública externa (`192.168.3.1`).
* **ACLs Extendidas (Filtrado de Paquetes):**
  * Control estricto de entrada (*inbound*) en la interfaz WAN para permitir únicamente tráfico HTTP (TCP puerto 80).
  * Uso de la regla **`established`** en la ACL de la DMZ para permitir respuestas web legítimas hacia la LAN, impidiendo al mismo tiempo que la DMZ inicie cualquier tipo de conexión nueva hacia la red interna.

---

## 🧪 Pruebas de Verificación Incluidas

En el informe técnico se detallan las siguientes pruebas de conectividad y seguridad (todas validadas con 100% de éxito):
* [x] **Acceso Web Externo:** La PC Externa accede con éxito a la web a través de la IP pública (`192.168.3.1`).
* [x] **Bloqueo ICMP Externo (Ping):** El firewall descarta pings externos hacia la DMZ (`Destination host unreachable`).
* [x] **Acceso Web Interno:** La PC de la LAN accede de forma segura al servidor web de la DMZ.
* [x] **Aislamiento de la LAN:** El servidor de la DMZ tiene estrictamente bloqueado el inicio de pings o conexiones hacia la LAN interna (`Request timed out`).

----
