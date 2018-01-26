El patrón arquitectónico MVC [[5]]( http://ruby.railstutorial.org/ruby-on-rails-tutorial-book#sec-mvc) busca la separación entre la lógica de la aplicación  y la lógica de la presentación de la información asociada a una interfaz gráfica (GUI). 


Al momento de interactuar con una aplicación en Rails el navegador envía una solicitud HTTP que es recibida por el controlador que se encarga de reaccionar de acuerdo a la solicitud. En algunos casos el controlador es sólo una página estática (por ejemplo un index.html para la aplicación) o en la mayoría de los casos se encarga de enviar los parámetros de la consulta al modelo que responde con datos obtenidos de una base de datos.  Los datos resultantes son enviados a la Vista que les da formato, regresan al controlador y son enviados en formato HTML al navegador para su posterior presentación.


![MVC](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/mvc.png)


##  archivos que implementan MVC

### Modelo
Dentro de la carpeta **app/models** se crea el archivo `empleado.rb`. A este archivo se le agregan comúnmente validaciones para controlar que los valores que se intenten asignar sean correctos basados en el entorno de la aplicación. Por ejemplo, edades no pueden ser negativas, el RFC que debe empezar con letras y tener una fecha válida, etc.

```ruby
class Empleado < ApplicationRecord
end
```

En esta caso, suponga la validación de existencia de un nombre para un empleado:

```ruby
class Empleado < ApplicationRecord
	  validates :nombre, presence: true
end
```

Si se intenta crear un empleado sin introducir el nombre, genera el siguiente error:

[errorEm](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/errorNuevoEmpleado.png)



Revisar la siguiente referencia para mayor detalle [Active Record Validations](http://guides.rubyonrails.org/active_record_validations.html)




### Vista

Entre los archivos que se generan para la vista, destaca el archivo `_form.html.erb` este archivo contiene una forma que se cargará cada que se desee crear un nuevo Empleado o editar (update) su contenido. El formato ERB es interno de Ruby, significa *Embedded Ruby*  sirve para evaluar código Ruby y generar código HTML  de manera dinámica – de manera similar a PHP.

