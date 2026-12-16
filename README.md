# Brazo robótico de 4 GDL · XK-JS1-1

**UMSA · Ingeniería Electrónica · Laboratorio de Control · II/2026**

Para preparar una entrega, abre el nombre del laboratorio. Cada punto del apartado 4 de la guía tiene enlaces a los archivos que puedes revisar, una explicación de su uso y la materia relacionada.

[Buscar por materia](00-ENTREGABLES) · [Presentaciones](documentos/presentaciones) · [Equipo](equipo) · [Referencia técnica original](REFERENCIA-ORIGINAL.md)

## Las tres fases y sus 27 entregables

| Fase | Laboratorio y evidencias | Guía | Informe | Entregables |
|---|---|---|---|---|
| [I](00-ENTREGABLES/Fase-I) | [01 · Auditoría de la planta](00-ENTREGABLES/Fase-I/Lab-01) | [Guía 1](documentos/guias/guia_laboratorio_1.pdf) | [PDF](documentos/laboratorios/lab01_auditoria/informe_lab01.pdf) | 1–4 |
| [I](00-ENTREGABLES/Fase-I) | [02 · Planos e interfaces](00-ENTREGABLES/Fase-I/Lab-02) | [Guía 2](documentos/guias/guia_laboratorio_2.pdf) | [PDF](documentos/laboratorios/lab02_planos_e_interfaces/informe_lab02.pdf) | 1–4 |
| [I](00-ENTREGABLES/Fase-I) | [03 · Git y modelo de datos](00-ENTREGABLES/Fase-I/Lab-03) | [Guía 3](documentos/guias/guia_laboratorio_3.pdf) | [PDF](documentos/laboratorios/lab03_git_y_modelo_er/informe_lab03.pdf) | 1–4 |
| [II](00-ENTREGABLES/Fase-II) | [04 · Identificación y base de datos](00-ENTREGABLES/Fase-II/Lab-04) | [Guía 4](documentos/guias/guia_laboratorio_4.pdf) | [PDF](documentos/laboratorios/lab04_identificacion_y_ddl/informe_lab04.pdf) | 13–15 |
| [II](00-ENTREGABLES/Fase-II) | [05 · Gemelo digital y validación de datos](00-ENTREGABLES/Fase-II/Lab-05) | [Guía 5](documentos/guias/guia_laboratorio_5.pdf) | [PDF](documentos/laboratorios/lab05_gemelo_y_triggers/informe_lab05.pdf) | 28–30 |
| [III](00-ENTREGABLES/Fase-III) | [06 · Control discreto y middleware](00-ENTREGABLES/Fase-III/Lab-06) | [Guía 6](documentos/guias/guia_laboratorio_6.pdf) | [PDF](documentos/laboratorios/lab06_control_discreto_y_middleware/informe_lab06.pdf) | 42–44 |
| [III](00-ENTREGABLES/Fase-III) | [07 · LQR, dashboard y permisos](00-ENTREGABLES/Fase-III/Lab-07) | [Guía 7](documentos/guias/guia_laboratorio_7.pdf) | [PDF](documentos/laboratorios/lab07_lqr_dashboard_y_rbac/informe_lab07.pdf) | 55–57 |
| [III](00-ENTREGABLES/Fase-III) | [08 · Modbus, API y cierre](00-ENTREGABLES/Fase-III/Lab-08) | [Guía 8](documentos/guias/guia_laboratorio_8.pdf) | [PDF](documentos/laboratorios/lab08_modbus_api_y_cierre/informe_lab08.pdf) | 68–70 |

La última columna conserva los números de la guía. Los enlaces indican qué evidencia existe. La aprobación de cada entrega corresponde al docente.

## Antes de la defensa

- **Lab 4.** Consultar la nota de procedencia de los CSV del 18 de noviembre antes de comparar ensayos.
- **Lab 7.** El diseño LQR está documentado en simulación. Su implementación en PLC figura pendiente.
- **Lab 8.** La demostración física en lazo cerrado con Modbus figura pendiente.

## Archivos de uso frecuente

| Necesito… | Abrir |
|---|---|
| Interpretar los planos | [Mecánico](documentos/documentacion/plano_mecanico/PLANO_MECANICO_R08.pdf) · [P&ID](documentos/documentacion/planos_isa/pid/brazo_pid_v2.pdf) · [Eléctrico](documentos/documentacion/planos_isa/electrico/brazo_electrico_v2.pdf) |
| Revisar el mecanismo | [Modelo 3D](planta/modelo-3d) · [Fichas técnicas](planta/datasheets) · [Galería](galeria) |
| Identificar el programa del PLC | [Secuencias originales](programas/plc/ingenieria-inversa) · [Versiones del gemelo](programas/gemelo-digital/plc) |
| Consultar el gemelo digital | [Manuales](programas/gemelo-digital/manual) · [Aplicación](programas/gemelo-digital/app) · [Descargas](programas/gemelo-digital/descargas) |
| Revisar PostgreSQL | [Modelo](documentos/database/modelo) · [Scripts](documentos/database/scripts) · [Datos](documentos/database/datos) |
| Preparar informes | [Fuentes](documentos/desarrollo/fuentes) · [Seguimiento](documentos/desarrollo/seguimiento) · [Informes y pruebas](documentos/laboratorios) |
| Consultar antecedentes | [Semestres](semestres) · [Archivo](repositorio) · [Versiones](versiones) |
| Mantener la página | [Web](web) · [Configuración](config) · [Generador](scripts) |

## Cómo aportar

Trabaja en una rama de esta copia. Guarda cada evidencia en su carpeta técnica y enlázala en la ficha del laboratorio. Para ensayos registra fecha, eje, condiciones y origen de los datos. Al abrir una solicitud de cambios, selecciona **machicado7359roman/Brazo-4GDL-Equipo** como destino.

Copia organizada a partir de [GabAndGom/Brazo-de-4-grados-de-libertad](https://github.com/GabAndGom/Brazo-de-4-grados-de-libertad/tree/74446bdc8d547572fef444c600c4b626e1aec7f4). Las rutas técnicas se conservan para que la aplicación, los informes y los scripts encuentren sus recursos.
