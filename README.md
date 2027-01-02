<p align="center"><img src="PricePlot.png" width="76" alt=""></p>
<h1 align="center">PricePlot</h1>
<p align="center">Gráficos, análisis y seguimiento de mercados en Windows y Android.</p>
<p align="center"><a href="#descargar">Descargar</a>　·　<a href="#instalar">Instalar</a>　·　<a href="#conectar">Conectar el teléfono</a>　·　<a href="#novedades">Novedades</a></p>

## Descargar

Elige tu dispositivo y pulsa el enlace de la última columna. La descarga es directa y funciona sin Git ni cuenta de GitHub.

| Dispositivo | Versión | Descarga oficial |
| :--- | :---: | :--- |
| Windows de 64 bits | 10.11.34 | [**Descargar para Windows (.exe)**](https://raw.githubusercontent.com/nouzR7/PricePlot-Downloads/fb836c0b15af8bb66a2eb0d3d3c40fa01ecb0528/PricePlot-Setup.exe) |
| Android 9 o posterior | 10.11.34 | [**Aplicación para Android (.apk)**](https://raw.githubusercontent.com/nouzR7/PricePlot-Downloads/1ebd90b126b8b438d9049e7a188454059fe6bf79/PricePlot-Android.apk) |

## Instalar

### Windows

1. Abre **PricePlot-Setup.exe** en la carpeta **Descargas**.
2. Pulsa **Instalar**. Si ya usas PricePlot, guarda los cambios, cierra sus ventanas y pulsa **Actualizar**.
3. Abre **PricePlot** desde el escritorio o el menú Inicio. La aplicación necesita Microsoft Edge WebView2.

### Android

1. Abre **PricePlot-Android.apk** desde **Descargas**.
2. Si Android lo solicita, autoriza la instalación desde el navegador o gestor de archivos que usaste para descargar el APK.
3. Pulsa **Instalar** o **Actualizar**. Para conservar tus dibujos y preferencias, instala sobre la versión anterior sin desinstalarla.

<a id="conectar"></a>
## Conectar el teléfono con el PC

Para consultar los mercados de tu bróker, conecta ambos dispositivos a la **misma red privada** e inicia sesión en MetaTrader 5 en el PC.

| Paso | Dispositivo | Qué hacer |
| :---: | :--- | :--- |
| 1 | Windows | En PricePlot, pulsa **Ctrl + K → Conexiones** y selecciona la terminal de tu bróker. |
| 2 | Windows | En **PricePlot Android**, elige la red del teléfono si aparece más de una y pulsa **Generar QR**. |
| 3 | Android | Toca **P → Conexiones → Escanear QR**, permite el uso de la cámara y apunta al código del PC. |
| 4 | Android | Abre el buscador de mercados y elige **MT5**. Si faltan símbolos, toca **Conexiones → Actualizar mercados MT5**. |

**Para copiar dibujos**, abre el gráfico en el PC y pulsa **Compartir** junto al QR. En Android, elige **Abrir gráfico y copiar dibujos del PC**. Repite el proceso para traer cambios nuevos.

> [!IMPORTANT]
> Mantén PricePlot y MT5 abiertos en el PC mientras consultas esos mercados. El enlace caduca a las 24 horas o al cerrar la ventana de PricePlot en Windows. Conserva el QR en privado. La conexión es de solo lectura y no envía órdenes.

## Cómo actualizar

PricePlot busca nuevas versiones al iniciarse. También puedes ir a **Ayuda → Buscar actualizaciones**.

- **Windows** · Guarda tus cambios y pulsa **Actualizar y reiniciar**. Si prefieres continuar con tu análisis, elige **Más tarde**.
- **Android** · Pulsa **Descargar** y confirma la instalación cuando Android lo solicite. Si pide autorización, toca **Abrir ajustes**, permite la instalación desde PricePlot y vuelve a la aplicación. En versiones anteriores a la 10.11.6, instala primero el APK de esta página.

---

<a id="novedades"></a>
## Últimas actualizaciones

### Android 10.11.34

- Las medidas de la regla dejan espacio al texto de las plantillas y se ocultan al editar otro dibujo. Al ocultar el texto de la regla, vuelves a ver las medidas.

### Windows 10.11.34

- Corregimos el desplazamiento en **Centro de trabajo → Conexiones** cuando el QR está activo. Las pestañas se mantienen visibles mientras recorres el panel.
- **Red del PC** muestra la conexión incluso cuando solo hay una disponible. Para cambiar entre Wi-Fi y Ethernet, selecciona la otra red, pulsa **Generar otro QR** y escanéalo en el teléfono.
- Si tenías un enlace activo, vuelve a vincular el teléfono tras reiniciar Windows o PricePlot.

### Windows y Android 10.11.33

- Las flechas de MT5 marcan las compras y ventas en la vela y el precio de ejecución. La flecha apunta hacia arriba en una compra y hacia abajo en una venta. Las aperturas llevan relleno y los cierres solo contorno.
- En **Ajustes del gráfico → Apariencia → Operaciones MT5** puedes ocultar las flechas o cambiar su tamaño de 6 a 20 px. El tamaño inicial es **10 px**.
- En Windows, pasa el cursor sobre una flecha para ver el precio, la fecha y la hora de MT5.
- Para verlas también en Android, actualiza ambos equipos y activa **Compartir flechas de mis operaciones MT5** en el enlace del PC, en **Ctrl + K → Conexiones**. El permiso termina al cerrar el enlace.

### Windows y Android 10.11.31

- Al arrastrar el objetivo o el stop de una posición larga o corta, verás la distancia desde la entrada en puntos junto al porcentaje. Al soltar, los puntos desaparecen. Puedes desactivarlos en **Estilo → Ajuste de TP y SL**.
- En **Ajustes del gráfico → Velas**, elige la anchura mínima de la barra. El valor inicial de **4 px** mantiene separados los cuerpos al alejar el gráfico. Elige **Sin límite** para recuperar el zoom anterior o pulsa **Todo** para ver el historial completo.
- Mejoramos la nitidez de las mechas y los bordes y corregimos el espaciado irregular con escalas de pantalla fraccionarias.

### Windows y Android 10.11.29

- El gráfico avisa de festivos y cierres de mercado. Con suficiente historial de MT5, muestra el día y la hora local de reapertura prevista, incluso tras varios días de cierre. El bróker puede cambiar el horario.
- Actualiza también el PC vinculado para recibir los horarios de MT5 en Android.
- Android vuelve a buscar actualizaciones si la primera consulta falla o devuelve una versión anterior. La carga de noticias y seguimiento espera a que termine la animación de inicio.
- El Journal sigue siendo exclusivo de Windows.

### Windows 10.11.28

- A partir de esta versión, PricePlot consulta dos rutas de GitHub al iniciar y elige la versión firmada más reciente.
- Si la conexión falla o todavía aparece la versión anterior, vuelve a consultar en segundo plano sin que tengas que reiniciar la aplicación.
- Para actualizar desde la 10.11.27, acepta el aviso de inicio o entra en **Ayuda → Buscar actualizaciones**.

### Windows 10.11.27

- El Journal muestra el resultado neto acumulado de las posiciones completamente cerradas. Los cierres parciales se agrupan al cerrar la posición. El resultado flotante sigue en la tarjeta de la cuenta.
- Cada escalón representa un cierre. Pasa el cursor para consultar el mercado, la fecha y hora de MT5, la ganancia o pérdida y el neto acumulado.
- La curva recupera los cierres del historial de MT5 al volver a abrir PricePlot. La escala se ajusta al período elegido y el trazo es más fino, con sombreado suave.

### Android 10.11.24

- **Alertas** · Prueba Cristal y elige de 1 a 20 sonidos con intervalos de 1 a 300 segundos. Mantén PricePlot activo y conectado. La línea y la etiqueta se conservan hasta terminar el último sonido o pulsar **Silenciar**.
- **Noticias** · Explora 24 canales y filtra por tema, fuente o comunicados oficiales.
- **Actualización desde la 10.11.15** · Abre PricePlot, pulsa **Descargar** y confirma la instalación en Android. También puedes buscar la actualización en **Ayuda**. Conserva la aplicación instalada para mantener tus datos.

El Journal sigue disponible exclusivamente en Windows.

### Windows 10.11.24

**Alertas de precio · Visibles hasta el último sonido**

- La línea y la etiqueta permanecen en el gráfico durante toda la secuencia, también entre sonidos. Desaparecen al terminar la última reproducción.
- Si pulsas **Silenciar**, se retiran de inmediato. Las nuevas cotizaciones no reinician la secuencia.

### Windows 10.11.23

**Cristal · Sonido configurable para alertas de precio**

- Al crear o editar una alerta, activa **Sonido · Cristal** y pulsa **Probar sonido** para escucharlo.
- Elige de **1 a 20 reproducciones** en total y un intervalo de **1 a 300 segundos**. Por defecto suena una vez.
- Pulsa **Silenciar** en el panel de alertas para detener las repeticiones. La condición se activa una sola vez.

Mantén PricePlot abierto y conectado para recibir avisos.

### Windows 10.11.22

**Journal · Diseña tus notas de trading**

- **Alineación** · Coloca el texto y las imágenes a la izquierda, en el centro o a la derecha.
- **Cuadros de texto** · Selecciona un fragmento y pulsa **Cuadro** para moverlo junto a una captura. Arrastra el control de flechas y ajusta el ancho desde los laterales.
- **Imágenes** · Arrastra las capturas libremente y ajusta su tamaño desde los bordes o las esquinas. Al guardar se conserva la distribución.
- **Vista ampliada** · Pulsa el icono junto a la X para ganar espacio mientras escribes. Vuelve a pulsarlo para ver los datos de la operación.

Las notas se guardan en este PC por cuenta. Para actualizar, guarda los cambios y pulsa **Actualizar y reiniciar**.

### Windows 10.11.21

**Journal de trading** · Abre **Journal** junto a **Repetición** para consultar tu cuenta de MT5 en la misma ventana. Pulsa **Volver al gráfico** para retomar tu análisis.

- **Estadísticas** · Consulta el resultado neto, la tasa de acierto, el factor de beneficio, el riesgo/beneficio realizado, las rachas y las comisiones. Pulsa **?** en cada indicador para ver cómo se calcula.
- **Calendario** · Revisa el resultado diario y el total de cada mes según la hora de MT5. El calendario funciona independientemente del período del informe.
- **Cuaderno de trading** · Guarda notas por cuenta con fecha, mercado, estrategia y resultado. Añade capturas, ajusta su tamaño desde los bordes o las esquinas y personaliza el texto con fuentes, colores, tamaños en píxeles y emojis. Las notas se guardan en tu PC.
- **MetaTrader 5** · Identifica cada terminal por su bróker. Puedes abrirla junto con PricePlot desde **Ctrl + K → Conexiones**. Al elegir un símbolo de Seguimiento se recupera la conexión con la terminal asociada.
- **Noticias** · Encuentra más fuentes económicas y financieras, con filtros para consultar los temas que te interesan.
- **Rendimiento** · El Journal se prepara durante el arranque y se reutiliza al volver. Se corrigieron el redondeo de importes, el registro de comisiones independientes y un problema que podía dejar PricePlot abierto en segundo plano.

<details>
<summary><strong>Windows 10.11.14 · Android 10.11.15</strong> — Objetos y posiciones simuladas</summary>

- La mira de **Objetos** centra y selecciona un dibujo sin cambiar sus precios ni sus fechas.
- El dibujo seleccionado pasa al frente mientras lo editas. Puedes mover líneas sobre el relleno de una operación.
- Las posiciones simuladas sombrean el tramo recorrido entre la entrada y el resultado flotante.

</details>

<details>
<summary><strong>Windows 10.11.13 · Android 10.11.14</strong> — Edición de dibujos</summary>

Al mover un dibujo, sus puntos de anclaje dejan de generar etiquetas de precio. La etiqueta del precio actual mantiene su sitio en la escala.

</details>

<details>
<summary><strong>Android 10.11.13</strong> — Inicio en vertical y horizontal</summary>

La animación de inicio utiliza el reproductor nativo de Android. Puedes saltarla con un toque.

</details>

<details>
<summary><strong>Windows y Android 10.11.12</strong> — Círculos y controles táctiles</summary>

Los círculos tienen cuatro controles de tamaño y se mueven desde el centro. En Android se corrigieron el recorte del icono inicial, el botón de reproducción y el salto al bloquear los dibujos. Las barras desplazables incorporan sombras laterales.

</details>

<details>
<summary><strong>Windows y Android 10.11.11</strong> — Animación de inicio</summary>

La presentación se reproduce en Full HD a 60 fotogramas por segundo, con mayor nitidez cuando la vela encaja en el logotipo.

</details>

<details>
<summary><strong>Windows y Android 10.11.10</strong> — Ventanas y plantillas</summary>

Puedes arrastrar las ventanas desde el encabezado y las barras de edición y repetición desde los puntos. Para abrir **Plantillas**, haz clic derecho o mantén pulsado el gráfico.

</details>
