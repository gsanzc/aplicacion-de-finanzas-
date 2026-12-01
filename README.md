# Mis Finanzas — app Android de finanzas personales

App nativa para registrar, organizar y analizar ingresos y gastos. Funciona 100 % sin conexión
y los datos nunca salen del teléfono salvo cuando tú exportas o compartes un archivo.

## Contenido de la carpeta `entrega/`

| Archivo | Qué es |
|---|---|
| `MisFinanzas-1.0.0.apk` | APK firmado, listo para instalar (1.6 MB, Android 8.0 o superior) |
| `capturas/` | Capturas de las pantallas generadas por las pruebas automáticas |
| `pruebas/ejemplo_exportacion_DATOS_DE_PRUEBA.xlsx` | Excel generado por la prueba automática (datos ficticios de prueba, no reales) |

---

## 1. Instalar la app en tu teléfono

1. Copia `entrega/MisFinanzas-1.0.0.apk` al teléfono (cable USB, Google Drive, WhatsApp a ti mismo, etc.).
2. En el teléfono, abre el archivo desde la app **Archivos** / **Descargas**.
3. Android te pedirá permitir **"Instalar apps desconocidas"** para la app con la que abriste el archivo
   (Archivos, Chrome, Drive…). Actívalo solo para esa app y vuelve atrás.
4. Pulsa **Instalar**. Si aparece Google Play Protect diciendo que no reconoce la app, elige
   **"Instalar de todas formas"** (es normal: la app no está publicada en Play Store).
5. Abre **Mis Finanzas**.

> Para actualizar a una versión nueva, instala el nuevo APK encima: los datos se conservan
> siempre que el APK esté firmado con la misma llave (ver sección 4).

---

## 2. Uso rápido

- **Inicio**: saldo disponible, ingresos/gastos/balance del periodo, gráfico de evolución,
  gastos por categoría y últimos movimientos. Filtros **Día / Semana / Mes / Año / Periodo**
  (con flechas para ir al periodo anterior/siguiente; toca el nombre del periodo para elegir fechas).
- **Registrar gasto** / **Registrar ingreso** (botones en Inicio) o el botón flotante **+**.
- **Movimientos**: historial cronológico con buscador y filtros por tipo, categoría y fechas.
  Toca un movimiento para editarlo; menú ⋮ para editar o eliminar (siempre pide confirmación).
- **Estadísticas**: tasa de ahorro, gasto promedio diario, distribución por categorías,
  gastos más grandes y balance de los últimos 12 meses.
- **Configuración**: tema claro/oscuro, categorías, exportar a Excel y copias de seguridad.

### Exportar a Excel
Botón **EXPORTAR A EXCEL** (en Inicio, Movimientos y Configuración). Eliges:
- *Periodo seleccionado*, *Todos los registros* u *Otro periodo*.
- **Guardar en el teléfono** (eliges carpeta, p. ej. Descargas) o **Compartir** (WhatsApp, correo…).

El archivo `.xlsx` es un libro de Excel real (no CSV) con 4 hojas:
**RESUMEN** (totales, balance, ahorro neto, tasa de ahorro, gastos/ingresos por categoría),
**GASTOS**, **INGRESOS** y **BALANCE MENSUAL**. Los montos son numéricos con formato `S/ #,##0.00`,
las fechas son fechas de Excel (`dd/mm/aaaa`), los encabezados están fijos y con autofiltro.

### Copias de seguridad
Configuración → **Crear copia de seguridad** genera un archivo `.json` con todo.
Guárdalo fuera del teléfono (Drive, PC). **Restaurar** añade los datos del archivo sin duplicar
los movimientos que ya existen (puedes restaurar varias veces sin riesgo).

> Importante: desinstalar la app borra sus datos. Haz una copia de seguridad antes de cambiar
> de teléfono o desinstalar.

---

## 3. Arquitectura y decisiones técnicas

- **Kotlin + Jetpack Compose + Material Design 3**, arquitectura **MVVM**
  (ViewModels con `StateFlow`; inyección de dependencias manual en `AppContainer`).
- **Room** (SQLite) para la base de datos local:
  - Montos en céntimos (`Long`) para evitar errores de redondeo.
  - Fechas como día (`epochDay`), sin problemas de zona horaria.
  - `uuid` único por movimiento (evita duplicados al restaurar copias).
  - Aviso de duplicado si registras un movimiento idéntico (mismo tipo, monto, fecha, categoría y nota).
  - Categorías con nombre único por tipo; al borrar una categoría sus movimientos quedan como "Sin categoría".
- **Excel**: generador `.xlsx` propio (`export/XlsxWriter.kt`, formato OOXML) en lugar de Apache POI,
  que en Android pesa ~15 MB, es lento y tiene incompatibilidades. Así el APK pesa 1.6 MB y la
  exportación funciona sin Internet.
- **Gráficos** dibujados con Canvas de Compose (sin librerías externas).
- **Privacidad**: sin permiso de Internet ni de almacenamiento; `allowBackup=false` y reglas que
  excluyen los datos de la copia automática en la nube; los archivos se guardan con el selector del sistema.

```
app/src/main/java/com/misfinanzas/app/
├── data/          Room (entidades, DAOs, base de datos), repositorio, preferencias
├── domain/        Dinero, periodos y cálculos estadísticos (lógica pura)
├── export/        Generador XLSX y reporte de 4 hojas
├── backup/        Copias de seguridad JSON
└── ui/            Pantallas Compose, ViewModels, tema, componentes y gráficos
```

---

## 4. Generar un APK nuevo (después de hacer cambios)

Herramientas ya instaladas en `C:\Users\gerar\android-toolchain` (JDK 17 + Android SDK 35).
En PowerShell, dentro de la carpeta del proyecto:

```powershell
$env:JAVA_HOME = 'C:\Users\gerar\android-toolchain\jdk17'
.\gradlew.bat testDebugUnitTest assembleRelease
```

El APK queda en `app\build\outputs\apk\release\app-release.apk`.

Antes de publicar una versión nueva, sube `versionCode` (y `versionName`) en `app/build.gradle.kts`.

**Llave de firma** — `keystore/misfinanzas-release.jks` y su contraseña en `keystore.properties`.
Haz una copia de ambos archivos en un lugar seguro. Si los pierdes, no podrás actualizar la app
instalada (tendrías que desinstalarla y perder los datos que no estén respaldados).
No compartas estos archivos.

También puedes abrir la carpeta del proyecto con **Android Studio** y usar *Build → Generate Signed APK*.

---

## 5. Pruebas automáticas

`.\gradlew.bat testDebugUnitTest` ejecuta 25 pruebas (en el PC, con Robolectric):

| Prueba | Qué verifica |
|---|---|
| `MoneyTest`, `PeriodTest`, `StatsTest` | Validación de montos, formatos, periodos, totales, categorías y agrupación mensual |
| `RepositoryTest` | Base de datos: registrar, editar, eliminar, saldo, duplicados, categorías, copias de seguridad |
| `ExcelExportTest` | Archivo `.xlsx` real: 4 hojas, XML válido, montos numéricos, fechas como fecha, periodo seleccionado, base vacía |
| `UiFlowTest` | Interfaz completa: registrar gasto → editar → eliminar con confirmación; ingreso desde "+"; validación de campos; aviso de duplicados |
| `CategoriesUiTest` | Crear y eliminar categorías desde la interfaz |
| `ScreenshotTest` | Genera las capturas de `entrega/capturas` |

El informe se abre en `app\build\reports\tests\testDebugUnitTest\index.html`.
