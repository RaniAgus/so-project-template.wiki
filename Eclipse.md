# Cómo importar los proyectos desde Eclipse

## Paso 1

Importar cada proyecto por separado como "Makefile Project with existing code". Sería igual que [como se importa el TP0](https://www.youtube.com/watch?v=PgrORWmUxkI). 

## Paso 2

En cada módulo (en el ejemplo serían `client` y `server`) hay que hacer `Click derecho > Properties` y luego:

1. `C/C++ General`
2. `Paths and Symbols`
3. `References`
4. Tildar el proyecto de la shared library y `[Active]` como en la captura (en el ejemplo sería `utils`).

![image](https://user-images.githubusercontent.com/39303639/116167136-001c5100-a6d6-11eb-87e6-dc2bf2f9f1c0.png)

Esto hará que Eclipse reconozca a la biblioteca como dependencia, lo que permitirá que funcione el autocompletado y que se verifique si hubo algún cambio en la biblioteca antes de compilar el proyecto.