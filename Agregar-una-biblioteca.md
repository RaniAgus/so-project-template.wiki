# Agregar una biblioteca

Para acceder a funciones de algunas bibliotecas como las  `commons`
hace falta avisarle al [linker](https://linux.die.net/man/1/ld) que las vincule al momento de compilar.

```c
#include <stdlib.h>
#include <stdio.h>
#include <commons/collections/list.h>

int main(int argc, char* argv[]) {
    t_list* names = list_create();
    list_add(names, "Foo");
    list_add(names, "Bar");
    list_add(names, "Baz");

    list_iterate(names, (void*) puts);

    return 0;
}

```

De no hacerlo, nos aparecerá un error similar a este:

```bash
$ make

gcc -Wall -DDEBUG -g -o "bin/project.out" obj/main.o -I./include  
/usr/bin/ld: obj/main.o: in function `main':
/home/utnso/project/src/main.c:6: undefined reference to `commons'
collect2: error: ld returned 1 exit status
make: *** [makefile:31: bin/project.out] Error 1

```

La solución es simplemente agregar la biblioteca que necesites 
a la variable `LIBS` del archivo `settings.mk`.

```bash
# Libraries
LIBS=commons
```

Volvemos a compilar y veremos que `-lcommons` fue agregado al 
comando `gcc` correctamente.

### Próximos pasos
- [[Compartir código entre proyectos]]