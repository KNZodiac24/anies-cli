<div align="center"><h1>anies-cli</h1></div>
<div align="center">
    <a href="#"><img src="https://img.shields.io/badge/C++-%2300599C.svg?logo=c%2B%2B&logoColor=white"></a>
    <a href="#"><img src="https://img.shields.io/badge/CMake-FF6000.svg?logo=cmake&logoColor=white"></a>
    <a href="#"><img src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black"></a>
    <a href="#"><img src="https://custom-icon-badges.demolab.com/badge/Windows-0078D6?logo=windows11&logoColor=white"></a>
    <a href="#"><img src="https://img.shields.io/badge/Android-%2332CF32.svg?logo=android&logoColor=white"></a>
    <a href="#"><img src="https://img.shields.io/github/license/KNZodiac24/anies-cli?color=black"></a>
    <a href="#"><img src="https://img.shields.io/github/v/release/KNZodiac24/anies-cli?color=green"></a>
</div>
<div align="center"><h4>Aplicación de consola multiplataforma para ver anime en español.</h4>
Proyecto inspirado por la excelente herramienta <a href="https://github.com/pystardust/ani-cli">ani-cli</a>.</div>

## Uso

```
anies-cli [OPCIONES] [BÚSQUEDA]

    OPCIONES:
        Sin argumentos, -h      Mostrar este mensaje de ayuda con las opciones disponibles
        -e <número>             Especificar un número de episodio a reproducir
        --dub                   Reproducir la versión con doblaje en vez de la subtitulada
        -v, --version           Mostrar la versión del programa
        -u                      Actualizar el programa a la última versión disponible

    Ejemplos de uso:
        anies-cli one piece
        anies-cli naruto -e 10
        anies-cli -e 24 bleach --dub
        anies-cli jujutsu -e 9 kaisen

    Notas:
    - En caso de no existir la versión con doblaje al utilizar --dub, se utilizará la
      versión subtitulada. De forma similar, cuando no se especifique esta opción, se
      utilizará la versión con doblaje si no existe la versión subtitulada.
    - Actualizar con -u puede requerir permisos de root/admin según la ruta donde se
      encuentre el programa.
```
## Demostración

