# Laboratorio 7: LQR, dashboard y control de acceso por roles

Guía: [`guia_laboratorio_7.pdf`](guia_laboratorio_7.pdf) · entrega: 08/12/2026 · estado: avance

**Informe completo:** [`informe_lab07.pdf`](informe_lab07.pdf)

## Entregables que pide la guía 7 (Definition of Done)

| Entregable | Archivo | Estado |
|---|---|---|
| Código LQR en el PLC | [`lqr_brazo.py`](LQR-y-RBAC/lqr_brazo.py) | pendiente: no viable con el hardware actual; K calculada en simulación |
| Frontend del dashboard ERP conectado a PostgreSQL | [`dashboard.html`](../../05-Gemelo-y-PLC/gemelo-digital/app/ui/dashboard.html) | cumplido (probado con el PLC simulado) |
| Certificado de seguridad RBAC | [`certificado_rbac_20261215_0731.md`](LQR-y-RBAC/certificado_rbac_20261215_0731.md) | cumplido: 23 de 23 pruebas con los roles operador, investigador y público (app en red con el PLC simulado). El anterior, [`certificado_rbac_20261118_2234.md`](LQR-y-RBAC/certificado_rbac_20261118_2234.md), tenía 18 pruebas sin el rol público |
| Informe del laboratorio | [`informe_lab07.pdf`](informe_lab07.pdf) | avance |

## Programas y material de soporte

| Material | Archivo |
|---|---|
| LQR en MATLAB y salida | [`lqr_brazo.m`](LQR-y-RBAC/lqr_brazo.m) |
| LQR de un eje con Kr = K, con la cuenta y con encoder (simulación) | [`lqr_un_eje.py`](LQR-y-RBAC/lqr_un_eje.py) · [salida](LQR-y-RBAC/salida_lqr_un_eje.txt) · [figura](LQR-y-RBAC/lqr_un_eje.png) |
| Salida del cálculo LQR | [`salida_lqr.txt`](LQR-y-RBAC/salida_lqr.txt) |
| Pruebas RBAC (genera el certificado) | [`prueba_rbac.py`](LQR-y-RBAC/prueba_rbac.py) |
| Consultas KPI | [`consultas_kpi.sql`](../../02-Fase-II/Lab-04-Identificacion-y-SQL/SQL/scripts/consultas_kpi.sql) |
| API que alimenta el dashboard | [`api_erp.py`](../../05-Gemelo-y-PLC/gemelo-digital/app/api_erp.py) |

Las fuentes LaTeX del informe están en [`../../desarrollo/fuentes/laboratorios/`](../../06-Equipo/desarrollo/fuentes/laboratorios) y se compilan con `python3 06-Equipo/desarrollo/compilar_documentos.py`.
