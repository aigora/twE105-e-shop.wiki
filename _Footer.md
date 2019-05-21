### Contenido y objetivos iniciales de e-shop

### ¿Cómo funciona el programa?

-  Inicio de sesión y registro de usuario 

`
void registro()
`

Esta función es empleada para permitir el registro de nuevos usuarios, es decir, permite la creación de una cuenta introduciendo una serie de datos, estos son: el nombre, los apellidos, un nickname, una contraseña y la fecha de nacimiento del nuevo usuario. Los datos nombrados con anterioridad, a excepción de la fecha de nacimiento son los datos componentes de una estructura llamada “usuario”. 
```
typedef struct{
    char nombre[60];
    char apellidos[60];
    char nickname[16];
    char password[16];
}usuario;
```
Esta función también utilizará un fichero en el que se almacenarán los datos de los usuarios registrados y se añadirán, si el usuario se registra correctamente, los datos de este, finalizando la creación de su cuenta. Este fichero es “registro_usuarios.txt”, los datos en el mismo están almacenados de la siguiente forma:
“(nombre);(apellidos);(nickname);(password) \n ”
Los almacenamos de esta forma porque facilita el acceso a los datos y su extracción del fichero, ya que como veremos a continuación, necesitaremos extraer los datos de todos los usuarios y almacenarlos en un vector de estructuras.
En un primer momento este fichero será abierto en modo lectura, entonces, pediremos al usuario que introduzca los datos para crear una cuenta, los cuales se irán guardando en una variable usuario llamada “persona1”.







```
//Nombre
printf("\n\tNombre: ");
scanf(" %[^\n][60]",persona1.nombre);
	
//Apellidos
printf("\n\tApellidos: ");
scanf(" %[^\n][60]",persona1.apellidos);
	
//Nickname
printf("\n\tNickname: ");
scanf(" %s[16]",persona1.nickname);
```

Todo el registro estará dentro de un bucle do-while, de forma que si el usuario no se registra correctamente, se volverá a repetir.
Al pedirnos el nickname, el programa comprobará si el nickname introducido ya existe, en cuyo caso gracias a un flag el bucle se volvería a ejecutar.
Para comprobar si el nickname ya existe se emplea un vector de estructuras que almacena los datos de todos los usuarios registrados y el siguiente bucle:
```
While ( fscanf(pf,"%[^;];%[^;];%[^;];%[^\n]\n", registrados[n].nombre, registrados[n].apellidos, registrados[n].nickname, registrados[n].password )!=EOF&&flag!=0)
{
	flag=strcmp(registrados[n].nickname,persona1.nickname);
	n++;
}
if (flag==0) {
	printf("\n\tUsuario ya registrado\n");
	system ("pause");
	system ("cls");
}
else
{
        //Password
        printf("\n\tPassword: ")
        scanf(" %s[16]",persona1.password);
...	
```
Como vemos, el programa recoge los datos de los usuarios almacenados en el fichero y los almacena como datos componentes de estructuras en un vector de estructuras, posteriormente compara el dato del nickname de cada una con el introducido por el usuario, en caso de que haya una repetición flag tomará el valor de 0, y se repetirá el bucle, si por el contrario el nickname está disponible continuará el registro pidiendo al usuario la contraseña.
Una vez hecho lo anterior solo queda comprobar si el usuario es mayor de edad, para ello se ha definido la estructura siguiente:
```
typedef struct{
	int day,month,year;
}fecha;
```
Almacenamos la fecha introducida por el usuario y la comparamos con la fecha actual para comprobar si es o no mayor de edad. Para ello, se empleará la librería time.h:
```
//Necesario para tomar la fecha actual (librería time.h).
time_t t = time(NULL);
//Estructura fecha/ hora actual.
struct tm tm = *localtime(&t);
	
//Variables que almacena el dia de hoy.
int day=tm.tm_mday;
int month=tm.tm_mon+1; //Enero es el mes 0, por lo que sumamos 1.
int year=tm.tm_year+1900; //Hemos de sumar 1900 porque los años se cuentan desde 1900.
	
//Variable que almacena la diferencia entre los datos de la fecha actual y la del nacimiento del usuario.
int diff_year;
int diff_month;
int diff_day;
```
Entonces, compararemos las fechas haciendo uso de condicionales con el siguiente código:
```
//Utilizaremos i como flag para comprobar si el usuario es mayor de edad.
i=0;
	
diff_year = year - nacimiento.year;
diff_month = month - nacimiento.month;
diff_day = day - nacimiento.day;
	
//Calcula si el usuario es mayor de edad.
if(diff_year>=19) i=1;
else if(diff_year==18){
		
		if (diff_month>0) i=1;
		else if(diff_month==0){
					
			if (diff_day>0) i=1;
			else if(diff_day==0) {
				i=1;
				printf("\n \t Oh, hoy es tu cumplea%cos. Felicidades!!",164);
			        }
		}
		
}
```
Como vemos calcula la diferencia en los datos día, mes y año y con estas diferencias acota la edad del usuario hasta determinar si es mayor, menor de edad o si hoy cumple 18 años.
Si el usuario es mayor de edad, el registro se habrá completado. Para ello, en último lugar, abrimos de nuevo el fichero del que hablamos anteriormente esta vez en modo añadir, y añadimos los datos del nuevo usuario, como se muestra a continuación:
```
pf=fopen("registro_usuarios.txt","a");
//Comprobamos si hay error al abrir el fichero
if(pf==NULL) printf("Error al abrir el fichero.");
  
fprintf(pf,"%s;%s;%s;%s\n"
          ,persona1.nombre,persona1.apellidos,persona1.nickname,persona1.password);
```
Con esto abríamos terminado la creación de la nueva cuenta.


### Tutorial de uso