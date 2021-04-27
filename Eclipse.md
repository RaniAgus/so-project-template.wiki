# Cómo importar los proyectos desde Eclipse

Para las capturas, utilicé el ejemplo en [utnso-project-example](https://github.com/RaniAgus/utnso-project-example).

## Paso 1

Importar cada proyecto por separado como "Makefile Project with existing code". Sería igual que [como se importa el TP0](https://www.youtube.com/watch?v=PgrORWmUxkI). En el ejemplo serían `client`, `server` y `utils`:

![image](https://user-images.githubusercontent.com/39303639/116172851-dd903500-a6e1-11eb-959f-d18b8a98e61a.png)

Esto permitirá que se pueda compilar y ejecutar cada proyecto fácilmente desde la carpeta correspondiente haciendo `Click derecho > Run As > Local C/C++ Application` la primera vez, y el botoncito de `Run` el resto de las veces.

## Paso 2

En cada módulo (en el ejemplo serían `client` y `server`) hay que hacer `Click derecho > Properties` y luego:

1. `C/C++ General`
2. `Paths and Symbols`
3. `References`
4. Tildar el proyecto de la shared library y `[Active]` como en la captura (en el ejemplo sería `utils`).

![image](https://user-images.githubusercontent.com/39303639/116167136-001c5100-a6d6-11eb-87e6-dc2bf2f9f1c0.png)

Esto hará que Eclipse reconozca a la biblioteca como dependencia, lo que permitirá que funcione el autocompletado y que se verifique si hubo algún cambio en la biblioteca antes de compilar el proyecto.

# FAQ

- ¿Eso es Eclipse? Sí
- [¿Por qué el mío no se ve así?](https://plantillasdememes.com/img/plantillas/por-que-el-mio-no-se-ve-asi1.jpg) Porque tengo instalado un paquete de plugins, [Darkest Dark Theme](https://marketplace.eclipse.org/content/darkest-dark-theme-devstyle). Tranqui, lo único que cambia es visualmente, solo te lo recomiendo si sos un fundamentalista del tema oscuro y tu VM se banca que el Eclipse esté un poquito más cargado de cosas.