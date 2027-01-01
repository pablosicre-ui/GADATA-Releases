# GADATA 0.21.0.5 · Galbos, roturas y fotocomposición

1 de enero de 2027 · Windows x64 y macOS en Apple Silicon e Intel

Guarda los dibujos abiertos y termina cualquier importación antes de cerrar. Desde GADATA 0.21.0.1 hasta la 0.21.0.4, abre **Actualizaciones → Comprobar ahora**. Cuando aparezca **Lista para el próximo inicio**, cierra y vuelve a abrir GADATA. Comprueba la versión y continúa en tu carpeta habitual.

## Galbo con diámetro estimado

En **Perfil y eje**, elige **Galbo**. Pulsa **Detectar perfil** y comprueba las dos caras y las cuatro puntas. Si las marcas no están claras, pulsa **Marcar perfil**.

1. Recorre la cara exterior de D, arriba, a A, abajo.
2. Vuelve por la cara interior desde B, abajo, hasta C, arriba.
3. Pulsa **Trazar**. También puedes marcar primero los vértices de las dos roturas, el inferior y luego el superior.
4. Si estimaste un diámetro de 140 mm, escribe **140** y pulsa sobre el perfil en el punto exacto donde lo mediste. La referencia horizontal parte de ese punto y el eje queda a 70 mm. Las roturas permanecen abiertas en el alzado. La estimación queda en el dibujo y se conservan los diámetros de boca y base de la ficha.

Si falta una medida fiable, pulsa **Sin diámetro** para conservar la sección sin eje.

## Una pared que se curva junto a la rotura

Para calcular la tendencia de cada cara, GADATA utiliza la pared conservada hasta la punta. El suavizado y el pincel de ajuste se detienen en la rotura. En dibujos anteriores, abre **Ajustar geometría → Segmentos → Restaurar tendencia de la pared**. En **Proyecciones** puedes corregir solo la punta seleccionada. Compara con el dibujo a mano antes de aplicar. Si el quiebro era real, pulsa **Deshacer**. El arranque de asa también admite restaurar su tendencia.

## Tres roturas en un asa

Traza los quiebros en **Asa aislada**. Tras **Aplicar trazado**, elige el extremo donde conservas parte de la pared entre dos fracturas. Pulsa **+ Añadir rotura** y marca los dos límites de esa pared sobre el original. La pared conservada aparece en verde. Puedes repetir la operación si hay más roturas.

Cada rotura tiene dos proyecciones de 1,55 mm separadas 0,90 mm de sus puntas. Tres roturas dan seis guiones. Si observas la unión con la pared, usa **+ Añadir unión discontinua**. El corte de la sección se mantiene independiente.

## Una fotografía por cada cara

En **Color y acabados → Fotocomposición**, pulsa **Interior · izquierda** y coloca su fotografía. Cambia a **Exterior · derecha** para elegir la otra. Si la ficha identifica la cara, la fotografía correspondiente aparece como sugerencia. Cada cara conserva su recorte, giro, tamaño, posición, tratamiento y opacidad. Comprueba ambas y pulsa **Aplicar al dibujo**. Si cambias la geometría, revisa el encaje de cada foto.

## Guardado

Revisa y guarda en **Lámina individual**. La aplicación conserva los originales. Las ediciones anteriores se abren sin recalcular el trazado por el mero hecho de actualizar. Usa la 0.21.0.5 o una versión posterior en los equipos que vayan a editar los nuevos dibujos. Conserva una copia integral antes de trabajar en varios equipos. El PNG editable incluye una copia de trabajo de las fotografías completas. Para compartir solo el resultado visible, revisa el PNG exportado desde Fotocomposición.
