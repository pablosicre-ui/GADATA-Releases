# GADATA 0.21.0.10 · Autoguardado, borde y medidas de las asas

2 de enero de 2027 · Windows x64 y macOS Intel y Apple Silicon

## Antes de reiniciar

**Desde las versiones 0.21.0.1 a 0.21.0.9**, abre **Actualizaciones → Comprobar ahora**. Comprueba el guardado de las fichas y guarda los dibujos desde **Lámina individual**. Espera a que lleguen las fotos. Importa las aprobadas o comprueba que has guardado el borrador. Cuando veas **Lista para el próximo inicio**, cierra GADATA y vuelve a abrirla.

Confirma la versión 0.21.0.10 al abrir tu carpeta habitual. Si guardaste un borrador de fotografías, usa **Fotografías y escaneos → Recuperar borrador** en el mismo equipo. Revisa los recuentos y las asignaciones antes de importar. La web móvil continúa en Cámara 40.4.

## Cómo saber si se ha guardado la ficha

En **Estudio detallado**, con **Mi perfil → Preferencias de usuario → Borradores locales automáticos** activado, los cambios ordinarios se guardan tras unos tres segundos de pausa.

- Puedes abrir **Describir forma** mientras termina de guardarse un cambio anterior, por ejemplo una fecha. La guía conserva tu edición cuando se confirma esa escritura en la misma ficha.
- La indicación **Guardado** con hora que aparece antes de aplicar la guía corresponde a los cambios anteriores. Pulsa **Aplicar a la ficha** para incorporar la descripción, las partes y las medidas. Espera la nueva confirmación antes de cerrar la aplicación.
- Para pasar a otra pieza, utiliza **Anterior**, **Siguiente** o **Ir a ficha**. GADATA comprueba la escritura pendiente. Si aparece un aviso, revisa la ficha actual. Cuando haya cambios que requieran confirmación manual, pulsa **Guardar**. Es el caso de las retiradas de partes, los cambios manuales de **Parte conservada** y determinadas operaciones con adjuntos.
- Si GADATA indica que hay una operación en curso, espera y vuelve a intentarlo con la guía abierta. Si avisa de que la ficha o su morfología ha cambiado, comprueba la sigla. Exporta el JSON de cada apartado editado antes de cerrar la guía. Abre de nuevo la ficha correcta y compara el contenido antes de aplicar.

## Registrar un fragmento con borde y asa

1. Abre la ficha en **Forma y medidas → Describir forma** o **Editar forma**.
2. En **Bordes y labios**, registra los rasgos del borde y revisa el diámetro y el porcentaje conservado cuando proceda.
3. En la misma guía, entra en **Asas → Sección**. Describe el asa y revisa las medidas del dibujo.
4. Pulsa **Aplicar a la ficha**. Si ya constaba **Borde**, confirma que quieres añadir **Asa** a **Parte conservada**. Si ya constaba **Asa** y acabas de describir un borde, confirma que quieres añadir **Borde**. Si ya figuran ambas partes, se conservan.
5. Comprueba la descripción de la pieza y el guardado. Las partes añadidas con tu confirmación en la guía se pueden guardar automáticamente junto con sus rasgos y medidas. Si cancelas la propuesta de añadir una parte, la guía queda abierta para revisarla.

La confirmación solo se aplica a la ficha y las partes que acabas de revisar. Si editas la lista manualmente o quitas una parte, revisa los datos afectados y pulsa **Guardar**.

## Aprovechar las medidas de una digitalización

1. Comprueba en **Digitalización → Digitalizaciones guardadas** que la sigla coincide con tu ficha y la sección está trazada. Si estás editando el dibujo, guarda primero desde **Lámina individual**.
2. En la ficha, abre **Forma y medidas → Describir forma → Asas → Sección**. Si la forma ya está descrita, entra por **Editar forma**. Busca **Medidas en mm**.
3. Al abrir **Asas**, GADATA comprueba el dibujo editable y su original. Si solo hay un asa descrita y un origen inequívoco, propone las medidas que faltan. Puedes corregirlas antes de aplicar.
4. Si hay varios orígenes, selecciona el que corresponda en **Medidas del dibujo**. Por ejemplo, **Asa 1 · Sección 1** o **Asa aislada**. Pulsa **Usar medidas**. Una sección del dibujo puede servir como origen para una sola asa descrita en esa ficha.
5. Comprueba la cara y el relieve y anota los nervios o las acanaladuras que hayas observado. Decide la configuración constructiva según las evidencias de la pieza. Estos datos se introducen a mano.
6. Si necesitas retirar la propuesta, pulsa **Deshacer medidas**. Se retiran solo las propuestas de esta sesión que sigan siendo automáticas. Se mantienen los valores que hayas escrito y el texto propio.
7. Pulsa **Aplicar a la ficha** y comprueba el guardado. La actualización actúa al editar la ficha. Las demás piezas de la base se conservan.

### Qué se mide

| Dato | Referencia |
| --- | --- |
| Anchura máxima | Lado largo del rectángulo de menor área que encierra el contorno suavizado de la sección. El rectángulo se orienta con el óvalo aunque esté inclinado en la hoja. |
| Espesor máximo | Lado corto del mismo rectángulo. |
| Altura conservada | Distancia vertical entre los puntos más alto y más bajo del contorno del asa completa en el perfil. Se excluyen la pared del recipiente, la sección exenta y los guiones. En **Asa aislada**, introduce la altura a mano si la conoces. |
| A/E | Anchura dividida por espesor cuando existen las dos medidas. Una anchura de 32 mm y un espesor de 9 mm dan 3,56. |

Las propuestas se redondean a 0,1 mm. Si el asa completa carece de sección, todavía se puede obtener su altura a partir del perfil. Revisa la escala del dibujo y compáralas con la pieza cuando sea posible. Deja en blanco las medidas que desconozcas.

### Si la sección ha cambiado

Al reabrir **Asas**, revisa el aviso sobre el origen de las medidas. Para actualizar las que procedían del dibujo, pulsa **Usar medidas** y confirma la sustitución. Si decides conservar las anteriores, cancela la sustitución. Las medidas escritas a mano y los textos propios se conservan.

### Si no aparecen medidas

Comprueba que se haya guardado el PNG editable, que corresponda al original de la misma ficha y, para la anchura y el espesor, que la sección esté cerrada. Si solo ves parte de la sección en el editor de **Asa completa**, utiliza **Ver hoja** y revisa el recorte del dibujo a mano. Si GADATA no puede verificar el origen, puedes introducir las medidas manualmente.

El **JSON de asas** permite intercambiar atributos y medidas entre fichas. Para evitar asociar por error un dibujo de otra pieza, el archivo de intercambio excluye los vínculos a los dibujos de origen.

El trabajo sigue en la carpeta local. La consolidación en Heurist queda pendiente de prueba en un clon autorizado.
