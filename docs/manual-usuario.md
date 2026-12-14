# Manual de usuario

## Sistema de Gestión de Stock de Materiales

**GRUPO FALPAT SRL**  
*Un socio confiable en tu obra*

**Edición:** 1.0 · **Fecha:** 13 de noviembre de 2026  
**Destinatarios:** personal que registra, consulta o analiza movimientos de materiales.

---

## Índice

1. [Presentación](#1-presentación)
2. [Acceso y navegación](#2-acceso-y-navegación)
3. [Conceptos y datos de un movimiento](#3-conceptos-y-datos-de-un-movimiento)
4. [Registrar una entrada o una salida manual](#4-registrar-una-entrada-o-una-salida-manual)
5. [Consultar y mantener los movimientos](#5-consultar-y-mantener-los-movimientos)
6. [Cargar remitos PDF en el histórico compartido](#6-cargar-remitos-pdf-en-el-histórico-compartido)
7. [Importar movimientos desde Excel](#7-importar-movimientos-desde-excel)
8. [Consultar reportes e informes](#8-consultar-reportes-e-informes)
9. [Mensajes y situaciones frecuentes](#9-mensajes-y-situaciones-frecuentes)
10. [Buenas prácticas y lista de control](#10-buenas-prácticas-y-lista-de-control)
11. [Información institucional](#11-información-institucional)

---

## 1. Presentación

El Sistema de Gestión de Stock de Materiales permite registrar y consultar
entradas y salidas, organizar movimientos por producto y centro de distribución,
leer remitos PDF para incorporarlos al histórico compartido e importar
movimientos desde planillas Excel. También ofrece reportes operativos e
informes gerenciales.

### Dos destinos distintos para los datos

Antes de operar, identifique qué necesita actualizar:

| Opción | Qué actualiza | Cuándo usarla |
|---|---|---|
| **Inicio / registro manual** | La base de movimientos de la aplicación | Para registrar o corregir un movimiento individual. |
| **Cargar Entrada · PDF** | `STOCK\Salida\Stock-Historico.xlsx` y la carpeta `STOCK\procesados` | Para leer remitos PDF de Entrada y archivarlos en el histórico compartido. |
| **Importar Excel** | La base de movimientos de la aplicación | Para incorporar en bloque filas de una planilla a la aplicación. |

**Importante:** importar un Excel en la aplicación no modifica
`Stock-Historico.xlsx`. Del mismo modo, cargar remitos desde PDF al histórico
compartido no agrega por sí solo esos movimientos a la base que alimenta Inicio,
Reportes e Informes.

---

## 2. Acceso y navegación

Abra la dirección del sistema habilitada por la empresa. El menú lateral se
organiza en tres grupos:

### Operación

- **Inicio:** resumen, accesos de registro y tabla de movimientos.
- **Cargar Entrada · PDF:** lectura y archivo de remitos de Entrada.
- **Registrar Entrada manual** y **Registrar Salida manual:** alta individual.
- **Movimientos:** acceso directo a la tabla del Inicio.

### Importación

- **Importar Excel:** incorporación masiva de filas a la base de la aplicación.

### Análisis

- **Reportes:** resumen operativo de entradas, salidas y balance por producto.
- **Informes:** informes gerenciales y exportación a Excel o PDF.

El menú lateral puede contraerse para ampliar el área de trabajo. En las
pantallas que muestran datos, **Actualizar** vuelve a consultar la información.
Si el sistema indica que no hay conexión o que no pudo leer los datos, no dé por
guardada una operación hasta comprobar el mensaje de resultado.

---

## 3. Conceptos y datos de un movimiento

- **Entrada:** ingreso de material a un centro. Se registra con los datos del
  proveedor y del remito correspondiente.
- **Salida:** despacho de material desde un centro hacia un cliente.
- **Centro de Distribución:** instalación asociada al movimiento. El formulario
  manual permite seleccionar **Campana** o **Lujan**.
- **Peso (Proveedor):** peso declarado por el proveedor; se solicita para las
  Entradas.
- **Peso (Balanza):** peso registrado en la balanza. Es el valor que utiliza el
  sistema para calcular los totales y balances de toneladas.
- **Nro. remito (FALPAT):** número del remito de FALPAT.
- **Nro. remito (Proveedor):** número de referencia del proveedor para una
  Entrada.

Los materiales a granel se expresan habitualmente en toneladas (`tn`). Otros
productos pueden usar unidades distintas, como `u`, `bolsas` o `tambores`. No
compare ni sume unidades diferentes como si fueran toneladas.

---

## 4. Registrar una entrada o una salida manual

1. En **Inicio**, elija **Entrada manual** o **Registrar salida**. También puede
   usar la opción equivalente del menú lateral.
2. En **Tipo de movimiento**, confirme **Entrada** o **Salida**. El tipo
   determina qué campos se solicitan.
3. Complete los datos del producto y del movimiento según la documentación que
   respalda la operación.
4. Revise cuidadosamente fechas, remitos, pesos, patente, chofer y contraparte.
5. Seleccione **Guardar registro**. Si falta un dato obligatorio, el formulario
   lo señalará y no guardará hasta que se complete.

### Campos obligatorios comunes

| Campo | Qué informar |
|---|---|
| **Producto** | Descripción del material o artículo. |
| **Fecha remito (FALPAT)** | Fecha del movimiento indicada por el remito de FALPAT. |
| **Patente** | Patente correspondiente al vehículo. |
| **Chofer** | Nombre del chofer. |
| **Nro. remito (FALPAT)** | Número del remito de FALPAT. |
| **Peso (Balanza)** | Cantidad registrada en balanza, con su unidad. |
| **Centro de Distribución** | Campana o Lujan, según corresponda. |

El **Código de producto** es opcional. Si el producto corresponde al catálogo,
al seleccionarlo el sistema puede completar el código automáticamente. Para el
campo Peso (Balanza), se puede escribir el número y el sistema agrega la unidad
del catálogo cuando está disponible.

### Datos adicionales según el tipo

| Entrada | Salida |
|---|---|
| **Nro. remito (Proveedor)**: obligatorio. | No se solicita. |
| **Peso (Proveedor)**: obligatorio. | No se solicita. |
| **Proveedor**: obligatorio. | **Cliente**: obligatorio. |

### Sugerencias y autocompletado

Patente, chofer, producto, proveedor, cliente y peso pueden mostrar sugerencias
de los datos existentes. Escriba parte del valor para filtrar la lista o elija
una opción. Las sugerencias ayudan a mantener nombres consistentes, pero no
sustituyen la verificación contra el remito.

Cuando una patente tiene un único chofer asociado —o un chofer tiene una única
patente asociada— el campo relacionado puede completarse automáticamente. Si
existen varias asociaciones, el sistema no elige una por su cuenta: confirme
los datos con el documento antes de guardar.

### Editar o cancelar

- Para salir sin guardar, elija **Cancelar** o cierre el formulario.
- Para editar un movimiento existente, use **Editar** en el navegador de
  movimientos o en la fila correspondiente, modifique los datos y elija
  **Guardar cambios**.
- Guarde solo los cambios verificados contra la documentación de respaldo.

---

## 5. Consultar y mantener los movimientos

La sección **Inicio** presenta indicadores de cantidad de Entradas, Salidas y
movimientos totales, además de un navegador para recorrer registros.

### Buscar y filtrar

En **Movimientos** puede:

- Elegir **Todos**, **Entradas** o **Salidas**.
- Buscar por texto.
- Filtrar por mes y año.
- Usar **Limpiar** para quitar los filtros activos.
- Ordenar la tabla seleccionando el encabezado de una columna.
- Cambiar la cantidad de filas por página a 50, 100, 250 o **Todo**.
- Desplazarse horizontalmente para consultar todas las columnas.

La tabla incluye producto, código, fecha, tipo de movimiento, patente, chofer,
remitos, proveedor o cliente, pesos y centro. El navegador permite avanzar por
los movimientos y abrir un registro para editarlo.

### Eliminar un movimiento

Eliminar un registro es una acción irreversible desde la aplicación. Use
**Eliminar** únicamente cuando haya confirmado que se trata del registro
correcto y que corresponde quitarlo. El sistema solicita una confirmación antes
de continuar. Si tiene dudas, cancele y consulte al responsable.

---

## 6. Cargar remitos PDF en el histórico compartido

Este procedimiento incorpora **Entradas** al Excel histórico de la carpeta
compartida y archiva sus PDF. No actualiza la base de movimientos de la
aplicación.

### Antes de empezar

- Use **Chrome** o **Microsoft Edge** en una PC con acceso a la carpeta
  compartida.
- Tenga a mano la carpeta **STOCK**, que contiene `Entrada`, `Salida` y
  `procesados`.
- Solicite al navegador permiso de lectura y escritura para la carpeta.
- Cierre `Stock-Historico.xlsx` si está abierto en Excel; el archivo debe estar
  disponible para que el navegador lo actualice.
- Trabaje únicamente con documentos y movimientos que pueda identificar.

### Procedimiento

1. Abra **Cargar Entrada · PDF**.
2. En **Elegir carpeta STOCK**, seleccione la carpeta compartida correcta y
   conceda el permiso solicitado. Compruebe que la pantalla identifica la
   carpeta y muestra cuántos registros existen en el histórico.
3. Seleccione el **Centro** que corresponda y, en **Carga**, elija **Entrada**.
   La lectura de remitos **Salida no está habilitada** en este circuito.
4. Pulse **Leer PDFs de Entrada**. Espere a que finalice el reconocimiento.
   También se pueden agregar archivos PDF mediante el área de selección o
   arrastrándolos a la pantalla; para incorporar al histórico, confirme siempre
   que está trabajando con la carpeta STOCK correcta.
5. Revise **cada fila contra el PDF original**. Para abrir el documento, use el
   enlace PDF o seleccione el dato marcado. Corrija lecturas incorrectas y
   elimine de la tanda los archivos que no correspondan.
6. Preste especial atención a los campos señalados para revisión. No dé por
   válido un dato solo porque parezca razonable: verifique proveedor, número de
   remito, fecha, razón social, material, pesos, chofer y patente en el
   documento.
7. Resuelva todos los errores y observaciones. La pantalla no habilita la
   confirmación visual mientras haya campos pendientes o errores de lectura.
8. Marque **Confirmo que revisé cada registro contra su PDF original** solo
   después de revisar toda la tanda. Si luego edita o elimina una fila, deberá
   volver a confirmar la revisión.
9. Compruebe nuevamente la carpeta, el centro, que la carga sea **Entrada** y
   que el resumen de nuevos y repetidos sea coherente. Pulse **Guardar en
   histórico** y confirme el mensaje adicional.
10. Espere el resultado. La pantalla informa cuántas filas se agregaron, cuántas
    se omitieron por repetidas y cuántos PDF se archivaron.

### Qué ocurre al guardar

- Las filas nuevas se agregan a
  `STOCK\Salida\Stock-Historico.xlsx`.
- Los registros repetidos se omiten del Excel. La verificación de duplicados
  utiliza proveedor y número de remito.
- Los PDF de la tanda se trasladan de `Entrada` a `procesados`, incluso cuando
  el remito ya estaba en el histórico.
- Esta acción no modifica los movimientos que aparecen en la base de la
  aplicación.

### Si el resultado no es claro

Los archivos seleccionados y la revisión de la tanda están asociados a la
pestaña del navegador. **No cierre la pestaña ni la actualice con F5** hasta
haber verificado el resultado. Si aparece un error o no coincide el resumen:

1. No vuelva a guardar ni vuelva a procesar la tanda a ciegas.
2. Lea el detalle del mensaje y conserve la pestaña abierta.
3. Verifique primero el Excel histórico y la carpeta `procesados`.
4. Si no puede confirmar qué se guardó o archivó, deténgase y consulte al
   responsable antes de reintentar.

---

## 7. Importar movimientos desde Excel

**Importar Excel** agrega filas nuevas a la base de movimientos de la
aplicación. Acepta las plantillas de Entradas y Salidas, planillas compatibles
y el archivo `Stock-Historico.xlsx`. El Excel no se modifica.

### Preparar el archivo

- Descargue la plantilla correspondiente desde la pantalla.
- Complete la hoja de carga siguiendo el ejemplo y las indicaciones incluidas
  en la propia plantilla.
- La aplicación lee la **primera hoja** del archivo.
- Para el formato de movimientos, las columnas habituales son `REMITOS`,
  `OBSERVACION`, `FECHA`, `CODIGO DEL PRODUCTO`, `DESCRIPCION` y `CANTIDAD KG`.
  Puede reconocer también `NETO`, `CHOFER`, `PAT. CHASIS` y `RAZON SOCIAL` cuando
  están presentes.
- En Entradas, `OBSERVACION` corresponde al proveedor y `REMITOS` al remito del
  proveedor. En Salidas, `OBSERVACION` corresponde al cliente y `REMITOS` al
  remito de FALPAT.
- Si usa `Stock-Historico.xlsx`, la columna **Carga** identifica el tipo de
  movimiento y los pesos expresados en kg se convierten a toneladas.

### Importar paso a paso

1. Abra **Importar Excel**.
2. Seleccione **Entradas** o **Salidas**. Verifique que coincida con el
   contenido del archivo.
3. Seleccione la plantilla o archivo `.xlsx` / `.xls`.
4. Revise el análisis que presenta la pantalla:
   - **Filas leídas:** filas reconocidas.
   - **Nuevas:** filas que podrían agregarse.
   - **Ya cargadas:** duplicados que se omitirán sin cambiar los datos
     existentes.
   - **Con error:** filas que no pudieron interpretarse o validar.
5. Revise el resumen por producto y las filas nuevas mostradas. Corrija los
   errores en la planilla original y vuelva a seleccionarla si es necesario.
6. Cuando el análisis sea correcto, elija **Importar**. Si no hay filas nuevas,
   el botón no permite realizar una importación vacía.
7. Confirme el resultado de la operación: cantidad guardada, repetidos
   ignorados y total informado en la base.

La detección de duplicados usa el tipo de movimiento, proveedor o cliente y
número de remito cuando está disponible. Si falta el número, se comparan los
demás datos. Los registros existentes no se actualizan desde la planilla.

---

## 8. Consultar reportes e informes

Los análisis se calculan a partir de los movimientos que ya están cargados en
la base de la aplicación. Los pesos se toman del campo **Peso (Balanza)** y los
totales de toneladas no mezclan unidades diferentes.

### Reportes

En **Reportes** puede consultar un resumen por producto con cantidad de viajes,
toneladas de Entrada, toneladas de Salida y balance. Filtre por producto, planta,
tipo de movimiento, proveedor o cliente y período. Los accesos rápidos permiten
ver hoy, los últimos siete días, el mes actual o todo el período. Seleccione el
nombre del producto para ordenar la tabla; **Limpiar filtros** restablece la
consulta.

El balance mostrado es **Entradas menos Salidas** para el conjunto de datos y
filtros seleccionados. No representa por sí solo una medición física del
inventario.

### Informes

En **Informes**, seleccione el tipo que necesita:

- **Informe General:** cinco secciones: Ventas (Salidas), Entradas, Stock a la
  fecha por material, Evolución mensual de los últimos 12 meses y Alertas de
  stock.
- **Entradas** o **Salidas:** detalle de los movimientos del tipo seleccionado.
- **Movimientos:** detalle de ambos tipos.
- **Stock por planta:** entradas, salidas y stock calculado por centro.

Use los filtros disponibles para tipo, producto, planta, proveedor/cliente y
período. En el **Informe General**, Ventas y Entradas tienen filtros de período
independientes dentro de cada sección. En cambio, Stock a la fecha y Evolución
mensual se calculan con el historial completo cargado, sin limitarse al período
elegido para Ventas o Entradas.

Los botones **Excel** y **PDF** descargan el informe seleccionado con los
filtros aplicados. El Informe General se exporta como un libro Excel de cinco
hojas o como un PDF con carátula y secciones.

**Interpretación:** un stock negativo o una alerta significa que, de acuerdo
con los movimientos registrados, las salidas superan las entradas para ese
producto. Verifique que los movimientos estén completos y correctamente
clasificados antes de usar ese resultado como inventario físico.

---

## 9. Mensajes y situaciones frecuentes

| Situación | Qué hacer |
|---|---|
| No aparecen movimientos o la tabla queda vacía | Quite los filtros con **Limpiar** y pulse **Actualizar**. Compruebe también el período y el tipo seleccionados. |
| El sistema informa que no pudo conectar o leer los datos | No repita de inmediato un guardado. Compruebe la conexión y, si el problema continúa, informe al responsable del sistema. |
| Un dato del PDF aparece marcado o como `N/D` | Abra el PDF original, confirme el valor y corrija la fila. No suponga el dato ni complete información por aproximación. |
| La carpeta STOCK no se puede seleccionar | Confirme que usa Chrome o Edge, que tiene acceso a la carpeta compartida y que eligió la carpeta que contiene `Entrada`, `Salida` y `procesados`. |
| Una importación muestra duplicados | Esas filas se omiten sin reemplazar los registros existentes. Revise que tipo, proveedor/cliente y remito correspondan a la operación. |
| El resultado del guardado en el histórico no coincide con lo esperado | Mantenga abierta la pestaña; verifique Excel y `procesados` antes de reintentar. |
| Hay varias patentes posibles para un chofer | Confirme la patente en el remito o con el responsable. El autocompletado no resuelve asociaciones ambiguas. |

---

## 10. Buenas prácticas y lista de control

### Antes de guardar un movimiento individual

- [ ] Seleccione el tipo correcto: Entrada o Salida.
- [ ] Verifique fecha, producto, centro y número de remito.
- [ ] Confirme patente, chofer y contraparte en el documento.
- [ ] Ingrese el peso de balanza con la unidad correspondiente.
- [ ] Revise los campos obligatorios y el resumen antes de guardar.

### Antes de incorporar una tanda de PDF

- [ ] Seleccione la carpeta STOCK correcta y confirme el histórico leído.
- [ ] Seleccione el centro y **Entrada**.
- [ ] Revise cada fila contra su PDF original.
- [ ] Resuelva observaciones y errores; no deben quedar datos dudosos.
- [ ] Confirme la revisión visual solo después de comprobar todos los registros.
- [ ] Verifique nuevos y repetidos antes de guardar.
- [ ] Después del guardado, contraste el resumen y los archivos archivados.

### Antes de importar una planilla

- [ ] Seleccione el tipo de carga que coincide con la planilla.
- [ ] Revise que se use la hoja y las columnas esperadas.
- [ ] Analice filas nuevas, duplicados y errores.
- [ ] Confirme que el destino deseado es la base de la aplicación, no el Excel
  histórico compartido.

Si una operación o coincidencia es ambigua, hay información inesperada o no se
puede verificar qué se guardó, **deténgase y consulte al responsable**. No
seleccione registros al azar ni repita una escritura sin verificar primero el
resultado anterior.

---

## 11. Información institucional

GRUPO FALPAT SRL se presenta como una empresa dedicada a la fabricación,
industrialización y comercialización de hormigones para la construcción. Su
propuesta institucional, bajo el lema **«Un socio confiable en tu obra»**,
destaca el acompañamiento técnico y logístico y el objetivo de apoyar el éxito
de cada obra de principio a fin.

### Productos y soluciones mencionados por la empresa

- **Hormigón proyectado:** aplicación neumática o hidráulica sobre superficies;
  entre sus usos se mencionan las piletas.
- **Mortero RDC:** relleno de densidad controlada para rellenar espacios y
  proporcionar soporte estructural.
- **Hormigón Fast Track:** solución para proyectos que requieren habilitación
  rápida, con habilitación indicada entre 12 y 24 horas; la empresa menciona
  aplicaciones en aeropuertos, pavimentos, carreteras y áreas de maniobra.
- **Hormigón para pavimentos:** diseñado considerando resistencia, durabilidad
  y textura.
- **Bloques de hormigón:** solución modular para estructuras temporales o
  permanentes. El sitio publica medidas de 1,60 × 80 × 80 y un peso de
  2.400 kg; no especifica la unidad de esas medidas en el texto consultado.

### Servicios publicados

- Servicio postventa y servicio de laboratorio.
- Alquiler de mixers y de bombas pluma y de arrastre.
- Servicio de carga en planta.

**Ubicación publicada:** Ruta 6 y 34 km 156, Luján, Provincia de Buenos Aires,
Argentina.  
**Sitio institucional:** [hormigon.grupofalpat.com.ar](https://hormigon.grupofalpat.com.ar/)

La información institucional de esta sección se basa en el sitio público de la
empresa. Para teléfonos, correo electrónico, CUIT, horarios u otros datos de
contacto, consulte los canales institucionales vigentes; este manual no los
infiere ni los reemplaza.
