# Cómo aportar a la copia del equipo

Trabaja en una rama de machicado7359roman/Brazo-4GDL-Equipo. Comprueba que la solicitud de cambios tenga como destino esta misma copia.

## 1. Dónde guardar cada archivo

- En cada laboratorio guarda la guía, el informe y el PDF de logros junto a la bitácora. Coloca los archivos editables, programas y mediciones en su subcarpeta temática.
- En [Fase I](../01-Fase-I) están la auditoría, los planos, las interfaces y el modelo de datos.
- En [Fase II](../02-Fase-II) están los ensayos, el esquema SQL, la simulación y las pruebas de triggers.
- En [Fase III](../03-Fase-III) están las pruebas de control, LQR, permisos, comunicaciones y cierre.
- Usa [Planta](../04-Planta) para el modelo y las fichas físicas. Guarda la aplicación compartida en [Gemelo y PLC](../05-Gemelo-y-PLC).
- Edita los informes en [desarrollo/fuentes](desarrollo/fuentes). Para regenerar un informe desde la raíz usa por ejemplo 'python 06-Equipo/desarrollo/compilar_documentos.py lab04'.
- La página usa las rutas públicas de [rutas.json](../07-Web/rutas.json). Para publicar un archivo nuevo fuera de las carpetas contempladas, añade su correspondencia allí y prueba el catálogo con npm run build.

## 2. Nombres de archivo

- **Sin tildes, sin ñ y sin espacios.** Usar `_` o `-`: `informe_2_modelado.pdf`, no `Informe 2 Modelado (final).pdf`.
- En minúsculas.
- Versiones con número, no con "final": `brazo_pid_v2.dwg`.
- La página asigna el archivo a un subsistema si el nombre o la carpeta contiene:

  | Subsistema | Palabras |
  |---|---|
  | Ejes X-Y | `motor_xy`, `eje_x`, `eje_y`, `final_de_carrera` |
  | Eje Z | `motor_z`, `eje_z`, `sensor_inductivo` |
  | Garra | `garra`, `efector`, `solenoide` |
  | Potencia y mando | `driver`, `fuente`, `disyuntor`, `rele_`, `botonera` |
  | PLC S7-200 | `plc`, `s7-200`, `map_serv`, y los `.mwp` / `.awl` |
  | Datos y HMI | `database`, `hmi`, `interfaz`, `mockup`, `scada`, `.sql` |

- Y lo clasifica por la carpeta y el nombre: `guia` → Guías, carpeta `electrico` → Planos eléctricos, carpeta `pid` o `p&id` en el nombre → P&ID, `mockup` → Mockups.

## 3. Subir archivos

**Desde la web de GitHub** (lo más simple):

1. Entrar a la carpeta en GitHub.
2. **Add file → Upload files**, arrastrar los archivos.
3. Escribir un mensaje que diga qué se sube (`Informe 2 de laboratorio`) y **Commit changes** en `main`.

**Desde la terminal:**

```bash
git pull
git add 01-Fase-I/Lab-02-Planos-e-interfaces/informe_lab02.pdf
git commit -m "Informe 2: modelado del brazo"
git push
```

Siempre hacer `git pull` antes de empezar, para no pisar el trabajo de otros.

La página se actualiza sola en uno o dos minutos (el estado del despliegue de Cloudflare aparece junto al commit en GitHub).

## 4. Títulos y descripciones (`07-Web/config/archivos.json`)

Sin configurar nada, la página usa el nombre del archivo como título. Para ponerle un título y una descripción:

```json
"documentos/laboratorios/lab02_planos_e_interfaces/informe_lab02.pdf": {
  "titulo": "Informe 2 - Modelado del brazo",
  "descripcion": "Cinemática directa e inversa y función de transferencia de los ejes.",
  "subsistemas": [1, 2]
}
```

- `subsistemas`: 1 Ejes X-Y, 2 Eje Z, 3 Garra, 4 Potencia y mando, 5 PLC S7-200, 6 Datos y HMI.
- Una clave que termina en `/` se aplica a todos los archivos de esa carpeta.
- `"categoria"` fuerza la categoría: `guia`, `informe`, `pid`, `electrico`, `plano`, `mockup`, `diagrama`, `modelo3d`, `datasheet`, `manual`, `normativa`, `plantilla`, `presentacion`, `datos`, `programa`, `basedatos`.
- `"oculto": true` lo saca de las listas (sigue en el explorador de carpetas).
- `"orden"`: un número menor aparece primero.

Cuidado con las comas: si el JSON queda mal escrito, la página no se actualiza y el error aparece en el registro del despliegue en Cloudflare (y junto al commit en GitHub). Se puede revisar en https://jsonlint.com.

## 5. Videos (`07-Web/config/videos.json`)

Los videos pesan demasiado para el repositorio (GitHub rechaza archivos de más de 100 MB). Subirlos a YouTube como **no listados** y agregarlos así:

```json
{
  "videos": [
    {
      "titulo": "Prueba de referencia del eje Z",
      "url": "https://www.youtube.com/watch?v=XXXXXXXXXXX",
      "semestre": "2026_II",
      "subsistemas": [2]
    }
  ]
}
```

## 6. Cinemática y modelo 3D

Las medidas del brazo y la cinemática están en `07-Web/web/js/cinematica.js` (bloque `PARAMETROS`).
Los valores marcados `SUPUESTO` todavía no se midieron en la planta. Al cambiar uno, actualizar lo que
depende de él:

```bash
node 04-Planta/modelo-3d/generar_modelo.js
node 04-Planta/modelo-3d/cinematica/pruebas_cinematica.js
python3 04-Planta/modelo-3d/cinematica/graficas_cinematica.py
```

- No editar a mano `brazo_xk-js1-1.glb` ni `parametros.json`: se generan.
- Si una medida deja de ser `SUPUESTO`, poner en el comentario de dónde sale (boceto, foto o medición) y
  quitarla de la lista `SUPUESTOS` del mismo archivo.
- Las librerías externas de la página se cargan solo desde CDN y con versión fija (por ejemplo
  `three@0.160.0`).

## 7. Semestres y equipo (`07-Web/config/semestres.json`)

Ahí va el resumen de cada semestre, el docente y los integrantes de cada grupo. Se muestran en la página y conviene actualizarlo al empezar cada gestión.
