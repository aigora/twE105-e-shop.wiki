                                          Función main

`void main()`

La función principal realmente se reduce a un código muy sencillo que simplemente declara las variables y vectores a usar, junto con los ficheros a abrir, y se reduce a una serie de switch-case que llevan a una función u a otra.


                                    Registro de nuevo usuario 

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


                                    Inicio de sesión

```
void login (char *p,int *q)
```
Esta función servirá para que el usuario inicie sesión en una cuenta que ha sido creada previamente. 
Para ello, en la función main tenemos una cadena de caracteres en la que se almacena el nickname y una variable entera, que funciona como bandera para indicar si el usuario ha iniciado o no sesión. Se definen dos punteros que son el input de la función, uno apunta a la cadena y otro a la variable entera, de forma que al iniciarse la sesión deberá quedar guardado el nickname en la cadena y un 1 en la bandera. 
Una vez ocurra esto la sesión está iniciada para este usuario y podrá acceder así a las opciones de compra. 

Para iniciar sesión el programa pedirá al usuario que introduzca su nickname y contraseña, almacenándose en dos cadenas de caracteres, una vez hecho esto el programa deberá comprobar si el nickname y la contraseña son correctos, para ello se abrirá el fichero “registro_usuarios.txt” (explicado anteriormente) en modo lectura y se almacenarán los datos en un vector de estructuras. Hecho esto comprobaremos si el usuario y la contraseña correctos con el código siguiente:

```
while(fscanf(pf,"%[^;];%[^;];%[^;];%[^\n]\n",registrados[n].nombre,registrados[n].apellidos,registrados[n].nickname,registrados[n].password)!=EOF&&flag!=0)
		{
			//Comprobamos usuario y contraseña
			if(strcmp(registrados[n].nickname,nick)==0&&strcmp(registrados[n].password,pass)==0)
			{
				flag=0;
			}
			n++;
		}
		if (flag==0){
			fclose (pf);
			printf("\n\tLa sesi%cn ha sido iniciada satisfactoriamente.\n",162);
			system("pause");
			system("cls");
			printf("\n\tBienvenido de nuevo, %s.\n",nick);
			*q=1;//la bandera que indica que el usuario a iniciado sesión se activa
			fprintf(pf4,"%s\n",nick);
		}
		else
		{
		  printf("\n\t Nickname o contrase%ca incorrectos.\n",164);
		  system("pause");
		  system("cls");
		}
```

Como vemos se hace una comprobación de forma muy similar a la del registro, así mismo, todo el código está contenido en un bucle que se detiene cuando se inicia sesión correctamente.


- Funciones de lectura de ficheros

`void leer_catalogo(producto productos[],int dimension);`
`void leer_clase(clasificacion clasificaciones[],int dimension1);`

Ambas funciones leer_catalogo y leer_clase, simplemente abren ficheros, y los leen utilizando un bucle, para guardarlos en vectores de estructuras, y como tal requieren los vectores y sus dimensiones para poder realizar su cometido. 
Elegimos realizar estas funciones para evitar repetir código al principio de cada función en la que se requiere de los ficheros que se leen.

En leer_catálogo, se leen los ficheros lista_de_productos, que contiene información por lo general más banal sobre el catálogo de productos, como nombre, y especificaciones; y lista_de_productos_1, que contiene el precio y numero disponible de cada objeto.

En leer_clase, se lee el fichero lista_de_tipos, que clasifica los objetos del catálogo, por diferentes categorías especificadas en el fichero.