[Demostración anies-cli](https://github.com/user-attachments/assets/16a40d38-b4d6-49b3-966f-143b35d2c685)

#### Características

- La herramienta hace scraping de Animeav1 para obtener la información. De momento se buscan los videos solo de dos servidores de los varios que ofrece la página; para versiones futuras se irán añadiendo más para asegurar lo mejor posible la disponibilidad de reproducción.
- Se puede especificar en la misma línea de comandos:
    - Un número de episodio a reproducir.
    - Reproducir la versión con doblaje (si está disponible).
- La búsqueda de un título está limitada a un máximo de 50 resultados. En caso de haber paginación en los resultados del sitio original, se limita a un máximo de 15 paǵinas para no saturar la búsqueda.
> [!TIP]
> En medio de la cadena de búsqueda se permiten ciertos caracteres especiales que son los más comunes en nombres de anime (`!`, `-`, `:`, `.`, etc); sin embargo, por la naturaleza del motor de búsqueda del sitio original, es preferible utilizar solo letras (en medida de lo posible dependiendo del título a buscar), ya que usualmente los resultados con caracteres especiales no son los deseados. Por ejemplo, si se trata de buscar algo relacionado a Haikyuu, los resultados son correctos si se ingresa `haikyuu`, `haikyuu!` o `haikyuu!!`, pero ya no lo son si se ingresa algo como `kyuu!` o incluso `kyuu`; y en cambio, sí funciona si es algo como `hai`. Por lo cual, es mejor ingresar palabras completas o representativas que distingan lo que se quiere buscar, o alternativamente ingresar las letras iniciales de tales palabras; y, preferiblemente, evitar caracteres especiales si no son representativos dentro del titulo a buscar (a menos que sean títulos como `B'T X`, `R.O.D`, etc.).
- Al finalizar la reproducción de un episodio, se presenta un menú con opciones para controlar la reproducción (según aplique): reproducir el episodio siguiente o anterior, repetir episodio, seleccionar otro (número de) episodio, y salir del programa.
- Se puede salir del programa pulsando la tecla `ESC` mientras se está en un menú de selección de opciones o ingreso de valores.
- Soporte nativo para sistemas Linux y Windows de 64 bits; y dispositivos Android de 64 bits (aarch64/arm64) con Android 9 como versión mínima.
- Actualización automática del programa mediante la misma línea de comandos.

## Instalación

#### Linux y Windows

Descargar el ejecutable desde las [releases](https://github.com/KNZodiac24/anies-cli/releases) o compilar manualmente el proyecto; y añadir el ejecutable al PATH.

En Linux hay que descomprimir el archivo de las releases con<br>`tar -xzf anies-cli_x.y.z_linux_x86_64.tar.gz`.

<details>
<summary style="font-size: 15pt;"><b>Instalación y uso en Android</b></summary>
<br>

En Android, el programa se puede ejecutar de la misma forma que en PC mediante [Termux](https://play.google.com/store/apps/details?id=com.termux).

Se debe realizar el siguiente proceso para instalar todo por primera vez y dejarlo funcional:
1. Instalar la app de Termux.
2. Abrir Termux y ejecutar la siguiente secuencia de comandos:
    - `pkg upgrade`
    - `curl -L https://github.com/KNZodiac24/anies-cli/releases/download/vX.Y.Z/anies-cli_X.Y.Z_android_aarch64.tar.gz -o anies-cli.tar.gz` (reemplazar X.Y.Z por la última versión disponible).
    - `tar -xzf ./anies-cli.tar.gz -C /data/data/com.termux/files/usr/bin` (Con esto ya está añadido al PATH).
    - `rm ./anies-cli.tar.gz`
    - Seguidamente, comprobar que el programa ya esté instalado ejecutando `anies-cli -h` o `anies-cli -v`
3. Instalar la versión para Android de mpv (véase la sección de Dependencias abajo).
4. Abrir la app de mpv y dirigirse hacia: Ajustes > Avanzado > Editar mpv.conf
5. En Editar mpv.conf colocar: `include=/storage/emulated/0/Android/media/is.xyz.mpv/mpv.conf`; y pulsar Guardar.
6. Aquí puede variar según el dispositivo y la versión de Android, pero esencialmente hay que abrir las Configuraciones del dispositivo, buscar la sección de Aplicaciones o de Permisos y darle a Termux permiso de Archivos (o de Acceso/Administración de todos los Archivos, o similar). Esto es necesario para que funcione la configuración del paso 5, ya que lo que se hace en ese paso es redireccionar el archivo de configuración de mpv hacia una ruta de almacenamiento compartido donde no se necesite permisos elevados para que el programa (desde Termux) pueda leer y modificar el archivo; caso contrario tocaría rootear el dispositivo para acceder al archivo directamente desde el almacenamiento privado de mpv.

Con esto ya se puede utilizar el programa normalmente.

##### Diferencias respecto a la versión de PC

Debido a limitaciones técnicas sobre cómo Android gestiona el ciclo de vida de los procesos de sus aplicaciones mediante Actividades e Intents, la ejecución de la reproducción de un video es un poco diferente.

En la versión de PC, el proceso de reproducción se mantiene controlado hasta que se cierre el reproductor, y cuando lo haga, aparece el menú con las opciones de reproducción disponibles para moverse entre episodios o salir del programa. En Android, si no existe ningún error al abrir el reproductor, devuelve automáticamente una respuesta de ejecución exitosa e inmediatamente se desata del proceso que lo ejecutó, por lo que no es posible controlar si el video que se quiere reproducir está disponible o tiene alguna falla; en otras palabras, no se pueden saber los errores que se producen dentro de mpv como tal.

Por lo cual, lo mejor es hacer que el usuario pueda gestionar manualmente desde el programa lo que quiere hacer con la reproducción del video actual; y por eso, en la versión de Android, se presenta un menú con 2 opciones: Salir de la reproducción actual y Probar otro servidor.
- Con la primera se da por entendido que sí se reprodujo el video sin problemas, por lo que, al seleccionarla, se redirige directamente al menú normal con las opciones para moverse entre episodios y salir del programa.
- Con la segunda opción se asume que no se pudo reproducir el video del episodio, por ende, al seleccionarla, hace que el programa intente reproducir el video pero con el link obtenido de otro servidor. Evidentemente, el número de veces que esta opción se podrá seleccionar dependerá del número de links obtenidos para el video; por lo cual, en caso de que se hayan probado todos los links, se asume que ninguno pudo reproducirse y se saldrá del programa con un estado de error. (Nótese que de igual manera todos los links podrían servir, pero como esta gestión queda en manos del usuario por las limitaciones técnicas, el programa simplemente asume que si se le vuelve a pedir que pruebe otro servidor, pero ya intentó con todos, entonces significa que ninguno valió).
</details>

## Actualización

Se puede actualizar automáticamente el programa ejecutando `anies-cli -u`.

> [!IMPORTANT]
> Esta opción funciona únicamente si se ha añadido el ejecutable a alguna ruta del PATH.

> [!IMPORTANT]
> En Linux y Windows, al utilizar `-u` para actualizar, puede que se necesiten permisos de root/admin dependiendo la ruta del PATH a la que se haya añadido el ejecutable. Lo más conveniente es colocarlo en una ruta donde no se necesiten permisos elevados; pero en caso de haberse añadido a una ruta de ese tipo, se debe:
    - En Linux: ejecutar con `sudo`.
    - En Windows: lo más fácil es abrir la terminal como administrador y ahí ejecutar normalmente `anies-cli -u`.

Luego de haber ejecutado la actualización, verificar que haya sido exitosa con `anies-cli -v`.

## Dependencias

- [curl](https://curl.se) (solo Linux): Puede que ya esté instalado, pero igual es mejor comprobarlo con `curl --version`; si no, se lo puede instalar mediante el gestor de paquetes que utilices.
- [mpv](https://mpv.io): Este es el reproductor de video que se utiliza. Por simplicidad y para generalizar, se busca el ejecutable de mpv en rutas definidas:
    - En Linux el ejecutable debe estar ubicado dentro de `/usr/bin/`. Varios gestores de paquetes lo tienen disponible y lo instalan en esa ruta; pero en caso de instalarlo de otra forma, hay que asegurarse de que esté ubicado ahí.
    - En Windows debe estar dentro de `C:\Program Files\MPV Player\`. Aquí sí hay más variedad para la instalación, pero recomiendo utilizar las builds de shinchiro (que también lo [recomienda](https://mpv.io/installation) mpv). Lo bueno es que se puede instalar fácilmente ejecutando `winget install shinchiro.mpv`, y por defecto lo ubica en la ruta mencionada.
    - En Android se utiliza la app oficial de mpv disponible en la Play Store: [mpv-android](https://play.google.com/store/apps/details?id=is.xyz.mpv).

## Desarrollo y compilación

### Requisitos (Linux/Windows)

- CMake
- [Ninja](https://ninja-build.org/)
- Compilador de C++
> [!NOTE]
> El compilador que se utiliza por defecto al ejecutar el build es `g++`. Para el caso de Windows, se puede utilizar el ejecutable de `g++` que viene incluido en la suite de herramientas y paquetes `MinGW-W64-builds` de [Mingw-w64](https://www.mingw-w64.org/downloads/). Descarga la versión x86_64 de win32 ucrt y añade la carpeta `bin` al PATH.
- Make
> [!NOTE]
> Para Windows se puede utilizar el ejecutable `mingw32-make` que también viene incluido en la suite de herramientas de Mingw-w64.
- Vcpkg [instalado y configurado](https://learn.microsoft.com/vcpkg/get_started/get-started) (seguir las instrucciones solo hasta el primer literal del paso 2); con la variable de entorno `VCPKG_ROOT` definida.

Para la versión de Android se hace compilación cruzada (desde Linux o Windows), por lo que, además de los requisitos anteriores, para compilar esta versión se necesita:

- Android NDK: básicamente es una suite de herramientas para desarrollo nativo de Android; se lo puede [descargar](https://developer.android.com/ndk/downloads?hl=es-419) como un archivo comprimido. Luego de descomprimirlo y obtener la carpeta resultante, se debe definir la variable de entorno `ANDROID_NDK_HOME` con la ruta de dicha carpeta.

> [!TIP]
> En Linux es mejor descomprimirlo mediante consola utilizando `unzip` en lugar de las herramientas predefinidas que puede brindar el entorno de escritorio, ya que a veces estas no suelen resolver bien los archivos que son enlaces simbólicos, los cuales CMake y Vcpkg utilizan para sus toolchains en este caso.

#### Sobre las dependencias de desarrollo

En el vcpkg.json se definen las dependencias que se necesitan para realizar el desarrollo:

- **ctre**: Para la búsqueda y verificación de texto mediante expresiones regulares.
- **curlpp** (definido en CMakeLists): Wrapper de curl para simplificar su uso.
- **botan**: Para la desencriptación de respuestas a ciertas solicitudes de algunos servers.
- **boost-process** (solo Linux y Windows): Para la ejecución controlada del reproductor.
- **curl** (solo Windows y Android): Para el acceso a las funcionalidades de libcurl, las cuales utiliza curlpp para funcionar. En Linux se tiene acceso a libcurl al instalar curl.
- **ftxui**: Para la implementación de los menús de selección y entrada de números mediante una TUI sencilla.

### Proceso

1. Clonar el repo y ejecutar en la carpeta raíz:
    - Linux:
        ```
        make setup
        ```
    - Windows:
        ```
        mingw32-make setup
        ```
    Con esto ya se puede realizar el desarrollo.

    Para la versión de Android es el mismo comando respectivo para cada plataforma pero con la opción `setup-android`.

2. Para compilar el proyecto se ejecuta en la carpeta raíz:
    - Linux:
        ```
        make build
        ```
    - Windows:
        ```
        mingw32-make build
        ```
    Por defecto, el ejecutable resultante se ubicará en la carpeta `build`.

    Similarmente, para la versión de Android es el mismo comando pero con la opción `build-android`, y el ejecutable resultante estará dentro de la carpeta del mismo nombre de la opción.
