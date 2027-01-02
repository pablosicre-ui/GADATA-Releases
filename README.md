# ![GADATA · Sistema de Información Arqueológica](portada-gadata.svg)

**GADATA reúne el registro, el estudio y la documentación gráfica de los materiales arqueológicos.** Permite conservar la relación entre cada pieza y su contexto, desde el trabajo de campo hasta el inventario, el dibujo y la preparación de láminas.

La aplicación de escritorio guarda el trabajo en la carpeta elegida por el investigador. Funciona sin conexión. Este repositorio distribuye el programa y sus actualizaciones.

## GADATA · 0.21.0.7

**Asa completa** permite trazar un asa íntegra unida a la pared. En **Digitalización → Perfil y eje**, traza el recipiente, confirma el diámetro o pulsa **Sin diámetro** y dibuja el asa. Tras la segunda unión, marca las dos rayitas de corte y cierra la sección exenta. Si falta la sección, puedes omitirla.

Una pieza admite varias asas y cada asa admite varios cortes y secciones. Al mostrar también el alzado se conserva una sola sección por corte. Revisa y guarda en **Lámina individual**.

[Guía de trazado y actualización](desktop/0.21.0.7/README.md)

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

**Si ya utilizas la 0.21.0.1, la 0.21.0.2, la 0.21.0.3, la 0.21.0.4, la 0.21.0.5 o la 0.21.0.6**, abre «Actualizaciones» y pulsa «Comprobar ahora». Cuando aparezca «Lista para el próximo inicio», cierra y vuelve a abrir GADATA. Guarda tu trabajo antes de cerrar. Los cambios que sigan únicamente en memoria se perderán al salir.

### Primera instalación · 0.21.0.1 con actualización a la 0.21.0.7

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
