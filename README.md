<img src="img/bloc.png" width="72" alt="">

# Bloc BX

Alternativa gratis al Bloc de notas de Windows, para Windows 10 y 11 de 64 bits. En español e inglés y sin publicidad.

**[Descargar la última versión](https://github.com/EsqueletonBX/Bloc-BX/releases/latest/download/BlocBX-Instalador.exe)** | [Versiones anteriores](../../releases) | [Página](https://esqueletonbx.github.io/bloc-de-notas.html)

![Bloc BX con un texto con títulos y una tabla de gastos](img/bloc1.webp)

Pestañas, formato, tablas y versiones anteriores, con la rapidez de un bloc de notas.

## Qué hace

- **Lo que no guardaste, vuelve.** Hace una copia cada pocos segundos. Si se corta la luz, al abrirlo está todo como lo dejaste.
- **Formato y tablas.** Títulos, negrita, listas, enlaces y tablas de verdad: el texto largo baja de renglón adentro de la celda. Se guarda como Markdown, así lo abre cualquier editor.
- **Versiones anteriores.** Conserva las últimas 20 versiones de cada archivo, para volver atrás.
- **Buscar y reemplazar.** Con mayúsculas, palabra completa y expresiones regulares, en una nota o en todas las pestañas a la vez.
- **Escribir mejor.** Usa el corrector de tu Windows, que cambia solo de idioma según el texto, y puede leer el texto en voz alta.
- **Un ícono para cada archivo.** Los txt, ini, json, csv y otros tipos se distinguen de un vistazo.
- **Herramientas de escritura.** Un lápiz para resumir, acortar, corregir, reescribir, alargar o cambiar el tono de un texto, adentro del Bloc. Usa una IA gratis que no pide cuenta ni clave. Si no responde, resumir, acortar y corregir funcionan sin internet. Con una clave gratis de Google Gemini, que es opcional, va más rápido. Se puede apagar.
- **Plantillas.** Empezá una nota desde una lista de compras, de tareas, un acta de reunión o un diario. También podés guardar las tuyas.
- **Vista previa e impresión.** Mirá las hojas antes de imprimir, con zoom, y elegí papel, orientación, márgenes y si va el nombre o el número de página.

![Buscar y reemplazar en un archivo de código, con números de línea](img/bloc2.webp)

Buscador con reemplazo y números de línea, para cuando el texto es código o configuración.

## Qué podés cambiar en Ajustes

Las capturas están en tema oscuro con el color celeste, pero cada uno lo deja a su gusto. Ajustes se abre con el botón de arriba a la derecha.

- **Texto.** Letra y tamaño, ajuste de línea, números de línea, barra de estado, ancho de la tabulación, Tab con espacios y mantener la sangría.
- **Escritura.** La barra de formato, el corrector ortográfico y su idioma (o automático, según el texto), la autocorrección, las herramientas de escritura, la clave opcional de Gemini y si, cuando la IA no responde, se abre Copilot o ChatGPT.
- **Archivos.** Guardado automático, versiones anteriores, archivos recientes, si se abren en una pestaña o en una ventana nueva, y cerrar sin preguntar.
- **Impresión.** El nombre del archivo arriba y el número de página abajo. El papel, la orientación y los márgenes, en Archivo → Configurar página.
- **Apariencia.** Tema oscuro, claro o el de Windows. Color de acento: el de Windows o uno de los catorce que trae. Cada programa empieza con su propio color, el mismo de su página. Material de la ventana: Mica, Mica Alt, Acrílico, Sólido o HyperGlass, con su transparencia, el color de fondo y el origen del efecto.
- **Tamaño y letra.** El tamaño de la interfaz, la letra de los menús nítida o suave, y las animaciones.
- **Idioma y actualizaciones.** Español o inglés, y cada cuánto busca una versión nueva.

## Cómo se instala

1. Descargá `BlocBX-Instalador.exe`.
2. Abrilo y tocá **Instalar**. No pide permisos de administrador.

Es liviano: usa de 3 a 18 MB de memoria, según lo que estés haciendo.

Está hecho en AutoHotkey 2.0.35 y compilado a .exe: no hace falta tener AutoHotkey instalado.

## Preguntas frecuentes

**¿Cómo hago para que los txt se abran con Bloc BX?**

Clic derecho en un archivo .txt, «Abrir con», «Elegir otra aplicación», Bloc BX y «Siempre». Windows pide que esa elección la hagas vos.

**No veo los íconos nuevos en mis archivos**

Cerrá sesión en Windows y volvé a entrar. Hace falta una sola vez, porque Windows guarda los íconos viejos en memoria.

**¿Necesito una cuenta o una clave para el lápiz?**

No. Sin nada, usa una IA gratis que acepta un pedido cada 15 segundos más o menos. Si querés que sea más rápido, podés poner una clave gratis de Google Gemini: en el lápiz, «Más rápido con Gemini (opcional)», después «Conseguir una clave», entrás con tu cuenta de Google, tocás «Create API key», la copiás y la pegás en el Bloc. No pide tarjeta y nunca cobra sola: tiene un límite por día que se renueva solo.

**¿Necesito instalar AutoHotkey?**

No. Los programas están hechos con AutoHotkey 2.0.35 y compilados a .exe, así que funcionan solos.

**El navegador o Windows me muestra una advertencia**

Pasa con programas nuevos que no tienen una firma digital paga. En Edge, abrí los tres puntos de la descarga y elegí «Conservar». Si aparece «Windows protegió su PC», tocá «Más información» y «Ejecutar de todas formas». Hacelo solo si lo bajaste de esqueletonbx.github.io o de los repositorios de EsqueletonBX en GitHub.

**¿Cómo se actualizan?**

Cada vez que los abrís se fijan si hay una versión nueva y te avisan. La instalás cuando quieras, con un botón. En Ajustes podés cambiar cada cuánto se busca: cada hora, una vez por día, una vez por semana o nunca. Si tenés una versión anterior a Calculadora 2.2.2, Bloc 1.4.2 o Grabadora 1.1.2 y dice que la descarga llegó incompleta, bajá el instalador de esqueletonbx.github.io y abrilo encima: se arregla solo esa vez.

**¿Qué datos envían?**

Ninguno tuyo. Solo se conectan para ver si hay una versión nueva y, en la calculadora, para traer las cotizaciones. En el Bloc BX, si usás el lápiz de las herramientas de escritura, el texto que elegís se manda a una IA gratis (Pollinations) o, si pusiste tu clave, a Google Gemini. Si no responden, se abre en Copilot o ChatGPT, en tu navegador. Eso pasa solo cuando lo pedís, y en el plan gratis esos servicios pueden usar el texto para mejorar sus modelos.

**¿Cuánta memoria usan?**

Depende de lo que estés haciendo. Medido en una PC con un Intel N95: la Calculadora BX usa de 7 a 20 MB, el Bloc BX de 3 a 18 MB, la Grabadora BX de 1 a 18 MB, Ejecutar BX de 2 a 15 MB y el Reloj BX de 1 a 17 MB. Los números más bajos son con el programa quieto o minimizado. Los más altos son mientras usás Ajustes, que bajan solos unos segundos después de salir de ahí. Con archivos grandes o grabando, pueden usar algo más. En la misma PC, los programas que vienen instalados en Windows usaban bastante más: la Calculadora unos 37 MB, el Bloc de notas unos 78 MB, la Grabadora de sonidos unos 53 MB y el Reloj de 51 a 151 MB, según cuánto se usara.

**¿Qué necesito para usarlos?**

Windows 10 u 11 de 64 bits. Se instalan solo para tu usuario y no piden permisos de administrador.

**¿Combinan con rustyfiles?**

Sí, tienen un estilo parecido y se elige en Ajustes, con los mismos nombres: Mica, Mica Alt, Acrílico, Sólido y HyperGlass. El HyperGlass se inspiró en el de rustyfiles y puede usar el vidrio de Windows o uno propio que deja ver en vivo lo que hay detrás. Son proyectos distintos: rustyfiles lo hace otro autor.

**¿Cómo los desinstalo?**

Como cualquier otro: Configuración, Aplicaciones, Aplicaciones instaladas.

## Firma y privacidad

[Code signing policy (política de firma)](https://esqueletonbx.github.io/firma.html) · [Política de privacidad](https://esqueletonbx.github.io/privacidad.html)

## Los otros programas

- [Calculadora BX](https://github.com/EsqueletonBX/Calculadora-BX): alternativa a la Calculadora de Windows
- [Grabadora BX](https://github.com/EsqueletonBX/Grabadora-BX): alternativa a la Grabadora de sonidos de Windows
- [Ejecutar BX](https://github.com/EsqueletonBX/Ejecutar-BX): alternativa al Ejecutar de Windows
- [Reloj BX](https://github.com/EsqueletonBX/Reloj-BX): alternativa al Reloj de Windows

Hecho por mí (EsqueletonBX) con AutoHotkey 2.0.35.
