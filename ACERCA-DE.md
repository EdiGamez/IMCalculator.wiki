
Acerca de
IMCalculator es una aplicación web que permite a los usuarios calcular su Índice de Masa Corporal (IMC). Los usuarios pueden registrarse, iniciar sesión, calcular su IMC y ver un historial de sus cálculos de IMC.

**### Proyecto**
El proyecto consta de 10 clases principales y 3 vistas:

Modelo: Usuario, IMC
Repositorio: UsuarioRepository, IMCRepository
Servicio: UsuarioService, IMCService
Controlador: UsuarioController, IMCController
Excepción: UsuarioNullException, UsuarioAlreadyExistsException
Vistas: login.html, registro.html, imc.html

**## Modelo**
Este paquete contiene las clases Usuario e IMC, que representan las entidades que se almacenan en la base de datos.

Usuario: Esta clase representa a un usuario en la aplicación. Contiene campos para el nombre de usuario, la contraseña, la edad, la estatura, el nombre, el apellido y el sexo. También incluye métodos getter y setter para cada campo.

IMC: Esta clase representa un cálculo del Índice de Masa Corporal (IMC) de un usuario. Contiene campos para el usuario, la masa corporal, el valor del IMC y la fecha del cálculo. También incluye métodos getter y setter para cada campo.

**## Repositorio**

Este paquete contiene las interfaces UsuarioRepository e IMCRepository, que proporcionan métodos para interactuar con la base de datos

UsuarioRepository: Esta interfaz extiende JpaRepository y proporciona métodos para buscar usuarios por nombre de usuario y verificar la existencia de un usuario por nombre de usuario.

IMCRepository: Esta interfaz extiende JpaRepository y proporciona métodos para verificar la existencia de un registro de IMC por ID y para buscar registros de IMC por usuario, ordenados por fecha en orden descendente.

**## Servicio**

Este paquete contiene las clases UsuarioService e IMCService, que encapsulan la lógica de negocio de la aplicación.

UsuarioService: Esta clase encapsula la lógica de negocio relacionada con los usuarios. Proporciona métodos para registrar usuarios, iniciar sesión, verificar la existencia de un nombre de usuario y obtener el usuario actual de la sesión.

IMCService: Esta clase encapsula la lógica de negocio relacionada con el cálculo del IMC. Proporciona métodos para guardar un cálculo de IMC y obtener el historial de cálculos de IMC de un usuario.

**## Controlador**

Este paquete contiene las clases UsuarioController e IMCController, que manejan las solicitudes HTTP de los usuarios y actualizan el modelo y la vista en consecuencia.

UsuarioController: Este controlador maneja las solicitudes HTTP relacionadas con los usuarios. Proporciona métodos para manejar las solicitudes de inicio de sesión, registro y cierre de sesión.

IMCController: Este controlador maneja las solicitudes HTTP relacionadas con el cálculo del IMC. Proporciona métodos para manejar las solicitudes de cálculo del IMC.

**## Excepción**

Este paquete contiene las clases UsuarioNullException y UsuarioAlreadyExistsException, que son excepciones personalizadas que se lanzan cuando ocurren ciertos errores en la aplicación.

UsuarioNullException: Esta es una excepción personalizada que se lanza cuando el usuario es null.

UsuarioAlreadyExistsException: Esta es una excepción personalizada que se lanza cuando el nombre de usuario ya existe.

**## Vistas**
Las vistas de la aplicación están compuestas por tres archivos HTML principales que definen la interfaz de usuario de la aplicación

registro.html: Esta vista permite a los usuarios registrarse en la aplicación. Contiene un formulario de registro con campos para el nombre, apellido, edad, estatura, sexo, nombre de usuario y contraseña.

login.html: Esta vista permite a los usuarios iniciar sesión en la aplicación. Contiene un formulario de inicio de sesión con campos para el nombre de usuario y la contraseña.

imc.html: Esta vista permite a los usuarios calcular su IMC y ver un historial de sus cálculos de IMC. Contiene un formulario para calcular el IMC y una tabla para mostrar el historial de IMC.
  -
**[GO TO DIAGRAMAS](https://github.com/EdiGamez/IMCalculator/wiki/diagramas)     [GO TO GUIA](https://github.com/EdiGamez/IMCalculator/wiki/guia)**