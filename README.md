# ![GADATA · Sistema de Información Arqueológica](portada-gadata.svg)

**GADATA reúne el registro, el estudio y la documentación gráfica de los materiales arqueológicos.** Permite conservar la relación entre cada pieza y su contexto, desde el trabajo de campo hasta el inventario, el dibujo y la preparación de láminas.

La aplicación de escritorio guarda el trabajo en la carpeta elegida por el investigador. Funciona sin conexión. Este repositorio distribuye el programa y sus actualizaciones.

## GADATA · 0.21.0.11

En **Asa completa** y **Arranque de asa** puedes elegir **Sección**, **Ambos lados** o **Alzado** cuando hay eje. En el asa completa, **Mover sección** permite recolocar el óvalo y sus guiones sin alterar el corte ni la escala.

En **Líneas y cortes**, pulsa **+ Línea horizontal** y señala el asa completa. La línea se ajusta al tramo elegido. Para dibujar una curva, usa **Trazo libre**. Cada detalle queda en el lado donde lo trazas, aunque se vea el asa a ambos lados.

En un **galbo** con diámetro estimado, la horizontal termina en el eje. Para ocultarla, desmarca **Mostrar radio del galbo** en **Perfil y eje**. El dibujo conserva el diámetro, el punto de medida y el alzado.

**Antes de compartir una lámina editable con trazos en el asa**, actualiza los equipos que vayan a editarla a la 0.21.0.11 o posterior.

[Guía de trazos en las asas y radio de los galbos](desktop/0.21.0.11/README.md)

### Autoguardado, borde y medidas de las asas · 0.21.0.10

Puedes abrir **Describir forma** mientras se guarda un cambio anterior en la misma ficha. Al terminar el autoguardado local, la guía conserva lo que estabas describiendo. Pulsa **Aplicar a la ficha** para incorporar esos cambios y comprueba la confirmación en la cabecera.

Si un fragmento conserva **borde y asa**, descríbelos en la misma guía. Al aplicar, confirma la parte que falte en **Parte conservada**. La ficha mantiene las partes ya registradas y guarda la combinación con sus medidas y rasgos.

En **Describir forma → Asas → Sección**, revisa **Medidas en mm**. Si hay una sola asa descrita y un origen verificable, GADATA propone las medidas que faltan. Si hay varias opciones, elige la sección en **Medidas del dibujo** y pulsa **Usar medidas**. Revisa los valores y confirma con **Aplicar a la ficha**. Se respetan las medidas manuales y los textos propios.

Esta actualización afecta al ordenador. La web móvil continúa en Cámara 40.4.

[Guía de guardado y medidas de asas](desktop/0.21.0.10/README.md)

### Fotografías y secciones de asa · 0.21.0.9

En **Sesión fotográfica**, pulsa **Repetir** en la galería o en **Ampliar**. Comprueba la sigla y dispara desde el visor del ordenador. Compara las dos tomas y elige **Usar nueva**, **Conservar anterior** o **Mantener ambas**. En este último caso la nueva se guarda en el lote como adicional de la misma pieza.

**Quitar del lote** retira con confirmación una toma provisional. Puedes seguir fotografiando las demás piezas con el móvil conectado. Las fotografías verificadas se conservan.

**Ajustar A4** permite corregir una provisional desde el original. Marca los centros de los cuatro cuadrados siguiendo la orientación del texto de la plantilla, empieza arriba a la izquierda y avanza en sentido horario. En la plantilla antigua activa **Escala impresa abajo**. Revisa **Ver resultado** antes de pulsar **Aplicar encuadre**. Si falta alguna marca, repite la foto.

**El filtro de la galería solo cambia lo que ves.** Por ejemplo, **Importar 5 archivos · 2 fichas** incluye las dos piezas aunque solo esté visible una. Revisa todas las asignaciones antes de importar.

