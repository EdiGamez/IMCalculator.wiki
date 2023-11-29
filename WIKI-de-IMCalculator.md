**### Wiki de IMCalculator**
Acerca de
IMCalculator es una aplicación web que permite a los usuarios calcular su Índice de Masa Corporal (IMC). Los usuarios pueden registrarse, iniciar sesión, calcular su IMC y ver un historial de sus cálculos de IMC.

**### Proyecto**
El proyecto consta de 10 clases principales:

Modelo: Usuario, IMC
Repositorio: UsuarioRepository, IMCRepository
Servicio: UsuarioService, IMCService
Controlador: UsuarioController, IMCController
Excepción: UsuarioNullException, UsuarioAlreadyExistsException

**## Modelo**
Las clases Usuario e IMC forman parte del modelo. Estas clases representan las entidades que se almacenan en la base de datos.

**## Repositorio**
Las interfaces UsuarioRepository e IMCRepository proporcionan métodos para interactuar con la base de datos.

**## Servicio**
Las clases UsuarioService e IMCService encapsulan la lógica de negocio de la aplicación.

**## Controlador**
Las clases UsuarioController e IMCController manejan las solicitudes HTTP de los usuarios y actualizan el modelo y la vista en consecuencia.

**## Excepción**
Las clases UsuarioNullException y UsuarioAlreadyExistsException se lanzan cuando ocurren ciertos errores en la aplicación.

**## ### Diseño de la base de datos**
La base de datos de la aplicación consta de dos tablas: usuario e imc. La tabla usuario almacena la información de los usuarios y la tabla imc almacena los cálculos de IMC de los usuarios. Hay una relación de muchos a uno entre la tabla imc y la tabla usuario, lo que significa que un usuario puede tener muchos cálculos de IMC.

**## Diagrama de clases**
Aquí puedes encontrar el diagrama de clases de la aplicación:

![Diagrama de clases]

**## Diagrama de la base de datos**
Aquí puedes encontrar el diagrama de la base de datos:

*## ![Diagrama de la base de datos]******

**## Guías**
En esta sección, encontrarás guías paso a paso sobre cómo realizar tareas comunes en la aplicación, como registrarte, iniciar sesión, calcular tu IMC y ver tu historial de IMC.