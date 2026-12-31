<p align="center"><img src="PricePlot.png" width="76" alt=""></p>
<h1 align="center">PricePlot</h1>
<p align="center">Gráficos, análisis y seguimiento de mercados en Windows y Android.</p>
<p align="center"><a href="#descargar">Descargar</a>　·　<a href="#instalar">Instalar</a>　·　<a href="#conectar">Conectar el teléfono</a>　·　<a href="#novedades">Novedades</a></p>

## Descargar

Elige tu dispositivo y pulsa el enlace de la última columna. La descarga es directa y funciona sin Git ni cuenta de GitHub.

| Dispositivo | Versión | Descarga oficial |
| :--- | :---: | :--- |
| Windows de 64 bits | 10.11.14 | [**Descargar para Windows (.exe)**](https://raw.githubusercontent.com/nouzR7/PricePlot-Downloads/main/PricePlot-Setup.exe) |
| Android 9 o posterior | 10.11.15 | [**Aplicación para Android (.apk)**](https://raw.githubusercontent.com/nouzR7/PricePlot-Downloads/801b5f61fe4a5b4e04f682887afba1777bcbdbb6/PricePlot-Android.apk) |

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

### Windows 10.11.14 · Android 10.11.15

- La mira de **Objetos** centra y selecciona un dibujo sin cambiar sus precios ni sus fechas.
- El dibujo seleccionado pasa al frente mientras lo editas. Puedes mover líneas sobre el relleno de una operación.
- Las posiciones simuladas sombrean el tramo recorrido entre la entrada y el resultado flotante.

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
