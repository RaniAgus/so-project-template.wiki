# Primeros pasos

Podés crear un proyecto descargando la carpeta `project` de este repo
y cambiándole el nombre manualmente, o ejecutando el script 
[init.sh](https://raw.githubusercontent.com/RaniAgus/so-project-template/release/v3.0.0/init.sh)
de la siguiente forma:

```bash
$ bash <(wget -qO- https://raw.githubusercontent.com/RaniAgus/so-project-template/release/v3.0.0/init.sh) project
```

Esta carpeta contiene todos los archivos necesarios para crear un
"hello world":

```bash
$ cd project
$ tree .
.
├── include
├── src
│   └── main.c
├── makefile
└── settings.mk
```

Una breve explicación de cada uno:

| Archivo     | Descripción                                                                |
| ----------- | -------------------------------------------------------------------------- |
| include     | Carpeta en donde vamos a dejar todos los headers (.h) del proyecto         |
| src         | Carpeta en donde vamos a dejar todos los archivos fuente (.c) del proyecto |
| makefile    | Makefile utilizado para compilar el proyecto                               |
| settings.mk | Configuración extra del proyecto (aprenderemos más a lo largo de la guía)  | 

Podemos compilar el proyecto desde la consola usando `make`:

```bash
$ make
```

Lo cual creará dos directorios con archivos dentro:

```
.
├── bin
│   └── project.out
└── obj
    └── main.o
```

| Directorio | Descripción                                                                          |
| ---------- | ------------------------------------------------------------------------------------ |
| obj        | Carpeta en donde el compilador deja todos los archivos intermedios en la compilación |
| bin        | Carpeta en donde se guarda el ejecutable final                                       | 

Entonces, para ejecutar el archivo compilado sin cambiar de 
carpeta con `cd` podemos hacer `./bin/{nombre_del_proyecto}.out`:

```bash
$ ./bin/project.out
Hello world!!
```

## Próximos pasos
- [Importar un projecto con Makefile en Eclipse (video)](https://www.youtube.com/watch?v=PgrORWmUxkI)
- [[Importar un proyecto con Makefile en Visual Studio Code]]
- [[Agregar una biblioteca]]