```
void leer_catalogo(producto productos[],int dimension){
	
int i=0;
int n, h;//auxiliar para lectura de ficheros
	
FILE *pf;
//Abrimos un fichero, en modo lectura en el que se almacenaran los datos de los usuarios
pf=fopen("lista_de_productos_1.txt","r");
//Comprobamos si hay error al abrir el fichero
if(pf==NULL) printf("Error al abrir el fichero lista_de_productos_1.");
	
FILE *df;
//Abrimos un fichero, en modo lectura en el que se almacenaran los datos de los usuarios
df=fopen("lista_de_productos.txt","r");
//Comprobamos si hay error al abrir el fichero
if(df==NULL) printf("Error al abrir el fichero lista_de_productos.");
	
	
for(i=0;i<N;i++)
{
			
n=fscanf(df,"%[^;];%[^;];%[^;];%[^;];%[^;];%[^;];%[^;];%[^\n]\n",
productos[i].tipo,
productos[i].nombre,
productos[i].Especificaciones[0].Descripcion,
productos[i].Especificaciones[1].Descripcion,
productos[i].Especificaciones[2].Descripcion,
productos[i].Especificaciones[3].Descripcion,
productos[i].estado,
productos[i].codigo);//Leemos todos los productos
  			
h=fscanf(pf,"%f;%i\n",
&productos[i].precio,
&productos[i].unidades);//leemos los precios, y el número de unidades
  				
}
  		
fclose(pf); // Cerramos fichero
fclose(df); // Cerramos fichero
}
			
```
```

void leer_clase(clasificacion clasificaciones[],int dimension1){
int i=0;
int n;//auxiliar para lectura de ficheros
	
FILE *tf;
//Abrimos un fichero, en modo lectura en el que se almacenaran los datos de los usuarios
tf=fopen("lista_de_tipos.txt","r");
//Comprobamos si hay error al abrir el fichero
if(tf==NULL) printf("Error al abrir el fichero lista_de_productos.");
	
	
for(i=0;i<M;i++)
{//Leemos la información y la guardamos en un vector de estructuras
		
n=fscanf(tf,"%[^;];%[^;];%i\n",
clasificaciones[i].letra,
clasificaciones[i].TIPO,
&clasificaciones[i].NTIPO);
		
}
  		
fclose(tf); // Cerramos fichero	
}

```

                                         CATÁLOGO
- Opción catálogo completo

` void catalogo_completo(int flag) `
Esta función muestra todos los productos del catalogo,le pasamos como argumento de entrada un flag o bandera que nos indica que el usuario ha iniciado sesión y le podemos dar la opción de realizar una compra. Dentro de la función hacemos un llamado a la función leer_catalogo para poder acceder a la información de los productos. Mediante un bucle for imprimimos todos los productos del catalogo.



- Filtro de precios

` void filtro_precio(int flag); `

La función filtro_precio, como dice su nombre, es una función que filtra el catálogo mostrado en pantalla, sólo mostrando los productos que se encuentren en el rango de precio introducido por el usuario. Esta función simplemente compara el apartado de precio de los vectores de estructuras para ver si éste pertenece al intervalo introducido, y si es el caso, lo imprime por pantalla. La función recibe un flag para ver si el usuario está registrado, ya que es necesario para comprar. Además, esta función finaliza si se cumple el flag activando la función comprando. Elegimos realizar esta función ya que añade un nivel de realismo a la tienda, ya que es una opción muy cómoda para una búsqueda en un rango específico.

```
void filtro_precio(int flag){//Función que filtra el catálogo de manera que solo muestre los objetos que pertenezcan a un intervalo de precios a elegir por el usuario.
float a, b;//Límites de precios a filtrar
int i, flag1=0;//auxiliares
producto productos[N];

leer_catalogo(productos,N);//Leemos el catalogo y guardamos los datos en un vectores de estructuras

printf("Precios\n");
	
do
{
		
printf("Indique los dos extremos del intervalo de precio\n\n");
scanf(" %f %f", &a, &b);		
				
for(i=0;i<N;i++)
{
		
if(productos[i].precio<=b && productos[i].precio>=a) //Comprueba si los precios de cada objeto está dentro del intervalo elegido
{//si se cumple, se imprime el objeto, junto con todas sus especificaciones
				
printf("%s\n\tEspecificaciones:\n\t\t%s\n\t\t%s\n\t\t%s\n\tCodigo: %s\n",
productos[i].nombre,
productos[i].Especificaciones[0].Descripcion,
productos[i].Especificaciones[1].Descripcion,
productos[i].Especificaciones[2].Descripcion,
productos[i].codigo);
	       		
printf("\tPrecio: %f\n\tUnidades: %i\n\n",
productos[i].precio,
productos[i].unidades);
           		
flag1=1;
       		 	
}	
			
}
	
if(flag1==0) printf("No hay ningún objeto en ese rango de precio, por favor intentelo de nuevo.\n\n");
//en caso de que ningun objeto cumpla el intervalo de precio determinado, se solicita un nuevo intervalo
	
}
while(flag1==0);
if(flag==1)
comprando();
else
printf("Para realizar compras debe iniciar sesion\n");
}

```


