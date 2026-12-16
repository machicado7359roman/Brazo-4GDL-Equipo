[Inicio](../..) / [Fase II](..)

# Laboratorio 4 · Identificación y base de datos

[Guía oficial](guia_laboratorio_4.pdf) · [Informe](informe_lab04.pdf) · [Logros](logros_lab04.pdf) · [Bitácora](Bitacora.md)

## Entregables de la guía

Los números siguen el apartado 4 de la guía. La materia indica a quién consultar dentro del grupo.

### 13. Script SQL ejecutable

**Bases de Datos** · Revisar el esquema, las claves foráneas y el registro de ejecución en PostgreSQL.

[DDL](SQL/scripts/brazo_4gdl.sql) · [Exportación CASE](SQL/scripts/brazo_4gdl_pgmodeler.sql) · [Ejecución](SQL/scripts/registro_ejecucion.txt)

### 14. Telemetría cruda

**Sistemas de Control II** · Separar las series por fecha y procedencia antes de comparar frecuencia, pulsos y tiempos. Consultar la cabecera de cada CSV.

[Datos](Ensayos-y-modelado/datos) · [Tramos del 28 de noviembre](Ensayos-y-modelado/datos/tramos_PLANTA_20261128.csv) · [Captura](Ensayos-y-modelado/prueba_escalon.py) · [Nota del 18 de noviembre](Ensayos-y-modelado/procedencia_escalon_20261118.md)

### 15. Modelo continuo identificado

**Sistemas de Control II y Aplicación de Técnicas de Control** · Contrastar la respuesta al escalón con las ecuaciones físicas y las matrices. Revisar qué se estima por conteo de pulsos.

[Informe 4](informe_lab04.pdf) · [Análisis](Ensayos-y-modelado/analisis_planta.py) · [Resumen](Ensayos-y-modelado/resumen_escalon.py)

## Para la revisión del grupo

La posición calculada por pulsos limita la identificación del transitorio mecánico. El equipo atribuye los ensayos del 18 de noviembre a la planta real. Los nombres de esos CSV contienen SIMULADO. La nota de procedencia documenta la discrepancia. Para comparar series, conservar fecha, frecuencia y rótulo de origen.

### Ensayos del eje X por fecha

| Frecuencia | 18 de noviembre | 5 de diciembre |
|---|---|---|
| 1000 Hz | [CSV](Ensayos-y-modelado/datos/escalon_X_1000Hz_SIMULADO_20261118_222823.csv) | [CSV](Ensayos-y-modelado/datos/escalon_X_1000Hz_20261205_104205.csv) |
| 2000 Hz | [CSV](Ensayos-y-modelado/datos/escalon_X_2000Hz_SIMULADO_20261118_222849.csv) | [CSV](Ensayos-y-modelado/datos/escalon_X_2000Hz_20261205_104233.csv) |
| 3000 Hz | [CSV](Ensayos-y-modelado/datos/escalon_X_3000Hz_SIMULADO_20261118_222910.csv) | [CSV](Ensayos-y-modelado/datos/escalon_X_3000Hz_20261205_104256.csv) |
| 4000 Hz | [CSV](Ensayos-y-modelado/datos/escalon_X_4000Hz_SIMULADO_20261118_222928.csv) | [CSV](Ensayos-y-modelado/datos/escalon_X_4000Hz_20261205_104316.csv) |

---

[03 · Git y modelo de datos](../../01-Fase-I/Lab-03-Git-y-modelo-ER) · [05 · Gemelo digital y validación de datos](../Lab-05-Gemelo-y-triggers)
