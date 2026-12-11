# Runbook: Alta de Estación de Trabajo en Dominio Windows e Impresión en Red

**Objetivo:** Estandarizar la incorporación de un equipo cliente a un dominio de Active Directory, asegurando resolución DNS correcta, conectividad hacia recursos compartidos y configuración estable de impresoras en red.

---

## 1. Verificación Previa (Pre-Flight Check)
Antes de unir el equipo al dominio, validar los siguientes puntos:

- [ ] **Sistema Operativo:** Confirmar edición compatible con dominio (Windows 10/11 Pro, Enterprise o Education; *Home no soporta unión a AD*).
- [ ] **Nombre del Equipo:** Verificar que cumpla con la nomenclatura estándar de la organización (ej. `AREA-PUESTO-01`).
- [ ] **Fecha y Hora:** Sincronizar reloj y zona horaria con el Controlador de Dominio (una diferencia mayor a 5 minutos provoca fallos de autenticación Kerberos).
- [ ] **Credenciales:** Contar con usuario con permisos de delegación para unir equipos al dominio y credenciales de administrador local.

---

## 2. Configuración de Red y DNS
El error más frecuente al unir equipos a un dominio ocurre por apuntar a DNS públicos (como `8.8.8.8`) en lugar del servidor interno.

1. Configurar direccionamiento IP (DHCP con reserva o IP estática según política del sitio).
2. Establecer como **DNS Preferido** la IP del Controlador de Dominio (AD/DNS).
3. Validar resolución de nombres desde consola (`cmd` o `PowerShell`):
   ```cmd
   ipconfig /flushdns
   nslookup dominio.local
   ping dominio.local
