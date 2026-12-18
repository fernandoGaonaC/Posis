# Especificación del Proyecto: Sistema de Gestión Comercial e Inventario

## Descripción del Proyecto
El artefacto consiste en el desarrollo de un aplicativo web para la gestión integral de productos y operaciones en un local comercial. Busca organizar el flujo de caja diario brindando reportes de cierre al finalizar la jornada, además de generar balances diarios, semanales y mensuales. 

Incorpora métricas de frecuencia de rotación de inventario y seguimiento de ventas por empleado para evaluar el rendimiento operativo, junto con un sistema de recomendaciones que predice cuándo es más conveniente reabastecer un producto.

## Restricciones Tecnológicas
* **Stack Tecnológico:** Backend desarrollado en Spring Boot y Frontend en React.
* **Infraestructura:** Despliegue y ejecución mediante contenedores (Docker).

## Requisitos Funcionales (RF)
* **RF01 - Autenticación y Roles:** Inicio de sesión seguro con control de acceso basado en roles (Administrador y Empleado).
* **RF02 - Gestión de Productos:** Creación, edición, consulta y control de stock de productos (administrado por el Admin, consultado por Empleados).
* **RF03 - Registro de Ventas y Trazabilidad:** Registro ágil de ventas diarias vinculando cada transacción al empleado que la ejecutó.
* **RF04 - Cierre de Caja:** Módulo para realizar el arqueo y cierre de caja diario, comparando lo registrado en sistema contra el efectivo/pagos recibidos.
* **RF05 - Dashboard y Métricas:** Panel administrativo con indicadores de frecuencia de venta por producto y desempeño de ventas por empleado.
* **RF06 - Reportes Periódicos:** Generación y exportación de reportes financieros y de ventas en cortes diarios, semanales y mensuales.
* **RF07 - Recomendaciones y Alertas de Stock:** Sistema predictivo basado en rotación que sugiere cuándo reabastecer mercancía y emite notificaciones visuales ante niveles bajos de inventario.

* **RF08 - Control de Movimientos de Caja (Ingresos y Egresos):** El sistema debe permitir registrar entradas y salidas manuales de dinero durante un turno abierto (ej. pago a proveedores, gastos menores o ingreso de base adicional), exigiendo un monto, tipo de movimiento y concepto/motivo, para calcular con exactitud el saldo esperado al cierre de caja.

## Requisitos No Funcionales (RNF)
* **RNF01 - Arquitectura:** Backend estructurado bajo una arquitectura por capas (Controladores, Servicios, Repositorios, Entidades/DTOs).
* **RNF02 - Plataforma y Usabilidad:** Aplicación web responsive (adaptable a móviles y escritorio) siguiendo buenas prácticas de UI/UX.
* **RNF03 - Observabilidad:** Implementación de un sistema de logs para el seguimiento de errores y auditoría de eventos críticos.
* **RNF04 - CI/CD y Despliegue:** Integración y despliegue continuo automatizado mediante GitHub Actions, con el aplicativo publicado en un entorno productivo.
