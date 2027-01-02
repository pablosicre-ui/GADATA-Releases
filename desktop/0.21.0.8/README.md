# GADATA 0.21.0.8 · Asas completas, secciones y diámetro

2 de enero de 2027 · Windows x64 y macOS Intel y Apple Silicon

## Actualizar sin perder el dibujo

Si estás trabajando en la 0.21.0.7, **guarda la digitalización en Lámina individual antes de cerrar**. Aplicar ajustes deja los cambios en el taller hasta que guardes la lámina. El reinicio descarta los cambios que solo están en memoria.

Desde las versiones 0.21.0.1 a 0.21.0.7 abre **Actualizaciones → Comprobar ahora**. Cuando aparezca **Lista para el próximo inicio**, comprueba que has guardado el trabajo, cierra GADATA y vuelve a abrirla. Confirma la versión y continúa en la misma carpeta.

## Si ya trazaste el asa

Abre **Asa completa** y selecciona el asa guardada. Si le falta la sección, pulsa **+ Añadir sección**. GADATA conserva el contorno y busca las marcas del primer corte y la sección en el escaneo. Si la sección ya está trazada y solo quieres cambiarla de sitio, pasa directamente a **Mover sección**.

## Si partes del dibujo a mano

1. En **Digitalización → Perfil y eje**, comprueba la escala y que el escaneo incluye la pared, el asa y la sección separada. Si el encuadre las excluye, revisa **Encuadre y escala → Dibujo completo** antes de trazar.
2. Traza la pared siguiendo el recipiente. Al terminar puedes abrir **Asa completa** aunque falte confirmar el diámetro o el eje. Usa **Arranque de asa** para un arranque fracturado y **Asa aislada** para un fragmento separado.
3. En un asa nueva, GADATA busca el contorno en el escaneo. Si distingue las dos marcas de corte y la sección exenta, también las propone. Compara los contactos, las marcas y la silueta con el original. Si coinciden, pulsa **Aplicar ajustes**.
4. Si falta algún paso, continúa desde la indicación del taller. Según el paso, puedes volver a intentar la lectura con **Detectar asa**, **Detectar corte y sección** o **Detectar sección**. Para retirar una propuesta automática, pulsa **Manual** antes de modificarla. Si no hubo propuesta, marca los puntos directamente. Puedes conservar varias asas y varias secciones por asa.

## Contorno, corte y sección

- **Contorno.** Marca la primera unión con la pared, sigue el borde libre del asa punto a punto y vuelve a la pared por la segunda unión.
- **Marcas de corte.** Pulsa en el centro de las dos rayitas que flanquean el asa, una a cada lado. Las rayitas junto al óvalo pertenecen a la vista separada. El corte indica dónde se tomó la sección y no representa una rotura.
- **Sección.** Pulsa dentro del óvalo separado para detectar la tinta. Si el clic deja un punto suelto en el centro, pulsa **Deshacer**. Para trazar la silueta a mano, recórrela punto a punto y pulsa **Cerrar sección**. Usa **Ver hoja** si la sección queda fuera de la vista. Si el dibujo carece de sección, elige **Sin sección** antes de marcar las rayitas.

## Mover la sección en la lámina

En **Asa completa**, selecciona la sección recién trazada o abre una que ya hayas aplicado. Pulsa **Mover sección** y arrastra desde el interior del óvalo. Las flechas permiten afinar la posición en pasos de 0,1 mm. Solo se desplazan la sección y sus dos guiones. El corte sobre el asa, la pared y la escala se mantienen. **Posición original** devuelve la sección al lugar que ocupaba en el escaneo. Pulsa **Aplicar ajustes**.

## Recuperar el diámetro y guardar

1. En **Perfil y eje**, si el campo está vacío y la ficha contiene la medida de la boca o la base elegida, pulsa **Usar Ø de la ficha**. En ausencia de esa medida, puede aparecer **Usar Ø de origen** si el dibujo aporta una cifra para esa parte. Comprueba los milímetros y pulsa **Marcar punto** para indicar dónde mediste el diámetro. El asa y sus secciones se conservan. La **altura trazada** mide la extensión vertical del perfil y no sirve como diámetro.
2. Si el eje sigue pendiente, confirma su referencia antes de abrir **Lámina individual**. Elige **Sin diámetro** solo si desconoces la medida y quieres conservar el dibujo a escala sin alzado.
3. En **Lámina individual**, revisa el dibujo, la posición de cada sección y la escala. Guarda la digitalización en la ficha. Si corriges el diámetro, comprueba los valores antes de autorizar el cambio.

## Galbos y roturas de borde

En un **Galbo**, marca el punto donde estimaste el diámetro. Si vacías la cifra durante la edición, se mantiene el punto naranja. Introduce el valor corregido o pulsa **Recuperar Ø del galbo** para volver al último valor confirmado en ese punto durante la sesión. Al retomar un borrador de **Revisar después**, comprueba la cifra y la referencia. **Sin diámetro** retira el punto y deja la sección sin eje. La estimación pertenece al dibujo y mantiene intactas las medidas de boca y base de la ficha.

En un **Borde**, si una línea de tinta rebasa la esquina interior de la rotura, **Detectar perfil** puede situar la punta B en el encuentro de la pared con la fractura. Si aparece el aviso, revisa la esquina sobre el original. En **Ajustar geometría**, al mover B, el tramo recto entre el vértice de la V y B se mantiene recto. Se respetan los puntos marcados a mano y las curvas ajustadas por el investigador.

La actualización mantiene la base local, los originales y los dibujos anteriores. No envía datos a Heurist.
