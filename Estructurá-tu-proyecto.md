## Cómo estructurar tu proyecto

Existen distintas formas válidas de estructurar un makefile project, teniendo en
cuenta que [so-deploy](https://github.com/sisoputnfrba/so-deploy) espera lo
siguiente:

```
.
│  
└─── Project/  
|     └─── makefile  
└─── Dependency/  
      └─── makefile
```

### Estructura por defecto

La estructura por defecto espera que el usuario deje todo el código en `src/` y
deja el binario en `bin/`:
```makefile
.
└─── {ProjectName}/
      └─── bin/
      |     └─── {ProjectName}.out   # Archivo binario final 
      └─── obj/
      |     └─── *.o / *.d           # Archivos generados al compilar
      └─── src/
      |     └─── *.c / *.h           # Código y headers
      └─── makefile
```

Esta estructura se ve representada en el makefile de la siguiente forma:

```makefile
# Project structure
SRCDIR=src/
IDIR=src/
OBJDIR=obj/
BINDIR=bin/
```

### [GuidoDipietro/simple-c-project-layout](https://github.com/GuidoDipietro/simple-c-project-layout)

Esta estructura separa los headers del código en dos carpetas distintas, espera
un archivo `main.c` en la carpeta raíz y también deja el binario ahí mismo:

```makefile
.
└─── {ProjectName}/
      └─── include/
      |     └─── *.h                 # Headers
      └─── obj/
      |     └─── *.o / *.d           # Archivos generados al compilar
      └─── src/
      |     └─── *.c                 # Código
      └─── makefile
      └─── main.c                    # Código del main.c
      └─── {ProjectName}.out         # Archivo binario final 
```

Para esto, debemos editar lo siguiente:

```makefile
# Project structure
SRCDIR=src/
IDIR=include/
OBJDIR=obj/
BINDIR=
```

Además, para que el makefile vaya a buscar el `main.c`, debemos agregarlo 
manualmente acá:
```makefile
# Compiler
SOURCES=main.c $(shell find $(SRCDIR) -iname "*.c" | tr '\n' ' ')
```