- Opción ofertas
  `void ofertas(int flag) `
Esta función muestra los productos que están en oferta. Le pasamos como argumento de entrada un flag o bandera que nos indica que el usuario ha iniciado sesión y le podemos dar la opción de realizar una compra.

`m=strcmp(productos[p].estado,letra1)` 

utilizamos la funcion stcmp que compara las cadenas de caracteres del estado del producto y letra1(con contenido: oferta) ,recorremos todos los productos para ver cuales están en oferta y cuales no y según eso mostraslos en pantalla.
- Opción categorías

`void categorias(int flag) `
Esta función muestra las distintas categoría en la que hemos clasificado los productos, le pide al usuario que introduzca la letra del tipo de productos que desea ver y a continuación pasamos a llamar a la función `void evalua(int flag,int j) ` para que nos muestre la lista de productos de la categoría que el usuario desea ver.A continuación el argumento de entrada flag o bandera nos indica si el usuario ha iniciado sesión para poder recién dar la opción de realizar una compra.


                                      REALIZAR UNA COMPRA
- Comprando

`void comprando();`

La función comprando cumple con la finalidad de realizar las compras si el usuario así lo desea. La función te pide si deseas comprar o salir, y si eliges la primera, te pide que introduzcas el código del objeto deseado. En caso de que el código coincida con el de algún objeto, te pide las unidades a comprar, notificando si no hay suficientes en stock, y ofreciendo comprar el máximo posible. En caso de que se decida comprar, o que simplemente, haya suficientes unidades, se reescribirá el fichero lista_de_productos_1, para dejar todo igual menos el numero de unidades del objeto comprado. Una vez hecho esto, se vuelve con un bucle a la opción inicial de comprar, esta vez algo más o salir. Esta función es importantísima ya que es la que define a una tienda, la compra, por lo que nuestro programa requería de ella sí o sí.

El código de la función es muy largo, por lo que se recomienda leer el código dentro de contexto en el programa y apoyarse en los comentarios para su comprensión,


- Mostrar carrito

`void mostrar_carrito(CODE CODIGOS[],int dimension1,int unidades[],int dimension2,int i) ` 
para que imprima los productos del su carrito. Esta función recibe como argumentos de entrada un vector de estructuras llamado CODIGOS que contiene los códigos de los productos de la lista y un vector llamado unidades que contiene las unidades de los productos. Para poder imprimir los productos del carrito nos valemos del siguiente trozo de código

               ```
              do
               {
	    m=strcmp(productos[g].codigo,CODIGOS[j].CODIGOCOMPRA);
	    g++;
	  }while(m!=0);
             printf("%i.%s\t\t\t\t\t",k+1,productos[g].nombre); 
             printf("%i\t\t\t\t\t",unidades[j]);
             printf("%f\n",productos[g].precio*unidades[j]);
              ```

Este trozo compara los código del carrito almacenada en el vector CÓDIGOS con los códigos de toda la lista de productos del catálogo(almacenada en productos[g].codigo). En el momento en el que haya una coincidencia salimos del bucle y acontinuación imprimimos el nombre del producto, las unidades, y el precio 
Esta función llama a su vez a:

la función `void opciones_carrito(CODE CODIGOS[],int dimension1,int unidades[],int dimension2,int i,char nick_usuario[],int dimension3)`  que imprime en pantalla y ejecuta las opciones de 
Modificar la compra:
Cambiar unidades (Permite modificar el número de unidades de los productos de tu carrito)
Quitar productos  (Permite quitar productos de tu carrito,uno por uno)
Anular la compra  (Anula todos los productos de tu lista)
Pagar                      (Para pagar tu compra)
Guardar Lista provisional  (Para guardar la información de tu lista de productos y poder verla otra vez que inicies   
                                               Inicies sesión)
Volver a Menú Principal…

                                   HISTORIAL DEL USUARIO

- Opción de ver el historial completo

`void historial_completo(char nick_usuario[],int dim)`

Esta función muestra todo el historial de compras, tiene como argumento de entrada el nick del usuario para poder imprimir en pantalla solo las compras del usuario. Esta función llama a su vez a la funcion `void leer_historial(historial compras[],int d1,CODE CODIGOS[],int d2,int unidades[],int d3,int *p)` que lee los productos del fichero historial_compras. 
Mediante esta línea de código `m=strcmp(nick_usuario,compras[i].usuario)`  buscamos los productos que son del usuario. Si ese es el caso utilizando un for(n=0;n<val;n++) imprimiré todos los productos de una misma compra secuencialmente, ya que val es el número de productos que hay en cada una de las compras


