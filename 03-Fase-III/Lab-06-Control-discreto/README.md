[Inicio](../..) / [Fase III](..)

# Laboratorio 6 · Control discreto y middleware

[Guía oficial](guia_laboratorio_6.pdf) · [Informe](informe_lab06.pdf) · [Logros](logros_lab06.pdf) · [Bitácora](Bitacora.md)

## Entregables de la guía

Los números siguen el apartado 4 de la guía. La materia indica a quién consultar dentro del grupo.

### 42. Código fuente del PLC

**Sistemas de Control II y Aplicación de Técnicas de Control** · Distinguir el proyecto con PI de la versión de respaldo. Consultar el cálculo discreto y los resultados de las pruebas.

[Micro/WIN](PLC/brazo_gemelo_con_pi.mwp) · [Proyecto AWL](PLC/brazo_gemelo_con_pi.awl) · [AWL](PLC/pi_lazo_flotante.awl) · [Cálculo](Pruebas-y-control/pi_discreto.m) · [Resultados](Pruebas-y-control/resultados_pi_plc.md) · [Medición de Ts](Pruebas-y-control/ts_plc_20261215.txt)

### 43. Flujo del middleware

**Bases de Datos** · Seguir la lectura, transformación e inserción en la base. Verificar el formato de entrega admitido por la guía.

[Telemetría](../../05-Gemelo-y-PLC/gemelo-digital/app/telemetria.py) · [Consulta](Pruebas-y-control/auditoria_insercion.sql) · [Registro](Pruebas-y-control/salida_auditoria_insercion.txt)

### 44. Bitácora de lazo abierto y cerrado

**Sistemas de Control II** · Comparar la respuesta simulada con los registros de prueba. Mantener identificadas las condiciones de cada ensayo.

[Comparación](Pruebas-y-control/salida_lazo_abierto_vs_cerrado.txt) · [Gráfica de lazos](Pruebas-y-control/lazo_abierto_vs_cerrado.png) · [Pruebas](Pruebas-y-control/resultados_corte_tren.md)

## Para la revisión del grupo

La bitácora inicial indica que faltaba cargar el PI. La sesión del 15 de diciembre documenta la carga y un período medio de 24,997 ms. La salida se publicó en memoria. La comparación de lazos sigue siendo simulada.

---

[05 · Gemelo digital y validación de datos](../../02-Fase-II/Lab-05-Gemelo-y-triggers) · [07 · LQR, dashboard y permisos](../Lab-07-LQR-y-dashboard)