En **Asa completa**, al marcar el corte puedes buscar el óvalo en la hoja completa si se verifica su posición. Usa **Ver hoja** para localizarlo. Se mantienen los puntos y la escala del perfil.

La actualización afecta al ordenador y mantiene la web Cámara 40.4.

[Guía de fotografía, asas y actualización](desktop/0.21.0.9/README.md)

### Digitalización · 0.21.0.8

En **Digitalización → Perfil y eje**, traza la pared y abre **Asa completa** aunque el eje siga pendiente. GADATA propone el contorno a partir del escaneo y, cuando se distinguen, las dos marcas de corte y la sección. Puedes pulsar **Manual** para retirar la propuesta. Si ya tenías el asa, usa **+ Añadir sección** para conservar el contorno.

**Mover sección** permite arrastrar el óvalo y sus guiones sin alterar el corte ni la escala. Las flechas ajustan la posición en pasos de 0,1 mm. **Posición original** deshace el desplazamiento. Pulsa **Aplicar ajustes**.

En un borde o fondo, pulsa **Usar Ø de la ficha** cuando esté disponible y **Marcar punto**. En un galbo, si vacías la cifra, **Recuperar Ø del galbo** restaura el valor de ese punto durante la sesión. Confirma el eje o elige **Sin diámetro** antes de revisar y guardar en **Lámina individual**.

**Roturas de borde.** Si la tinta sobrepasa el encuentro con la pared interior, revisa la propuesta de la punta B. Al moverla, el tramo recto desde el vértice de la V conserva su forma.

[Guía de trazado y actualización](desktop/0.21.0.8/README.md)

### Estudio de materiales · 0.21.0.6

**Cronología.** En «Tipología y cronología», selecciona un periodo para ver sus siglos. Con «Edad Moderna» se ofrecen inicialmente XV, XVI, XVII y XVIII. Activa «Un solo siglo» y elige una fecha una vez para fijar ambos límites. Los valores antiguos fuera del intervalo quedan visibles.

**Descripción.** La propuesta se actualiza al editar la ficha y conserva el orden de los apartados. Puedes validarla directamente. Los textos personales y validados se conservan.

**Estudio en serie.** Los campos ordinarios se guardan en segundo plano. Al pasar a otra pieza, GADATA comprueba el guardado y mantiene la pestaña. Si la escritura falla, te quedas en la ficha con tus cambios.

[Guía de estudio y actualización](desktop/0.21.0.6/README.md)

### Digitalización · 0.21.0.5

**Galbos.** Marca en la pared el punto donde estimaste el diámetro. La cota parte de esa marca y se guarda con el dibujo. Puedes conservar solo la sección si te falta el diámetro.

**Roturas y asas.** La curva de la pared se calcula hasta la punta de la rotura. En un asa que conserva pared entre dos fracturas, elige el extremo y pulsa **+ Añadir rotura** para marcar ese tramo. La unión discontinua y el corte se editan por separado.

**Fotocomposición.** Coloca una foto en **Interior · izquierda** y otra en **Exterior · derecha**. Ajusta cada una, pulsa **Aplicar al dibujo** y guarda las dos en **Lámina individual**.

[Guía de digitalización de la 0.21.0.5](desktop/0.21.0.5/README.md)

### Cámara y estudio de materiales

**Una sesión de cámara para varias piezas.** En el ordenador, pulsa «Continuar estudio con cámara» para cambiar de ficha. Vuelve al visor con «Revisar fotos» o el botón flotante «Cámara». Si sales por «Volver», también puedes elegir mantener el móvil conectado.

**Cámara 40.4.** Si cambias de aplicación o bloqueas el móvil, vuelve a la misma pestaña. Con el enlace activo, el visor intenta reanudarse solo si vuelves a la misma pieza en dos minutos. Si cambias de pieza durante la pausa o tardas más, comprueba el identificador y pulsa «Reanudar trípode». La toma pendiente conserva su destino.