- Opción de ver el historial por fechas

`void historial_fechas(char nick_usuario[],int dim)`

Esta función da al usuario la opción de ver la compra que hizo según la fecha que el usuario introduzca por el teclado, tiene como argumento de entrada el nick del usuario para poder imprimir en pantalla solo las compras del usuario. Esta función llama a su vez a la funcion `void leer_historial(historial compras[],int d1,CODE CODIGOS[],int d2,int unidades[],int d3,int *p)` que lee los productos del fichero historial_compras.
Mediante esta línea de código `m=strcmp(nick_usuario,compras[i].usuario)`  buscamos los productos que son del usuario. Si ese es el caso, comparo si dicha compra se realizo en la fecha que el usuario desea ve `strcmp(FECHA,compras[i].fecha)` . Si coinciden imprimo el producto, sino, paso a la siguiente línea del historial

- Opción de guardar una lista provisional de compras, acceder a ella en cualquier momento y modificarla

`void ver_lista_provisional(char nick_usuario[],int dim)`

Esta función muestra la lista provisional que el usuario guardo en la sesión anterior. Abrimos el fichero lista_provisional1 para acceder a la información de todas las listas provisionales de los usuario, almacenamos la información en un vector de estructuras lista[100] y en los vectores CODIGOS1[100] y unidades1[100].
Mediante esta línea de código `m=strcmp(nick_usuario,lista[n].usuario)`  buscamos los productos que son del usuario. Si ese es el caso, asignamos la información del producto de la lista a nuevos vectores CODIGOS[100] y unidades[100] (luego los pasaremos como argumentos de entrada a la función mostrar_carrrito)

 	```
 	  strcpy(CODIGOS[i].CODIGOCOMPRA,CODIGOS1[n].CODIGOCOMPRA);
 	   unidades[i]=unidades1[n];
              ```

una vez ya leída, la lista deja de ser provisional y toda la información de la lista(del usuario, que acabamos de leer) debe desaparecer del fichero, para dar espacio a otra futura lista provisional del usuario. Para ello desplazamos la información que iba después de está lista i líneas más abajo(siendo i el número de productos de la lista) con el siguiente trozo de código:

```
  for(j=0;j<=p-n+i;j++)
    {
    	strcpy(lista[n+j].usuario,lista[n+i+j].usuario);//A la posiciona n va el producto que estaba en la posición n+i
    	strcpy(lista[n+j].n_prod,lista[n+i+j].n_prod);
    	strcpy(lista[n+j].fecha,lista[n+i+j].fecha);
    	strcpy(CODIGOS1[n+j].CODIGOCOMPRA,CODIGOS1[n+i+j].CODIGOCOMPRA);
    	unidades1[n+j]=unidades1[n+i+j];
    }
```

