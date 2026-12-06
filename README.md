# Stock KUZA (Android)

App para contar el stock semanal de bebida por lugar (Barra, Barra afuera, Depósito, Cámara)
y pasarlo a la hoja **STOCK BEBIDA** de la planilla `Stock_Semanal_KUZA`.

Es un WebView que carga `app/src/main/assets/index.html`. Todo funciona sin internet y
los conteos quedan guardados en el celular (localStorage), separados por semana.

## Generar el APK

**Opción A — Android Studio:** File → Open → esta carpeta → esperar el sync →
Build → Build App Bundle(s) / APK(s) → Build APK(s).
Queda en `app/build/outputs/apk/debug/app-debug.apk`.

**Opción B — línea de comandos** (con Android SDK instalado y `ANDROID_HOME` seteado):

    ./gradlew assembleDebug

**Opción C — sin instalar nada:** subí la carpeta a un repo de GitHub. El workflow
`.github/workflows/build-apk.yml` compila solo; el APK aparece en la pestaña
Actions → la última corrida → Artifacts → `stock-kuza-apk`.

Para instalarlo, pasá el `.apk` al celular y habilitá "Instalar apps desconocidas".

## Pasar los datos a la planilla

- **Copiar para Sheets**: copia 150 filas × 4 columnas (filas 4 a 153 de la hoja, con
  huecos donde hay encabezados de proveedor). En Sheets, tocá la celda BARRA de la fila 4
  de la semana y pegá. El TOTAL lo sigue calculando la fórmula.
- **Exportar CSV**: `Semana;Fila;Proveedor;Producto;Barra;Barra afuera;Deposito;Camara;Total`,
  separado por `;`, decimales con coma, UTF-8. Se guarda en Descargas y abre Compartir.
  La columna `Fila` es el número de fila en la hoja, así que se puede cruzar con BUSCARV.
- **Importar**: acepta ese mismo CSV (restaura la semana) o las 4 columnas copiadas
  desde Sheets (filas 4 a 153) para traer una semana ya cargada.

## Productos nuevos

Desde Exportar / importar → Productos:
- **Agregar**: nombre, fila de la planilla, proveedor y stock de referencia. Si insertaste una fila en Sheets, las de abajo se corren solas.
- **Quitar**: si también borraste la fila en Sheets, las de abajo suben una.
- **Sincronizar**: pegás la columna A (o A:B) desde la fila 3 y la lista se rehace. Los encabezados tienen que empezar con PROVEEDOR.

Los conteos se guardan por nombre de producto, así que mover filas no los pierde.
