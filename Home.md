# DISTRIBUCIÓN DE ALUMNOS EN UN AULA DE EXAMEN

El trabajo consiste en la distribución de una cantidad de alumnos, máximo 416, en un mismo aula donde se realizarán varias pruebas simultáneamente. Para ello, se realizará un registro previo de los alumnos. Cuando el alumno llegue a la clase se identificará y el programa le imprimirá su examen correspondiente (el de la materia que le toque realizar) y le indicará la butaca que le corresponde en la sala, de manera que no haya exámenes iguales en sitios contiguos. Se basa en el método de la UNED.
Usaremos las librerías y definiremos las variables:
`
#include <stdio.h>
#include <string.h>
#include <conio.h>
#include <windows.h>
#define NUMERO_ALUMNOS_MAX 100`

El programa comienza leyendo el fichero **REGISTRO.txt** y guardando todos los datos que este contiene, gracias a un bucle **while**, en la estructura:

`	struct Registro{

		int matricula;
		char nombre[20];
		char apellidos[50];
		char correo[100];
		int telefono;
		char contrasena[20];
		char contrasena2[20];
		char asignatura;
		int posicion;
}`

Gracias a un contador: **nalumnos**, que empieza en cero y va aumentando su valor por cada línea leída en el fichero, se guardará cada estructura completa dentro del vector `registro_alumno[NUMERO_ALUMNOS_MAX]` en distintas posiciones.

El programa continúa con la función `char menu();`, que imprime el menú de opciones. Las tres opciones posibles para seguir el programa son: registrarse, iniciar sesión o salir y pide al usuario la elección de una de estas para continuar. La función devuelve la opción elegida.

![](https://user-images.githubusercontent.com/36919773/58122439-f2b4dd00-7c09-11e9-87ed-38acf05bc851.png)

En un bucle **do-while** introducimos la función  `char menu();` como base del programa y a partir de ahí, desplegamos un condicional **switch-case**. Según la opción elegida continuará el programa de una forma u otra.


## Si elige la opción A: Registro.

EL programa pedirá al usuario distintos datos que se guardarán en la estructura anterior.
Los datos que debe introducir son: 

1. Matrícula
2. Nombre
3. Apellidos
4. Correo electrónico
5. Teléfono de contacto
6. Contraseña
7. Repita la contraseña

El programa comparará ambas contraseñas con un bucle **do-while** ayudándose de la librería **string.h** y la función **strcmp ** que compara cadenas de caracteres. En el caso de que las contraseñas no coincidan el programa imprimirá por pantalla un mensaje indicando que no coinciden y las volverá a pedir. Se realizará esta acción hasta que ambas coincidan.

![](https://user-images.githubusercontent.com/36919773/58122918-f09f4e00-7c0a-11e9-8a98-1bb920382796.png)

8. Asignatura

Si la asignatura introducida no corresponde con las disponibles, el programa pedirá la asignatura reiteradamente hasta que esa sea correcta.

![](https://user-images.githubusercontent.com/36919773/58122963-0ad92c00-7c0b-11e9-8bbe-c4202bf5c181.png)

Según la asignatura introducida el programa calculará su posición (que utilizaremos mas tarde), gracias a un **switch-case** y distintos contadores y la guardará en la estructura anterior `registro_alumno[nalumnos].posicion`:

`switch (registro_alumno[nalumnos].asignatura){


	case 'Q':{  
		butaca_Q+=5;
		registro_alumno[nalumnos].posicion=butaca_Q;
	break;}
										
	case 'F':{
		butaca_F+=5;
	        registro_alumno[nalumnos].posicion=butaca_F;
	break;}
										
	case 'I':{
		butaca_I+=5; 
		registro_alumno[nalumnos].posicion=butaca_I;
	break;}
										
	case 'A':{
		butaca_A+=5;
		registro_alumno[nalumnos].posicion=butaca_A;
	break;}
										
	case 'E':{
		butaca_E+=5;
		registro_alumno[nalumnos].posicion=butaca_E;
	break;}
	}`

Cuando todos los datos estén introducidos correctamente, se escribirán todos los datos guardados en la estructura, en el fichero **REGISTRO.txt** con ayuda de un bucle **for** y el contador **nalumnos**.

## Si elige la opción B: Iniciar sesión.

El programa pide al usuario el numero de matrícula y la contraseña, y los comparará con los datos guardados en la estructura anterior.

![](https://user-images.githubusercontent.com/36919773/58123003-217f8300-7c0b-11e9-8bbf-0a07f762ccb8.png)

En el caso de que no coincidan, el programa volverá a solicitarlos y dará la opción de recuperar la contraseña mediante el correo electrónico, si elige esta opción el programa le proporcionará su contraseña para volver a introducirla junto al número de matrícula. 

![](https://user-images.githubusercontent.com/36919773/58124633-fb5be200-7c0e-11e9-9999-a88d0b5c55f9.png)

Una vez los datos introducidos sean correctos se iniciará la sesión.

![](https://user-images.githubusercontent.com/36919773/58123011-26dccd80-7c0b-11e9-8447-764b7199aab6.png)

A continuación, el programa imprimirá el número de butaca correspondiente `registro_alumno[nalumnos].posicion`, así como su posición en el aula. Para ello, usaremos la función:
 `void tableroAula(int nbutaca)` , que imprime una matriz indicando el numero de cada fila, así como, la posición y el valor de la butaca asignada. 

![](https://user-images.githubusercontent.com/36919773/58123031-322ff900-7c0b-11e9-95fa-f6183d87cd82.png)

Una vez el usuario sabe su numero de butaca, el programa pasará a imprimir por pantalla el examen correspondiente a la asignatura de la que se va a examinar. Para ello, con un **switch-case** por el que pasaremos el valor de `registro_alumno[nalumnos].asignatura`. El programa abrirá el fichero (en modo lectura) correspondiente al examen de dicha asignatura:

	`switch(registro_alumno[j].asignatura){


		case 'Q':{
			punteroexamen=fopen("EXAMEN_QUIMICA.txt", "r");
		break;}
										
		case 'F':{
			punteroexamen=fopen("EXAMEN_FISICA.txt", "r");
		break;}
										
		case 'I':{
			punteroexamen=fopen("EXAMEN_INFORMATICA.txt", "r");
		break;}
										
		case 'A':{
			punteroexamen=fopen("EXAMEN_ALGEBRA.txt", "r");
		break;}
										
		case 'E':{
			punteroexamen=fopen("EXAMEN_ESTADISTICA.txt", "r");
		break;}
	}
`

Una vez abierto el correspondiente fichero, con un bucle **for** el programa imprimirá por pantalla caracter a caracter todo el contenido de estos ficheros.

![](https://user-images.githubusercontent.com/36919773/58123038-3825da00-7c0b-11e9-9959-9538dbb46091.png)

## Si elige la opción C: Salir.

El programa vuelve al menú de opciones.

![](https://user-images.githubusercontent.com/36919773/58125315-95705a00-7c10-11e9-96ec-d662d7ca3855.png)

## DIAGRAMA DE FLUJO:

![](https://user-images.githubusercontent.com/36919773/58126163-95715980-7c12-11e9-8b17-76574015cdfe.png)



