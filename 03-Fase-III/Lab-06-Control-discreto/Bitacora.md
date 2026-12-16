# Laboratorio 6: Control discreto en el PLC y middleware de telemetría

Guía: [`guia_laboratorio_6.pdf`](guia_laboratorio_6.pdf) · entrega: 24/11/2026 · estado: en curso

**Informe completo:** [`informe_lab06.pdf`](informe_lab06.pdf)

## Entregables que pide la guía 6 (Definition of Done)

| Entregable | Archivo | Estado |
|---|---|---|
| Código fuente del PLC (.mwp) con interrupción y ecuación de diferencias | [`plc`](../../05-Gemelo-y-PLC/gemelo-digital/plc) | parcial: brazo_gemelo.mwp + pi_lazo_flotante.awl (sin cargar en el PLC) |
| Flujo del middleware (Python) con JSON e inserción en PostgreSQL | [`telemetria.py`](../../05-Gemelo-y-PLC/gemelo-digital/app/telemetria.py) | cumplido: probado con la planta real, 27 074 muestras sin duplicados ([auditoría](Pruebas-y-control/salida_auditoria_insercion.txt)) |
| Bitácora lazo abierto frente a lazo cerrado | [`lazo_abierto_vs_cerrado.png`](Pruebas-y-control/lazo_abierto_vs_cerrado.png) | parcial: simulada (pérdida de pasos SUPUESTA); medirla requiere un sensor de posición |
| Informe del laboratorio | [`informe_lab06.pdf`](informe_lab06.pdf) | cumplido |

## Programas y material de soporte

| Material | Archivo |
|---|---|
| Diseño del PI y prueba de lazo flotante | [`pi_discreto.py`](Pruebas-y-control/pi_discreto.py) |
| Bitácora lazo abierto frente a cerrado (simulación con pérdida de pasos) | [`lazo_abierto_vs_cerrado.py`](Pruebas-y-control/lazo_abierto_vs_cerrado.py) · [salida](Pruebas-y-control/salida_lazo_abierto_vs_cerrado.txt) · [figura](Pruebas-y-control/lazo_abierto_vs_cerrado.png) |
| Lo mismo en MATLAB | [`pi_discreto.m`](Pruebas-y-control/pi_discreto.m) |
| Registro de la prueba de lazo flotante (emulador) | [`lazo_flotante_EMULADO.csv`](Pruebas-y-control/lazo_flotante_EMULADO.csv) |
| Auditoría de inserción con la planta real (tarea 39) | [`auditoria_insercion.sql`](Pruebas-y-control/auditoria_insercion.sql) · [`salida_auditoria_insercion.txt`](Pruebas-y-control/salida_auditoria_insercion.txt) |
| Middleware completo | [`app`](../../05-Gemelo-y-PLC/gemelo-digital/app) |

Las fuentes LaTeX del informe están en [`../../desarrollo/fuentes/laboratorios/`](../../06-Equipo/desarrollo/fuentes/laboratorios) y se compilan con `python3 06-Equipo/desarrollo/compilar_documentos.py`.