Imprimimos la información contenida en el vector de estructuras lista[100] y en los vectores CODIGOS1[100] y unidades1[100] en el mismo fichero lista_provisional1. Y así conseguimos que en el fichero ya no aparezca la lista del usuario que acabamos de leer,  porque luego al llamar a la función `void mostrar_carrito(CODE CODIGOS[],int dimension1,int unidades[],int dimension2,int i) el usuario podrá modificar esta lista, anularla o pagarla. Con lo cual esta lista ya deja de ser provisional hasta que el usuario decida que vuelva a serlo, o podría decidir anularla y no habría problema con eso porque la información de esta la lista del usuario ya no está en el fichero lista_provisional, así que si la anulase ya no podría acceder a la información la próxima vez que inicie sesión, y esta información no estará almacenada en ningún fichero.

                                     FICHEROS
- Explicación más detallada de algunos de los ficheros

- lista_productos.txt almacena la siguiente información de los productos:

 “(tipo);(nombre);(descripciones);(estado);(código) \n ”

-Tipo             (de producto es una letra representativa del productos.Ejemplo Para Consensadores C)

-Nombre           (específico del producto, Ejm Pila de Litio)

-Descripciones    (del producto dimensiones, capacidad, voltaje,etc.Dmos posibilidad a realizar 4 descripciones del
                   producto, si no hay descripciones, ponemos 0)

-Estado           (nos permite saber si el producto está en oferta o no)

-Código           (A cada producto le asociamos un código, el cuál nos permitirá acceder a toda la información del    
                   producto y de esta forma podamos imprimir su nombre en pantalla, saber su precio, unidades   
                   disponibles,etc)  

Ejemplo: C;Condensador ceramico;Capacidad: 1.5 nF;Voltaje:100 V;0;0;oferta;C1


-  lista_productos1.txt almacena la siguiente información de los productos:

“(precio);(unidades)”

-precio          (es el precio de cada producto)

-Unidades        (las disponibles)

Ejemplo: 1.230000;17
 
Nota : Los datos de los productos los guardamos en distintos ficheros y no en uno solo ya que a la hora de leer el fichero con fscanf c++ no nos permitía leer cadena de caracteres y números a la vez, con lo cual ante este problema tuvimos que separar la información en dos ficheros distintos.

- lista_provisional.txt almacena:

- el nick del usuario( preferimos imprimir el nick de los usuarios en un fichero para que la función mostrar_carrito pudiese acceder esta información y pueda enviársela a la función opciones_carrito para que pueda imprimir la lista en el fichero lista_provisional con el nick del usuario. de no haber utilizado este fichero, hubiésemos tenido que pasar al menos 12 veces como argumento de entrada a la cadena de caracteres con el nick del usuario(por todas las funciones del catalogo,así como sus funciones auxiliares( `void evalua `) y comprando), lo cual nos resultaba innecesario)

-  lista_de_tipos.txt almacena :

“(letra);(tipo);(número deproductos de cada tipo)”

-Una letra          (correspondiente al tipo de producto C de Condensadores, P de Pilas. Esta letra nos permite hacer 
                    dentro del catálogo un filtro de categorías, para que así el usuario pueda ver solo los productos de 
                    un determinado tipo)

-El tipo de clasificación           (Condensadores, Pilas, Baterías,etc)

-Número de productos de cada tipo   (Este número nos permite saber cuantos productos de cada tipo tenemos y así 
                                     saber cuantas veces tenemos que imprimir en pantalla)

Ejemplo: C;Condensadores;3

-  lista_provisional1.txt almacena :

“(nick);(número de productos);(fecha);(código);(unidades)”

-Nick del usuario      (nos permite identificar que lista le pertenece a cada usuario)

-Número de productos de la lista

-Fecha                 (en la que se hizo la lista)

-Código del producto   (Si tenemos el código del producto podemos acceder a toda la información del producto)

-Unidades del producto (cuántas unidades el usuario desea comprar)

Ejemplo: magui;2;20/5/2018;C2;12

-  numero_tarjeta.txt almacena :

“(nick);(número de tarjeta);(Pin)”

-Nick del usuario     (el Nick sirve para saberde quien es el número de tarjeta y el pin)

-Número de tarjeta

-Pin 

Ejemplo: magui;56748398;8862

-  historial_compras.txt almacena :

“(nick);(número de compra);(número de productos);(fecha);(código);(unidades)”

-Nick del usuario (para saber de quién es la compra)

-Número de compra

-Número de productos de la lista

-Fecha (en la que se hizo la lista)

-Código del producto (si tenemos el código podemos acceder a toda la información del producto)

-Unidades del producto(número de unidades que se compró)

Ejemplo: magui;2;3;17/5/2019;P1;45

Notas:
- El número de compra es un dato que nos permita diferenciar entre dos compras hechas un mismo día. Esto permite que si por ejemplo el usuario desea ver el historial por fechas, dos compras realizadas el mismo día no se impriman como una sola compra
- El dato número de productos nos permite imprimir secuencialmente con un bucle for los productos de una misma compra.
- El dato de fecha nos permite darle al usuario la opción de ver las compras que hizo según una fecha que introduzca en el teclado

IMPORTANTE !!!
Que para guardar una nueva lista provisional de productos debe anular la lista anterior(si es que tiene una ya guardada)dirigiéndose a Historial\Ver lista provisional de compras
 En Historial solo puede elegir la opción Ver lista provisional de compras si ya ha almacenado anteriormente una lista provisional

Nota : En todo los ficheros la información está separada por ; o saltos de línea










