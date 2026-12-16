# Brazo robótico de 4 GDL · XK-JS1-1

**UMSA · Ingeniería Electrónica · Laboratorio de Control · II/2026**

Para preparar una entrega, abre el nombre del laboratorio. Cada punto del apartado 4 de la guía tiene enlaces a los archivos que puedes revisar, una explicación de su uso y la materia relacionada.

[Buscar por materia](06-Equipo/Materias) · [Presentaciones](01-Fase-I/Presentaciones) · [Equipo](06-Equipo/Integrantes) · [Referencia técnica original](06-Equipo/Referencia-original.md)

## Las tres fases y sus 27 entregables

| Fase | Laboratorio y evidencias | Guía | Informe | Entregables |
|---|---|---|---|---|
| [I](01-Fase-I) | [01 · Auditoría de la planta](01-Fase-I/Lab-01-Auditoria) | [Guía 1](01-Fase-I/Lab-01-Auditoria/guia_laboratorio_1.pdf) | [PDF](01-Fase-I/Lab-01-Auditoria/informe_lab01.pdf) | 1–4 |
| [I](01-Fase-I) | [02 · Planos e interfaces](01-Fase-I/Lab-02-Planos-e-interfaces) | [Guía 2](01-Fase-I/Lab-02-Planos-e-interfaces/guia_laboratorio_2.pdf) | [PDF](01-Fase-I/Lab-02-Planos-e-interfaces/informe_lab02.pdf) | 1–4 |
| [I](01-Fase-I) | [03 · Git y modelo de datos](01-Fase-I/Lab-03-Git-y-modelo-ER) | [Guía 3](01-Fase-I/Lab-03-Git-y-modelo-ER/guia_laboratorio_3.pdf) | [PDF](01-Fase-I/Lab-03-Git-y-modelo-ER/informe_lab03.pdf) | 1–4 |
| [II](02-Fase-II) | [04 · Identificación y base de datos](02-Fase-II/Lab-04-Identificacion-y-SQL) | [Guía 4](02-Fase-II/Lab-04-Identificacion-y-SQL/guia_laboratorio_4.pdf) | [PDF](02-Fase-II/Lab-04-Identificacion-y-SQL/informe_lab04.pdf) | 13–15 |
| [II](02-Fase-II) | [05 · Gemelo digital y validación de datos](02-Fase-II/Lab-05-Gemelo-y-triggers) | [Guía 5](02-Fase-II/Lab-05-Gemelo-y-triggers/guia_laboratorio_5.pdf) | [PDF](02-Fase-II/Lab-05-Gemelo-y-triggers/informe_lab05.pdf) | 28–30 |
| [III](03-Fase-III) | [06 · Control discreto y middleware](03-Fase-III/Lab-06-Control-discreto) | [Guía 6](03-Fase-III/Lab-06-Control-discreto/guia_laboratorio_6.pdf) | [PDF](03-Fase-III/Lab-06-Control-discreto/informe_lab06.pdf) | 42–44 |
| [III](03-Fase-III) | [07 · LQR, dashboard y permisos](03-Fase-III/Lab-07-LQR-y-dashboard) | [Guía 7](03-Fase-III/Lab-07-LQR-y-dashboard/guia_laboratorio_7.pdf) | [PDF](03-Fase-III/Lab-07-LQR-y-dashboard/informe_lab07.pdf) | 55–57 |
| [III](03-Fase-III) | [08 · Modbus, API y cierre](03-Fase-III/Lab-08-Modbus-y-cierre) | [Guía 8](03-Fase-III/Lab-08-Modbus-y-cierre/guia_laboratorio_8.pdf) | [PDF](03-Fase-III/Lab-08-Modbus-y-cierre/informe_lab08.pdf) | 68–70 |

La última columna conserva los números de la guía. Los enlaces indican qué evidencia existe. La aprobación de cada entrega corresponde al docente.

## Antes de la defensa

- **Lab 4.** Consultar la nota de procedencia de los CSV del 18 de noviembre antes de comparar ensayos.
- **Lab 7.** El diseño LQR está documentado en simulación. Su implementación en PLC figura pendiente.
- **Lab 8.** La demostración física en lazo cerrado con Modbus figura pendiente.

## Carpetas compartidas

- [04 · Planta](04-Planta) — modelo 3D, fotos, fichas y normas.
- [05 · Gemelo y PLC](05-Gemelo-y-PLC) — aplicación, instaladores y programas comunes.
- [06 · Equipo](06-Equipo) — integrantes, seguimiento, fuentes editables e índice por materia.
- [07 · Web](07-Web) — sitio y configuración. Desde la raíz usa `npm start` para generar el sitio y abrirlo en http://localhost:8044.
- [08 · Histórico](08-Historico) — versiones anteriores y material heredado.

## Archivos de uso frecuente

| Necesito… | Abrir |
|---|---|
| Interpretar los planos | [Mecánico](01-Fase-I/Lab-02-Planos-e-interfaces/Mecanico/PLANO_MECANICO_R08.pdf) · [P&ID](01-Fase-I/Lab-02-Planos-e-interfaces/Planos/pid/brazo_pid_v2.pdf) · [Eléctrico](01-Fase-I/Lab-02-Planos-e-interfaces/Planos/electrico/brazo_electrico_v2.pdf) |
| Revisar el mecanismo | [Modelo 3D](04-Planta/modelo-3d) · [Fichas técnicas](04-Planta/datasheets) · [Galería](04-Planta/Fotos) |
| Identificar el programa del PLC | [Secuencias originales](05-Gemelo-y-PLC/plc/ingenieria-inversa) · [Versiones del gemelo](05-Gemelo-y-PLC/gemelo-digital/plc) |
| Consultar el gemelo digital | [Manuales](05-Gemelo-y-PLC/gemelo-digital/manual) · [Aplicación](05-Gemelo-y-PLC/gemelo-digital/app) · [Descargas](05-Gemelo-y-PLC/gemelo-digital/descargas) |
| Revisar PostgreSQL | [Modelo](01-Fase-I/Lab-03-Git-y-modelo-ER/Modelo-ER) · [Scripts](02-Fase-II/Lab-04-Identificacion-y-SQL/SQL/scripts) · [Datos](02-Fase-II/Lab-04-Identificacion-y-SQL/SQL/datos) |
| Preparar informes | [Fuentes](06-Equipo/desarrollo/fuentes) · [Seguimiento](06-Equipo/desarrollo/seguimiento) · [Informes](06-Equipo/Laboratorios.md) · [Pruebas en planta](03-Fase-III/Sesion-en-planta) |
| Consultar antecedentes | [Semestres](08-Historico/Semestres) · [Archivo](08-Historico/Repositorio) · [Versiones](08-Historico/Versiones) |
| Mantener la página | [Web](07-Web/web) · [Configuración](07-Web/config) · [Generador](scripts) |

## Cómo aportar

Trabaja en una rama de esta copia. Guarda cada evidencia en su carpeta técnica y enlázala en la ficha del laboratorio. Para ensayos registra fecha, eje, condiciones y origen de los datos. Al abrir una solicitud de cambios, selecciona **machicado7359roman/Brazo-4GDL-Equipo** como destino.

Copia organizada a partir de [GabAndGom/Brazo-de-4-grados-de-libertad](https://github.com/GabAndGom/Brazo-de-4-grados-de-libertad/tree/74446bdc8d547572fef444c600c4b626e1aec7f4). Las carpetas 01 a 03 contienen los entregables. La aplicación y el modelo físico se comparten entre laboratorios.
