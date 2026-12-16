[Inicio](../..) / [Fase III](..)

# Laboratorio 7 · LQR, dashboard y permisos

[Guía oficial](guia_laboratorio_7.pdf) · [Informe](informe_lab07.pdf) · [Logros](logros_lab07.pdf) · [Bitácora](Bitacora.md)

## Entregables de la guía

Los números siguen el apartado 4 de la guía. La materia indica a quién consultar dentro del grupo.

### 55. Código LQR en PLC

**Sistemas de Control II y Aplicación de Técnicas de Control** · Distinguir el cálculo de ganancias y la simulación de la implementación en el PLC. Verificar en el informe el alcance de la prueba física.

[MATLAB](LQR-y-RBAC/lqr_brazo.m) · [Un eje](LQR-y-RBAC/lqr_un_eje.py) · [Fuentes PLC](../../05-Gemelo-y-PLC/gemelo-digital/plc) · [Informe 7](informe_lab07.pdf)

### 56. Frontend del dashboard ERP

**Bases de Datos** · Revisar las vistas, los indicadores y la lógica que actualiza los datos.

[Vista](../../05-Gemelo-y-PLC/gemelo-digital/app/ui/dashboard.html) · [Lógica](../../05-Gemelo-y-PLC/gemelo-digital/app/ui/js/dashboard.js) · [Captura](LQR-y-RBAC/fotos/dashboard_planta_estres_20261215.jpg)

### 57. Certificado de seguridad RBAC

**Bases de Datos** · Contrastar los permisos previstos para cada rol con las pruebas documentadas.

[Certificado del 15 de diciembre](LQR-y-RBAC/certificado_rbac_20261215_0731.md) · [Pruebas](LQR-y-RBAC/prueba_rbac.py)

## Para la revisión del grupo

El equipo registra como pendiente la implementación de LQR en el PLC. Los archivos MATLAB y Python documentan el diseño y la simulación. El certificado de diciembre recoge las pruebas de roles con el PLC simulado.

---

[06 · Control discreto y middleware](../Lab-06-Control-discreto) · [08 · Modbus, API y cierre](../Lab-08-Modbus-y-cierre)
