# Laboratorio 8: Modbus, API REST y cierre del proyecto

Guía: [`guia_laboratorio_8.pdf`](guia_laboratorio_8.pdf) · entrega: 22/12/2026 · estado: avance

**Informe completo:** [`informe_lab08.pdf`](informe_lab08.pdf)

## Entregables que pide la guía 8 (Definition of Done)

| Entregable | Archivo | Estado |
|---|---|---|
| Repositorio GitHub unificado final | [`Brazo-de-4-grados-de-libertad`](https://github.com/GabAndGom/Brazo-de-4-grados-de-libertad) | parcial |
| Manual técnico del ciclo de vida y Kaizen (PDF) | [`manual_tecnico.pdf`](manual_tecnico.pdf) | cumplido |
| Demostración física en lazo cerrado con Modbus | [`informe_lab08.pdf`](informe_lab08.pdf) | pendiente: sensor de posición y red física |
| Informe del laboratorio | [`informe_lab08.pdf`](informe_lab08.pdf) | avance |

## Programas y material de soporte

| Material | Archivo |
|---|---|
| Mapa de registros Modbus (tarea 58) | [`mapa_registros_modbus.md`](Red-y-pruebas/mapa_registros_modbus.md) |
| Pasarela Modbus TCP y cliente con estadísticas de CRC | [`modbus.py`](../../05-Gemelo-y-PLC/gemelo-digital/app/modbus.py) |
| Resultado de la prueba Modbus | [`salida_modbus_tcp.txt`](Red-y-pruebas/salida_modbus_tcp.txt) |
| Esclavo Modbus RTU en el PLC (no probado) | [`modbus_esclavo_rtu.awl`](../../05-Gemelo-y-PLC/gemelo-digital/plc/modbus_esclavo_rtu.awl) |
| API REST de históricos | [`api_erp.py`](../../05-Gemelo-y-PLC/gemelo-digital/app/api_erp.py) |
| Auditoría de endpoints concurrentes | [`prueba_api_concurrente.py`](Red-y-pruebas/prueba_api_concurrente.py) |
| Resultado de la auditoría | [`salida_api_concurrente.txt`](Red-y-pruebas/salida_api_concurrente.txt) |
| Respaldos programados (Linux / Windows) | [`respaldo.sh`](Respaldos/respaldo.sh) · [programado y restaurado](Respaldos/registro_respaldo.txt) |
| Manuales de uso de la app | [`manual`](../../05-Gemelo-y-PLC/gemelo-digital/manual) |

Las fuentes LaTeX del informe están en [`../../desarrollo/fuentes/laboratorios/`](../../06-Equipo/desarrollo/fuentes/laboratorios) y se compilan con `python3 06-Equipo/desarrollo/compilar_documentos.py`.
