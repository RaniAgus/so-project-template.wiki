A medida que nuestro TP vaya creciendo, notaremos que hay algunas 
funciones que se repiten entre módulos. El ejemplo más común son las 
definiciones del protocolo de comunicación (cómo levantar un servidor, 
conectarse como cliente, serializar y deserializar mensajes, etc).

Si queremos reutilizar este código en los distintos proyectos del TP,
podemos crear una [static library](https://www.geeksforgeeks.org/static-vs-dynamic-libraries/) e incluirla al momento de 
**compilar** nuestro proyecto.

## Crear un proyecto tipo static library

Similar a un proyecto común, podés crear un proyecto tipo static
library descargando la carpeta `static` de este repo y cambiándole 
el nombre manualmente, o ejecutando el script 
[init.sh](https://raw.githubusercontent.com/RaniAgus/so-project-template/release/v3.0.0/init.sh)
de la siguiente forma:

```bash
$ bash <(wget -qO- https://raw.githubusercontent.com/RaniAgus/so-project-template/release/v3.0.0/init.sh) static
```

Con lo cual ahora en nuestro repo tendremos una estructura 
parecida a esta:

```
.
├── project
│   ├── include
│   ├── src
│   │   └── main.c
│   ├── makefile
│   └── settings.mk
└─── static
    ├── include
    │   └── utils
    │       └── hello.h
    ├── src
    │   └── utils
    │       └── hello.c
    ├── makefile
    └── settings.mk
```

Para compilarla, también haremos `make`:

```
$ make
```

Y, en este caso, generaremos un archivo de extensión `.a` en 
una subcarpeta `bin`:

```
static
├── bin
│   └── libstatic.a
└── obj
    └── utils
        └── hello.o
```

## Agregar una static library en un proyecto existente

Para incluir la biblioteca estática en nuestro proyecto, debemos hacer 
un par de cosas tanto en la configuración como en el código

### Linkear en la configuración

Al igual que con cualquier biblioteca, agregaremos su nombre a la 
variable `LIBS`. Es importante que si ésta depende de otras bibliotecas 
(como las `commons`) escribamos su nombre **delante** de su dependencia:

```bash
# Libraries
LIBS=static commons
```

Sin embargo, aún no terminamos, ya que el [linker](https://linux.die.net/man/1/ld)
(que es el encargado de ir a buscar esa biblioteca) solamente va a buscar
bibliotecas en las siguientes 3 rutas:

```
/lib
/usr/lib
/usr/local/lib
```

Por lo que tendríamos que indicarle que además debe buscar en la
carpeta donde está nuestro archivo `lib{nombre_de_la_static_lib}.a`.
Para esto, debemos editar la variable `STATIC_LIBPATHS` del archivo
`settings.mk` de nuestro proyecto.

```bash
# Custom libraries' paths
STATIC_LIBPATHS=../static
```

Recomiendo hacerlo con rutas relativas como en el ejemplo para que siempre 
vaya un paso atrás y busque una carpeta con el nombre correspondiente, sin 
importar en dónde se encuentre nuestro repo.

### Incluir en el código

Hay dos formas de incluir los headers de la biblioteca en nuestro código.
La que puede sonar más simple es utilizando rutas relativas entre comillas:

```c
// En src/main.c

#include "../../static/include/utils/hello.h"
```

Sin embargo, existe una mejor forma de hacerlo: la variable `STATIC_LIBPATHS` 
que configuramos también permite que el [compilador](https://linux.die.net/man/1/gcc) 
vaya a buscar los headers de la biblioteca a la carpeta `include` donde se 
encuentran. Por lo tanto, también podemos hacer el `#include` de esta forma:

```c
#include <utils/hello.h>
```

> Por esta razón incluí una subcarpeta `utils` entre los `src`, aunque 
> tenerla o no (y con ese nombre) es completamente opcional.

## Próximos pasos

- [[Importar un proyecto tipo biblioteca en Visual Studio Code]]
- [[Importar un proyecto tipo biblioteca en Eclipse]]
- [[Configurar flags para `gcc`]]
