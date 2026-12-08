## En simple

<!-- Para alguien sin contexto: qué pasa y para qué, en dos o tres líneas y sin jerga. Si ayuda, una analogía. -->

## Qué cambia

<!-- Lo concreto: qué archivo, qué propiedad y qué valor, antes y después. -->

## Qué se gana o qué riesgo cubre

<!-- El valor del cambio: qué problema resuelve o qué evita. -->

## Cómo se probó

- [ ] `validate` sin errores (YAML válido, sin secretos)
- [ ] El servicio que la lee arranca con el valor nuevo en dev, o explicado por qué no aplica

## Riesgo y cómo se revierte

## Detalle técnico

<!-- Opcional, al final: ids, comandos, salidas, configuración. Para quien revisa a fondo. -->

## Lista de verificación

- [ ] Solo archivos de la raíz: las carpetas de servicio las escribe la sincronización
- [ ] Ningún secreto: solo referencias al gestor de secretos
- [ ] CHANGELOG al día
