# Ferns & Scales: Política de Privacidad

[English](privacy.md) · [Términos de Uso](terminos.md)

*Última actualización: 30 de diciembre de 2026*

Ferns & Scales es una aplicación de mascota de escritorio para Windows, creada por Perla Baires. Su dinosaurio se llama Sprout hasta que le cambies el nombre, y en esta página “Sprout” significa toda la aplicación. No tiene anuncios ni rastreo, y no necesitas crear una cuenta. Su configuración se queda en tu computadora, y yo nunca recibo tu calendario, tu ciudad ni lo que haces en tu computadora.

## Lo que se queda en tu computadora

- **Tu configuración y tu jardín.** Esto incluye el nombre de tu mascota, tu ciudad, los días especiales que agregues (como cumpleaños), las sesiones de concentración y las caracolas.
- **Los enlaces de tu calendario y tu clave de licencia.** Sprout le pide a Windows que los cifre para tu cuenta de Windows. Si Windows no puede cifrarlos, no se guardan.
- **Una nota de que tu clave se usó aquí.** Es un código revuelto que se crea a partir de tu clave y del identificador de Windows de tu computadora (o del nombre de la computadora, si no tiene identificador). No se puede leer ninguno de los dos a partir de ese código, y nunca se envía a ningún lugar. Te permite volver a usar tu clave en la misma computadora después de reinstalar Sprout.
- **Los eventos de tu calendario.** Sprout lee el archivo del calendario, elige los eventos de hoy y usa sus títulos, sus horas, el número de invitados y si son llamadas en línea. Los mantiene en la memoria mientras está abierto y no los guarda.
- **Cuánto tiempo llevas sin usar la computadora.** Sprout revisa hace cuánto usaste el ratón o el teclado por última vez, para saber cuándo estás trabajando. Nunca ve lo que escribes, y este dato no se guarda ni se envía.

## Qué envía Sprout y a quién

Como cualquier programa que usa internet, Sprout muestra tu dirección IP a cada servicio con el que se comunica. Cada servicio la trata según su propia política de privacidad.

| Cuándo | Con quién se comunica | Qué se envía |
| --- | --- | --- |
| Al instalar | GitHub | Una solicitud para descargar Electron, el motor con el que funciona Sprout |
| Poco después de abrirlo y luego cada 6 horas | GitHub | Una solicitud del aviso de la última versión, y de la actualización si decides instalarla |
| Si eliges una ciudad (versión completa) | MET Norway, el servicio del clima | Las coordenadas de la ciudad, redondeadas a 1 km aproximadamente, y la versión de Sprout. Es la ciudad que tú eliges, no tu ubicación detectada |
| Si agregas un enlace de calendario (versión completa) | La dirección de tu enlace, normalmente de Google o Microsoft | Una solicitud de tu calendario, cada 10 minutos aproximadamente |
| Cuando ingresas una clave de licencia, y luego una vez por semana aproximadamente | Gumroad | Tu clave y el número de producto de Sprout |
| Si abres la tienda dentro de Sprout | Gumroad y cualquier servicio de pago que uses allí | Lo que escribas en sus páginas. Yo nunca veo el número de tu tarjeta. Las cookies de la tienda se borran cuando cierras Sprout |

Cuando Sprout verifica una clave, la respuesta de Gumroad puede incluir datos del pedido. Sprout solo la usa para saber si la clave es válida, si fue reembolsada o si ya se usó, y no guarda lo demás.

Políticas de privacidad: [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement), [MET Norway](https://www.met.no/en/About-us/privacy), [Gumroad](https://gumroad.com/privacy), [Google](https://policies.google.com/privacy), [Microsoft](https://privacy.microsoft.com/privacystatement).

## El enlace de tu calendario

Cualquier persona que tenga el enlace privado de tu calendario puede leer ese calendario, así que no lo compartas. Sprout solo lee el calendario y no puede cambiarlo. Puedes quitar el enlace en la configuración de Sprout con el botón **Desconectar** (“Disconnect” si usas la app en inglés). Para que un enlace viejo deje de funcionar en todas partes, restablécelo en Google Calendar o deja de publicarlo en Outlook.

## Lo que recibo cuando descargas, compras o me escribes

Gumroad se encarga del pago y comparte tu pedido conmigo, por ejemplo tu correo electrónico, qué obtuviste y cuándo. Esto incluye la versión gratuita, porque Gumroad pide un correo electrónico para descargarla. Si me escribes por correo, recibo tu mensaje y tu dirección de correo.

Uso estos datos para entregarte Sprout, responderte, gestionar reembolsos y llevar los registros de ventas que exige la ley. Los conservo solo el tiempo necesario para esos fines. No los vendo ni los uso para publicidad.

## Cómo borrar tus datos

- **En tu computadora:** desinstala Sprout y escribe S (o Y si te pregunta en inglés) cuando pregunte si también quieres borrar su carpeta. También puedes borrarla por tu cuenta: `%APPDATA%\Sprout`. Contiene tu configuración, tu jardín, tu clave y los enlaces de tu calendario. La nota de que tu clave se usó se queda, para que puedas reinstalar. También puedes borrarla, en `%LOCALAPPDATA%\Sprout\unlocked.json`, pero entonces necesitarás mi ayuda para volver a usar tu clave.
- **Datos de pedidos y correos:** escribe a fernsnscalesapp@yahoo.com para ver, corregir o borrar lo que tengo sobre ti. Es posible que la ley me obligue a conservar algunos registros de ventas. Según donde vivas, también puedes tener derecho a oponerte, a recibir una copia o a presentar una queja ante tu autoridad de protección de datos.

## Menores de edad

Sprout no está dirigido a menores de 13 años, y no recopilo sus datos a sabiendas. Si eres madre, padre o tutor y crees que un menor me envió datos personales, escríbeme y los borraré.

## Cambios y contacto

Si Sprout empieza a guardar o enviar algo nuevo, primero actualizaré esta página y su fecha. Preguntas: Perla Baires, Honduras, fernsnscalesapp@yahoo.com.
