![Fury's Command Center](docs/images/banner.png)

# Fury's Command Center

[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | **Español** | [Русский](README.ru.md) | [日本語](README.jp.md) | [简体中文](README.zh.md)

*Traducción automática del README en inglés. Si hay diferencias, vale el original en inglés. El addon muestra sus textos en el idioma de tu cliente del juego.*

**Aviso sobre IA:** el código de este addon se escribió con la ayuda de un asistente de programación con IA (Claude de Anthropic), a partir de mis diseños e instrucciones. Pruebo cada versión en el juego en mis propios gremios antes de publicarla, y la mantengo. Por favor, informa de cualquier problema en los comentarios.

**Todos los addons de Fury en un solo lugar, y lo que te necesita de un vistazo.**

Solicitudes de gremio esperando, alertas del banco, encargos aún abiertos, una bolsa casi llena: ¿cómo lo ves todo sin abrir cinco ventanas? El Command Center lo pone en una pequeña barra de iconos y una ventana. Haz clic en un icono y se abre el addon correcto, justo en eso.

Funciona con cualquier addon de Fury que tengas. Los addons de Fury también funcionan bien sin él.

## Lo que necesitas

Necesitas dos bibliotecas pequeñas. Son gratis, y el addon no carga sin ellas. Busca cada una en Minion e instálala.

- [LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu.html) (versión 43 o más reciente). Crea la página de ajustes.
- [LibFury](https://www.esoui.com/downloads/info5161-LibFury.html) (2026.12.21.05 o más reciente). Guarda el aspecto, las ventanas emergentes y las ventanas de ajustes que comparten todos los addons de Fury.

El addon está hecho para teclado y ratón. No está hecho ni probado para el modo mando.

## Tus primeros cinco minutos

1. Instala el addon y las dos bibliotecas, luego inicia el juego.
2. Conéctate. La barra está arriba en la pantalla. Se queda ahí mientras juegas y se oculta en combate.
3. Escribe `/fury` en el chat y pulsa Intro. Se abre la ventana.
4. La primera vez se abre también la guía **Empieza aquí**. Síguela. Lleva unos dos minutos.
5. Arrastra la barra por su línea violeta adonde quieras.

La barra está activada desde el principio. Instalar el Command Center es elegir tenerlo. Si tienes otros addons de Fury, sus fichas más importantes también están en la barra desde el principio. Las fichas propias del Command Center, todas las demás fichas y la bandeja de entrada empiezan desactivadas.

## La guía «Empieza aquí»

«Empieza aquí» es un recorrido corto que te enseña el addon paso a paso. Cada paso tiene una idea y unas pocas líneas que leer. La mayoría tienen interruptores y botones reales, para probar sobre la marcha. Lo que ajustas en la guía queda ajustado de verdad.

- Se abre sola la primera vez que abres la ventana.
- Puedes ir **Atrás**, **Siguiente** o **Saltar** en cualquier momento.
- Los interruptores marcados **(recomendado)** son solo una sugerencia. Siguen desactivados hasta que haces clic en ellos.
- El último paso te dice qué está activado y qué está desactivado.
- ¿Otra vez? Haz clic en **Empieza aquí** en la barra de título de la ventana, o escribe `/fury start`.

Los 11 pasos:

1. **Bienvenido a Fury's Command Center.** Qué hace el Command Center y qué está activado desde el principio.
2. **Prueba una ficha.** El botón **Mostrar fichas de prueba** pone cuatro fichas inventadas en la barra. Pasa el ratón por una, haz clic en una, haz Mayús+clic en una.
3. **Cuándo se muestra la barra.** Mostrarla, mostrarla también sin el cursor, ocultarla en combate.
4. **Ponla donde quieras.** Fila o columna, iconos más grandes, fijarla, restablecer su sitio y el menú rápido de la barra.
5. **Elige tus fichas.** Las fichas de cada addon de Fury que tienes y luego las integradas.
6. **Menos desorden.** Ocultar fichas vacías, un icono por addon y «Ocultar hasta que cambie».
7. **La ventana grande.** Puente, Próximamente, Addons y Bandeja de entrada, con un botón para abrirla.
8. **La bandeja de entrada (opcional).**
9. **Modo sigilo (opcional).**
10. **Para todos tus addons de Fury.** El reloj de 24 horas, el tema y cuántos mensajes del chat recibes.
11. **Todo listo.** La barra, cuántas fichas están activadas, la bandeja de entrada y el modo sigilo, cada uno activado o desactivado.

## La barra

La barra es una pequeña fila de iconos que puedes poner en cualquier parte de la pantalla, como fila o columna. Tus addons de Fury están en ella de la A a la Z. Cada icono se llama **ficha**. Una ficha cuenta una cosa que te necesita.

- **Deja el ratón** sobre una ficha para ver qué cuenta.
- **Clic izquierdo** en una ficha: se abre su addon, justo en eso.
- **Clic derecho** en una ficha: se abren los ajustes de ese addon.
- **Mayús+clic** en una ficha: un menú pequeño. Las opciones extra de la ficha, «Ocultar hasta que cambie», quitarla de la barra y las opciones de la barra.
- **Clic derecho en el icono del propio Command Center** (el primero) para el menú rápido de la barra: fijarla, fila o columna, un icono por addon, ocultarla.
- Una ficha sin nada que hacer se ve atenuada. Una ficha con un número te necesita.
- Un addon sin ficha en la barra puede tener un botón simple en su lugar, para abrirlo igualmente desde ahí.
- Arrastra la barra por su línea violeta. Bloquéala cuando esté bien.
- Se queda en pantalla mientras juegas y se oculta en combate. Puedes cambiar las dos cosas.

**Ocultar hasta que cambie.** ¿Has visto un número y no quieres ocuparte ahora? Haz Mayús+clic en la ficha y elige **Ocultar hasta que cambie**. La ficha sigue oculta hasta que su número sea distinto. Puedes hacer lo mismo con clic derecho en una línea bajo «Te necesita» en la ventana. **Volver a mostrar los mosaicos ocultos** está en el menú rápido de la barra.

**Un icono por addon (opcional).** En vez de un icono por ficha, la barra puede mostrar un icono por addon de Fury, con el número de cosas que te necesitan. Un addon con algo urgente recibe un anillo y un «!». Deja el ratón sobre un icono para ver su lista, cada línea con su botón. **Escribir el primer elemento con palabras** escribe lo más urgente al final de la fila. Ambos empiezan desactivados.

## La ventana

Escribe `/fury`, o haz clic en el icono del Command Center en la barra. Arrastra cualquier borde para cambiar su tamaño. Tiene tres pestañas.

- **Puente:** todo lo que te necesita, de cada addon de Fury, en una lista. Lo más urgente primero, marcado como Urgente o Pendiente con una palabra y un icono. Cada línea tiene un botón que te lleva al lugar correcto. Debajo, **Bueno saberlo** lista las fichas que solo informan. Al lado, **Próximamente** muestra los próximos 7 días: reinicios, el cambio de los comerciantes del gremio, investigación y equitación en este personaje. Arriba: tu oro, bolsa, banco y temporizadores de reinicio. Y una línea que dice qué hay de nuevo desde la última vez que miraste.
- **Addons:** una tarjeta por cada addon de Fury que tienes. Cada línea dice qué vigila, con su número en color, como «2 solicitudes pendientes» o «4 encargos abiertos en 2 personajes». Arriba dice «Todo en orden» o cuántos te necesitan. Pequeños enlaces para abrir y para los ajustes. Bajo las tarjetas: los addons de Fury que aún no tienes, cada uno con un botón a su página de ESOUI.
- **Bandeja de entrada:** cosas que pasaron mientras no mirabas. Ver abajo.

## Lo que muestran las fichas

Cada addon añade sus propias fichas. Las marcadas «desde el principio» están activadas en cuanto instalas. Todas las demás empiezan desactivadas. Activa o desactiva fichas en los ajustes del Command Center > Fichas, en la caja con el nombre del addon, o en el paso 5 de la guía Empieza aquí.

- **Integradas (sin otro addon):** bolsa casi llena, equipo por reparar, carga de arma baja, correo sin leer, moneda cerca del límite, lección de equitación lista y puntos de habilidad por gastar. Las siete empiezan desactivadas. El espacio de bolsa se omite mientras Fury's Inventory Toolset está instalado, y la equitación y los puntos de habilidad mientras lo está Fury's Character Toolset, para que nada salga dos veces.
- **Fury's Account Sync:** cuentas desincronizadas (desde el principio), y cuándo sincronizaste por última vez.
- **Fury's Character Toolset:** encargos abiertos hoy (desde el principio), empeños diarios restantes, y Listo para ti: huecos de investigación libres, lecciones de equitación, recompensas diarias, puntos de habilidad por gastar y semanales restantes.
- **Fury's Guild Toolset:** solicitudes pendientes, nuevas alertas del banco, aviso o degradación pendientes, nuevos «bank hoppers», acciones automáticas por revisar y pujas de comerciante sin hacer (todas desde el principio). También bancos del gremio, miembros inactivos, jugador vigilado que se unió, rifa, aniversarios esperando y ventas del comerciante esta semana.
- **Fury's Inventory Toolset:** poco espacio en bolsa o banco, materiales que se acaban, oro en todos los personajes y anuncios que terminan pronto.
- **Fury's Quality of Life:** Quality of Life te necesita, y registro de combate activado.
- **Fury's Tank Toolset:** resistencia por encima del límite.

## La bandeja de entrada (opcional)

Las fichas cuentan lo que te necesita ahora. La bandeja de entrada guarda una lista de lo que pasó mientras no mirabas: una degradación automática, un jugador vigilado que se une, una investigación terminada. El icono del Command Center en la barra muestra cuántos hay sin leer. Las líneas se guardan 14 días, como mucho 100. Actívala en ajustes del Command Center > Bandeja de entrada, o en la guía «Empieza aquí». Ábrela con `/fury inbox`.

## Modo sigilo (opcional)

Para clases, streams y compartir pantalla. Un interruptor hace que cada addon de Fury escriba las cuentas y personajes de tu lista como «Hidden», y el oro como puntos. Una insignia «Stealth on» se ve mientras está activado.

1. Abre ajustes del Command Center > Modo sigilo.
2. Escribe en el cuadro las cuentas y personajes que ocultar, uno por línea.
3. Actívalo con el interruptor de ahí, con `/fury stealth`, con su tecla, o con el botón de sigilo de la barra (activa ese botón en la misma caja).

Solo afecta a los addons de Fury. No puede ocultar las pantallas del juego (lista del gremio, lista de amigos, correo, selección de personaje, la lista de addons y la de teclas), addons de otros autores, tu chat ni programas fuera del juego. Revísalos tú antes de compartir pantalla.

## Ajustes

Ábrelos con el engranaje de la ventana, o Ajustes > Addons > Fury's Command Center, o `/fury settings`. Cada parte tiene su caja. Haz clic en una caja para abrirla.

- **La barra:** mostrarla, mostrarla sin el cursor, ocultarla en combate, botones para addons sin ficha, un icono por addon, escribir el primer elemento con palabras, ocultar fichas vacías, fila o columna, iconos más grandes, bloquearla y restablecer su lugar.
- **Fechas y horas:** un reloj de 24 horas para todos los addons de Fury.
- **Bandeja de entrada:** guardar mensajes de tus addons de Fury, y abrir la bandeja.
- **Modo sigilo:** el interruptor, los nombres que ocultar, ocultar el oro y el botón de la barra.
- **Mensajes de chat:** cuántas líneas de chat escriben los addons de Fury: Todas, Solo importantes o Ninguna.
- **Tema:** Tema de Fury o Tema de ESO, para todos tus addons de Fury o solo para este. Un cambio se ve después de recargar; el addon pregunta antes.
- **Fichas:** una caja para las fichas integradas y una caja por cada addon de Fury que tengas.

Los ajustes se guardan una vez para todo el PC, en `SavedVariables/FurysCommandCenter.lua`.

## Comandos y teclas

`/fcc` hace lo mismo que `/fury`.

- `/fury` abre o cierra el Command Center en la última pestaña usada
- `/fury start` la guía «Empieza aquí»
- `/fury bridge`, `/fury addons`, `/fury inbox` abren esa pestaña
- `/fury strip` mostrar u ocultar la barra
- `/fury stealth` activar o desactivar el modo sigilo
- `/fury settings` la página de ajustes
- `/fury demo` cuatro fichas de prueba en la barra, para probar. Desaparecen tras recargar. La guía Empieza aquí tiene un botón para esto.

**Teclas:** pulsa Esc, haz clic en **Controles** y luego en **Fury's Addons**. Bajo **Fury's Addons** hay una tecla para la ventana, otra para la barra y otra para el modo sigilo. Empiezan sin tecla.

## Preguntas

**¿Cómo muevo la barra?** Arrastra su línea violeta. Clic derecho en el icono del propio Command Center (el primero) para las opciones de la barra: bloquearla, ponerla en columna u ocultarla.

**Una ficha muestra 0 y está atenuada.** Ahí no hay nada que te necesite. Activa **Ocultar fichas sin nada que mostrar** en ajustes del Command Center > La barra si prefieres no verla.

**Una ficha ha desaparecido y yo no la desactivé.** Puede que eligieras **Ocultar hasta que cambie**. Vuelve cuando su número sea distinto. Para recuperarla ya, haz clic derecho en el icono del propio Command Center y elige **Volver a mostrar los mosaicos ocultos**.

**No veo la barra.** Comprueba que **Mostrar la barra** esté activado en ajustes del Command Center > La barra, o escribe `/fury strip`. Se oculta en combate mientras **Ocultar la barra en combate** esté activado. Si **Mostrar la barra también sin el cursor** está desactivado, solo se muestra mientras el cursor del ratón está visible (abre un menú).

**No tengo ningún otro addon de Fury. ¿Sirve de algo?** Sí. Activa las fichas integradas que quieras (bolsa, reparación, carga de arma, correo, límite de moneda, equitación, puntos de habilidad) en el paso 5 de la guía Empieza aquí.

**Usaba Fury's Addons Menu.** El Command Center hace todo lo que hacía y más. El Addons Menu está retirado: puedes desinstalarlo.

## Descargas

[ESOUI](https://www.esoui.com/downloads/info5131.html) o Minion. Para instalar a mano, copia la carpeta `FurysCommandCenter` en `Documents/Elder Scrolls Online/live/AddOns/`.

## Para autores de addons

Esta parte es para desarrolladores y está completa en el [README en inglés](README.md#for-addon-authors).

## Más de Fury

- [Fury's Account Sync](https://www.esoui.com/downloads/info5106.html): iguala tus otras cuentas de este PC con la principal: ajustes, teclas, ajustes de addons y arquetipos.
- [Fury's Armory Toolset](https://www.esoui.com/downloads/info5236-FurysArmory.html): más arquetipos que ranuras en la armería: variantes ilimitadas de habilidades, barras, atributos, equipo y puntos de campeón, cargadas con una lista paso a paso.
- [Fury's Character Toolset](https://www.esoui.com/downloads/info5078.html): todos tus personajes en un tablero: líneas de habilidades, artesanía, investigación, encargos diarios, monedero y equipo.
- [Fury's Guild Toolset](https://www.esoui.com/downloads/info5063.html): el kit del oficial: alertas del banco, informes de miembros e inactividad, totales semanales del comerciante, rifas, inscripciones a eventos y reclutamiento.
- [Fury's Inventory Toolset](https://www.esoui.com/downloads/info5099.html): cada objeto que tienes en una lista, en todos tus personajes, el banco y tus casas, con exportación a Excel.
- [Fury's Quality of Life](https://www.esoui.com/downloads/info5115.html): pequeñas comodidades del día a día: Seleccionar todo al desmantelar, un aviso de picada al pescar con el cebo correcto, un aviso de cola y un bloqueo para todo lo que llevas.
- [Fury's Tank Toolset](https://www.esoui.com/downloads/info5134-FurysTankTools.html): para tanques: un aviso cuando tu objetivo no está provocado, una lista de provocaciones con temporizadores, un medidor, una página con tu mitigación frente a los límites y un análisis completo de cada combate que puedes guardar.

Todos gratis en ESOUI y en Minion.

## Licencia

Libre de usar y compartir con fines no comerciales bajo la PolyForm Noncommercial License 1.0.0 (ver [LICENSE](LICENSE)). Venderlo, o cualquier otro uso comercial, necesita una licencia aparte del autor.

Los informes de errores y las ideas son bienvenidos en los issues de aquí.

## Disclaimer

This Add-on is not created by, affiliated with or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.