[Cómo mantener la conexión durante el estudio](desktop/0.21.0.4/README.md)

### Se mantienen los arranques de asa de la 0.21.0.3

**Varios arranques de asa en un perfil.** Si ya tienes trazado el arranque inferior, pulsa «+ Añadir arranque» para incorporar el superior. Puedes detectarlo o marcarlo a mano. Ajusta por separado los contornos, las proyecciones y las vistas. Si la evidencia lo permite, indica que corresponden a una misma asa en «Misma asa que». El tramo perdido queda sin dibujar.

[Cómo añadir, editar y guardar los arranques](desktop/0.21.0.3/README.md)

### Se mantiene la corrección de la 0.21.0.2

**Diámetro y digitalización.** Si corriges el diámetro al dibujar, revisa la lámina y pulsa «Revisar diámetro y guardar». GADATA muestra el valor de la ficha y el del dibujo. Al confirmar, guarda ambos cambios juntos. Si cancelas, el dibujo sigue abierto. En perfiles completos solo cambia la medida elegida, boca o base.

Si cambias el diámetro después de colocar una fotografía, comprueba el encaje en «Color y acabados» y vuelve a aplicar la foto. Se conservan el recorte y los ajustes.

### Cómo actualizar

**Desde las versiones 0.21.0.1 a 0.21.0.10**, abre **Actualizaciones → Comprobar ahora**. Comprueba el guardado de las fichas y guarda los dibujos desde **Lámina individual**. Espera a que lleguen las fotos. Importa las aprobadas o comprueba que has guardado el borrador. Cuando veas **Lista para el próximo inicio**, cierra GADATA y vuelve a abrirla.

### Primera instalación · 0.21.0.1 con actualización a la 0.21.0.11

[Descargar la versión de prueba para Windows y macOS](https://github.com/pablosicre-ui/GADATA-Releases/releases/tag/v0.21.0.1) · [Huellas SHA-256](desktop/0.21.0.1/SHA256SUMS.txt)

| Sistema | Instalación |
| --- | --- |
| Windows 10 y 11 de 64 bits | Ejecuta el instalador x64 y abre GADATA desde Inicio. |
| macOS 12 o posterior | Elige la imagen Apple Silicon o Intel según el procesador que aparece en «Acerca de este Mac». Arrastra GADATA a Aplicaciones y abre la copia instalada. |

El instalador de Windows está pendiente de firma de editor. La aplicación de Mac cuenta con firma ad hoc y está pendiente de notarización por Apple. Si el sistema impide el arranque, mantén sus protecciones activas y conserva la edición anterior.

### Continuar el trabajo

- **Desde la 0.21.0.0 de escritorio**. Guarda una copia integral, cierra Gadata e instala la 0.21.0.1 una vez. Abre tu carpeta desde «Continuar».
- **Desde la edición del navegador**. Guarda el trabajo. Utiliza «Copia local → Crear copia» y espera la verificación. En la aplicación selecciona «Recuperar copia integral», elige esa copia y restaura en otra carpeta. Revisa las fichas, los originales, las láminas y la paleta antes de seguir.
- **Primera base**. Confirma tu nombre de investigador y elige «Crear base local» en una carpeta vacía.

### Actualizaciones automáticas

A partir de la 0.21.0.1, Gadata consulta al abrirse el [canal público](desktop/stable.json) sin pedir cuenta ni token. Comprueba la firma Ed25519 y la integridad del paquete antes de aplicarlo en el siguiente inicio. Puedes pausar y reanudar las actualizaciones en Preferencias. Los cambios del motor de escritorio pueden requerir un nuevo instalador.

El canal de actualizaciones distribuye la aplicación. Tus fichas, documentos y credenciales permanecen en tu equipo. La conexión con Heurist sigue en preparación. Para proteger los datos de las intervenciones, evita publicar copias, imágenes o informes con información privada en este repositorio.
