# **Infraestructura de Hardware para un Restaurante **
**Proyecto Intermodular: Fundamentos de Hardware**
*Diseño de una infraestructura tecnológica fiable para gestionar reservas, pedidos, facturación e 
inventario en un restaurante.*--
##  **Descripción del Proyecto**
Este documenta el **análisis, diseño y recomendaciones de hardware** para un restaurante, 
cubriendo:- **Equipos para usuarios** (camareros, gerente, cocina).- **Servidores/NAS** para almacenamiento y copias de seguridad.- **Periféricos esenciales** (impresoras, routers, SAI).- **Configuraciones recomendadas** y comparativas técnicas.- **Presupuesto detallado** para una implementación realista.
 **Objetivo:** Proporcionar una guía clara para montar una infraestructura **eficiente, escalable y 
segura**, optimizada para las necesidades operativas de un restaurante.--
##  **Estructura del Repositorio**--
##  **Requisitos del Sistema**
### **1. Equipos por Área**
| **Área**       | **Dispositivo Recomendado**          | **Función Principal**                          | 
**Coste Aprox. (2026)** |
|----------------|--------------------------------------|-----------------------------------------------|-------------------------|
| **Camareros**  | Tablet Android (Xiaomi Redmi Pad 2)  | Tomar pedidos, consultar mesas 
| 180–250 €               |
| **Caja**       | Mini PC (Intel N100 + Pantalla 15")  | Gestión de pedidos, facturación, TPV
400–500 €               |
| **Cocina**     | Pantalla SUNMI D2s (resistente)      | Visualizar pedidos en tiempo real
500–850 €               |
          | 
            | 
| **Gerencia**   | Portátil (Ryzen 5/16GB RAM/1TB SSD)  | Administración, inventario, análisis de 
ventas | 600–800 €               |
| **Almacenamiento** | NAS Synology (2 bahías + 2x4TB HDD) | Copias de seguridad, base de 
datos compartida | 600–800 €               |
### **2. Periféricos Esenciales**- **Impresoras:** Térmica (tickets) + A4 (facturas) → **~430 €**.- **Red:** Router + Punto de Acceso WiFi → **~300 €**.- **SAI (UPS):** Protección contra cortes de luz → **~100 €**.--
##  **Presupuesto Total Estimado**
| **Concepto**               | **Coste (€)** |
|----------------------------|--------------|
| Equipos de usuario         | 1.500–2.000  |
| Servidor/NAS
               | 600–800      |
| Periféricos y red          | 830          |
| **TOTAL**                  | **2.800–3.500** |
 **Notas:**- Inversión **amortizable en 3–5 años**.- Costes de software (ej: suscripción TPV) no incluidos (~70–250 €/mes).--
##  **Configuración Recomendada**
### **Equipo de Administración (Gerente)**
```plaintext
Procesador:       
RAM:
AMD Ryzen 5 7600 / Intel Core i5-13400
              16 GB DDR4
Almacenamiento:   1 TB SSD NVMe
Sistema:          
Windows 11 Pro / Linux (Ubuntu)
Periféricos:
      Monitor 24" Full HD, teclado/ratón, impresora A4---#ESTACION DE COCINA
Dispositivo:
Montaje:
Conexión:        
Software:        
      SUNMI D2s (Pantalla 15" táctil, Android)
         Brazo de pared + soporte anti-humedad
WiFi 5GHz (prioridad para latencia baja)
App dedicada para visualizar pedidos en tiempo real---## COMPARATIVA TECNICA DE SOBREMESA PORTATIL (GERENCIA)
Característica
Resistencia
Sobremesa (Mini PC)
Alta (mejor ventilación)
Portátil
Media (riesgo de caídas)
Conectividad Múltiples puertos USB/HDMI Limitada (necesita hubs)
Ergonomía
Óptima (pantalla independiente) Menos ergonómico (uso prolongado)
Seguridad
Precio
Fijo (difícil de robar)
550–750 €
Portátil (riesgo de pérdida)
600–800 €
Recomendación final: Mini PC para la caja/gerencia (mayor durabilidad y conectividad), y 
portátil solo si se requiere movilidad. 
Escalabilidad y Mejoras Futuras
1. Ampliación de almacenamiento: 
• Añadir discos al NAS (RAID 5 para redundancia). 
• Migración a un servidor cloud híbrido si se abren más locales. 
2. Automatización: 
• Integrar sistema de pedidos online con la infraestructura existente. 
• Usar scripts en Python/Bash para tareas repetitivas (ej: backups). 
3. Seguridad: 
• Implementar VPN para acceso remoto seguro. 
• Actualizar a router con firewall avanzado (ej: Ubiquiti).
Conclusión
Esta infraestructura de hardware está diseñada para ser robusta, escalable y adaptable, 
permitiendo a un restaurante moderno:
Optimizar operaciones (pedidos, facturación, inventario).
Reducir costes a largo plazo (menor mantenimiento, mayor eficiencia).
Proteger datos con NAS y SAI.
Crecer sin límites gracias a su diseño modular.
Contacto y Colaboración
Autor: Sara Sánchez
LinkedIn: Sara Sánchez
Email: sara.prometeo@hotmail.com
