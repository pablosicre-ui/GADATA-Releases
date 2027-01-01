# ![GADATA · Sistema de Información Arqueológica](portada-gadata.svg)

**GADATA reúne el registro, el estudio y la documentación gráfica de los materiales arqueológicos.** Permite conservar la relación entre cada pieza y su contexto, desde el trabajo de campo hasta el inventario, el dibujo y la preparación de láminas.

La aplicación de escritorio guarda el trabajo en la carpeta elegida por el investigador. Funciona sin conexión. Este repositorio distribuye el programa y sus actualizaciones.

## Gadata Desktop · 0.21.0.1

[Descargar la versión de prueba para Windows y macOS](https://github.com/pablosicre-ui/GADATA-Releases/releases/tag/v0.21.0.1) · [Huellas SHA-256](desktop/0.21.0.1/SHA256SUMS.txt)

| Sistema | Instalación |
| --- | --- |
| Windows 10 y 11 de 64 bits | Ejecuta el instalador x64 y abre GADATA Desktop desde Inicio. |
| macOS 12 o posterior | Elige la imagen Apple Silicon o Intel según el procesador que aparece en «Acerca de este Mac». Arrastra GADATA a Aplicaciones y abre la copia instalada. |

El instalador de Windows está pendiente de firma de editor. La aplicación de Mac cuenta con firma ad hoc y está pendiente de notarización por Apple. Si el sistema impide el arranque, mantén sus protecciones activas y conserva la edición anterior.

### Continuar el trabajo

- **Desde la 0.21.0.0 de escritorio**. Guarda una copia integral, cierra Gadata e instala esta versión una vez. Abre tu carpeta desde «Continuar».
- **Desde la edición del navegador**. Guarda el trabajo. Utiliza «Copia local → Crear copia» y espera la verificación. En Desktop selecciona «Recuperar copia integral», elige esa copia y restaura en otra carpeta. Revisa las fichas, los originales, las láminas y la paleta antes de seguir.
- **Primera base**. Confirma tu nombre de investigador y elige «Crear base local» en una carpeta vacía.

### Actualizaciones automáticas

A partir de la 0.21.0.1, Gadata consulta al abrirse el [canal público](desktop/stable.json) sin pedir cuenta ni token. Comprueba la firma Ed25519 y la integridad del paquete antes de aplicarlo en el siguiente inicio. Puedes pausar y reanudar las actualizaciones en Preferencias. Los cambios del motor de escritorio pueden requerir un nuevo instalador.

El canal de actualizaciones distribuye la aplicación. Tus fichas, documentos y credenciales permanecen en tu equipo. La conexión con Heurist sigue en preparación. Para proteger los datos de las intervenciones, evita publicar copias, imágenes o informes con información privada en este repositorio.
