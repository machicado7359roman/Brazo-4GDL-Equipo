[Inicio](../../..) / [Fase III](..)

# Laboratorio 6 · Control discreto y middleware

[Guía oficial](../../../documentos/guias/guia_laboratorio_6.pdf) · [Informe](../../../documentos/laboratorios/lab06_control_discreto_y_middleware/informe_lab06.pdf) · [Logros](../../../documentos/desarrollo/seguimiento/logros_lab06.pdf) · [Bitácora y archivos](../../../documentos/laboratorios/lab06_control_discreto_y_middleware)

## Entregables de la guía

Los números siguen el apartado 4 de la guía. La materia indica a quién consultar dentro del grupo.

### 42. Código fuente del PLC

**Sistemas de Control II y Aplicación de Técnicas de Control** · Distinguir el proyecto con PI de la versión de respaldo. Consultar el cálculo discreto y los resultados de las pruebas.

[Micro/WIN](../../../programas/gemelo-digital/plc/brazo_gemelo_con_pi.mwp) · [AWL](../../../programas/gemelo-digital/plc/pi_lazo_flotante.awl) · [Cálculo](../../../documentos/laboratorios/lab06_control_discreto_y_middleware/pi_discreto.m) · [Resultados](../../../documentos/laboratorios/lab06_control_discreto_y_middleware/resultados_pi_plc.md) · [Medición de Ts](../../../documentos/laboratorios/lab06_control_discreto_y_middleware/ts_plc_20261215.txt)

### 43. Flujo del middleware

**Bases de Datos** · Seguir la lectura, transformación e inserción en la base. Verificar el formato de entrega admitido por la guía.

[Telemetría](../../../programas/gemelo-digital/app/telemetria.py) · [Consulta](../../../documentos/laboratorios/lab06_control_discreto_y_middleware/auditoria_insercion.sql) · [Registro](../../../documentos/laboratorios/lab06_control_discreto_y_middleware/salida_auditoria_insercion.txt)

### 44. Bitácora de lazo abierto y cerrado

**Sistemas de Control II** · Comparar la respuesta simulada con los registros de prueba. Mantener identificadas las condiciones de cada ensayo.

[Comparación](../../../documentos/laboratorios/lab06_control_discreto_y_middleware/salida_lazo_abierto_vs_cerrado.txt) · [Gráfica de lazos](../../../documentos/laboratorios/lab06_control_discreto_y_middleware/lazo_abierto_vs_cerrado.png) · [Pruebas](../../../documentos/laboratorios/lab06_control_discreto_y_middleware/resultados_corte_tren.md)

## Para la revisión del grupo

La bitácora inicial indica que faltaba cargar el PI. La sesión del 15 de diciembre documenta la carga y un período medio de 24,997 ms. La salida se publicó en memoria. La comparación de lazos sigue siendo simulada.

---

[05 · Gemelo digital y validación de datos](../../Fase-II/Lab-05) · [07 · LQR, dashboard y permisos](../Lab-07)
