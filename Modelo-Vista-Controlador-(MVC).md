El patrón arquitectónico MVC [[5]]( http://ruby.railstutorial.org/ruby-on-rails-tutorial-book#sec-mvc) busca la separación entre la lógica de la aplicación  y la lógica de la presentación de la información asociada a una interfaz gráfica (GUI). 


Al momento de interactuar con una aplicación en Rails el navegador envía una solicitud HTTP que es recibida por el controlador que se encarga de reaccionar de acuerdo a la solicitud. En algunos casos el controlador es sólo una página estática (por ejemplo un index.html para la aplicación) o en la mayoría de los casos se encarga de enviar los parámetros de la consulta al modelo que responde con datos obtenidos de una base de datos.  Los datos resultantes son enviados a la Vista que les da formato, regresan al controlador y son enviados en formato HTML al navegador para su posterior presentación.


![MVC](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/mvc.png)


##  Archivos que implementan MVC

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

![errorEm](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/errorNuevoEmpleado.png)



Revisar la siguiente referencia para mayor detalle [Active Record Validations](http://guides.rubyonrails.org/active_record_validations.html)




### Vista

Entre los archivos que se generan para la vista, destaca el archivo `_form.html.erb` en la carpeta **app/views/empleado/**,  este archivo contiene una forma que se cargará cada que se desee crear un nuevo Empleado o editar (update) su contenido. El formato ERB es interno de Ruby, significa *Embedded Ruby*  sirve para evaluar código Ruby y generar código HTML  de manera dinámica - de manera similar a PHP.

```erb
<%= form_with(model: empleado, local: true) do |form| %>
  <% if empleado.errors.any? %>
    <div id="error_explanation">
      <h2><%= pluralize(empleado.errors.count, "error") %> prohibited this empleado from being saved:</h2>

      <ul>
      <% empleado.errors.full_messages.each do |message| %>
        <li><%= message %></li>
      <% end %>
      </ul>
    </div>
  <% end %>

  <div class="field">
    <%= form.label :nombre %>
    <%= form.text_field :nombre, id: :empleado_nombre %>
  </div>

  <div class="field">
    <%= form.label :direccion %>
    <%= form.text_area :direccion, id: :empleado_direccion %>
  </div>

  <div class="field">
    <%= form.label :edad %>
    <%= form.number_field :edad, id: :empleado_edad %>
  </div>

  <div class="actions">
    <%= form.submit %>
  </div>
<% end %>
```


Otro archivo generado en esta carpeta es el archivo `index.html.erb`, éste se ejecuta para listar a todos los empleados (invoca a Empleado.all de manera interna) y muestra en una tabla los datos de los empleados actuales en la tabla. Además genera de manera automática las ligas para poder Crear un nuevo Empleado, Mostrar, Modificar y Eliminar algún Empleado seleccionado. A esto se le llama **CRUD (Create, Read, Update, Remove)* por sus siglas en inglés.

```erb
<p id="notice"><%= notice %></p>

<h1>Empleados</h1>

<table class="table table-striped">
  <thead>
    <tr class="bg-ligt" >
      <th>Nombre</th>
      <th>Direccion</th>
      <th>Edad</th>
      <th colspan="3" class="text-center">Comandos</th>
    </tr>
  </thead>

  <tbody>
    <% @empleados.each do |empleado| %>
      <tr>
        <td><%= empleado.nombre %></td>
        <td><%= empleado.direccion %></td>
        <td><%= empleado.edad %></td>
        <td><%= link_to ' Mostrar', empleado, :class => 'btn  btn-success btn-sm fa fa-cart-arrow-down'  %>	  </td>
        <td><%= link_to 'Edit', edit_empleado_path(empleado), :class => 'btn  btn-info btn-sm'  %></td>
        <td><%= link_to 'Destroy', empleado, method: :delete, data: { confirm: 'Estas seguro?' }, :class => 'btn  btn-danger btn-sm'  %></td>

      </tr>
    <% end %>
  </tbody>
</table>

<br>

<%= link_to 'Nuevo empleado', new_empleado_path %>

```


### Controlador
El archivo `controllers/empleados_controller.rb` contiene el controlador para el empleado que consiste en la lógica que manipulará al modelo. 

Por ejemplo al momento de crear un empleado se ejecuta la instrucción **save** de la variable `@empleado` (@ implica que es una instancia interna de tipo empleado y ejecuta el método **save** para guardarlo en la tabla), si se puede guardar el empleado genera un mensaje de éxito en este caso `'Empleado was successfully created.'`, en caso contrario manda un mensaje de error. Algo análogo sucede al momento de actualizar (update) un empleado.


```ruby
class EmpleadosController < ApplicationController
  before_action :set_empleado, only: [:show, :edit, :update, :destroy]

  # GET /empleados
  # GET /empleados.json
  def index
    @empleados = Empleado.all
  end

  # GET /empleados/1
  # GET /empleados/1.json
  def show
  end

  # GET /empleados/new
  def new
    @empleado = Empleado.new
  end

  # GET /empleados/1/edit
  def edit
  end

  # POST /empleados
  # POST /empleados.json
  def create
    @empleado = Empleado.new(empleado_params)

    respond_to do |format|
      if @empleado.save
        format.html { redirect_to @empleado, notice: 'Empleado was successfully created.' }
        format.json { render :show, status: :created, location: @empleado }
      else
        format.html { render :new }
        format.json { render json: @empleado.errors, status: :unprocessable_entity }
      end
    end
  end

  # PATCH/PUT /empleados/1
  # PATCH/PUT /empleados/1.json
  def update
    respond_to do |format|
      if @empleado.update(empleado_params)
        format.html { redirect_to @empleado, notice: 'Empleado was successfully updated.' }
        format.json { render :show, status: :ok, location: @empleado }
      else
        format.html { render :edit }
        format.json { render json: @empleado.errors, status: :unprocessable_entity }
      end
    end
  end

  # DELETE /empleados/1
  # DELETE /empleados/1.json
  def destroy
    @empleado.destroy
    respond_to do |format|
      format.html { redirect_to empleados_url, notice: 'Empleado was successfully destroyed.' }
      format.json { head :no_content }
    end
  end

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_empleado
      @empleado = Empleado.find(params[:id])
    end

    # Never trust parameters from the scary internet, only allow the white list through.
    def empleado_params
      params.require(:empleado).permit(:nombre, :direccion, :edad)
    end
end

```

# Validaciones

Las validaciones son métodos que ayudan a asegurarse que los datos que se van a introducir a la base de datos son correctos bajo ciertas especificaciones.  Son una forma conveniente de probar y mantener la base de datos consistente. Rails implementa a nivel del modelo una cantidad que se puede considera que cumple con la mayoría de las circunstancias [7](http://guides.rubyonrails.org/active_record_validations.html)

Los modelos contienen información acerca de las características que pueden ser valores de distintos tipos. Por ejemplo las edades son enteros, por sentido común no se manejan con decimales y tampoco se manejan edades negativas. Dentro del modelo es posible agregar lo que se conoce como validaciones. Algunas validaciones frecuentes son para direcciones de correo (que contengan una arroba), las letras la inicio y posteriormente una fecha válida en el formato YYYYMMDD y una posible homoclave para el RFC, una estructura específica para la  CURP,  longitudes mínimas o máximas de una cadena de texto, inclusive valores mínimos o máximos para alguna cantidad numérica ingresada.


Las validaciones pueden ser ejecutadas al momento de crear instancias de un objeto en memoria  (new) o al momento de insertar o actualizar un registro en la base de datos. Las validaciones son ejecutadas antes de insertar los objetos a la base de datos, para evitar la inserción de objetos inválidos (create, create!, save, save!, update, update!).

Existen algunos métodos que ignoran las validaciones y pueden introducir un estado inconsistente a la base de datos, algunos de ellos son [7](http://guides.rubyonrails.org/active_record_validations.html):

* decrement!
* decrement_counter
* increment!
* increment_counter
* toggle!
* touch
* update_all
* update_attribute
* update_column
* update_columns
* update_counters

`save` también puede ser invocado con el parámetro validate: false para que ignore las validaciones.

```
save(validate: false)
```

El método valid? puede ser usado para verificar la válidez de un objeto, este método regresa true o false como resultado de la validación de validez del objeto.

```
class Empleado < ActiveRecord::Base
  validates :nombre, presence: true
end
```
 
Si se ejecuta en consola, el método valid? arrojará :

```
Empleado.create(nombre: "Juan").valid? 
   (0.1ms)  begin transaction 
  SQL (32.8ms)  INSERT INTO "empleados" ("created_at", "nombre", "updated_at") VALUES (?, ?, ?)  [["created_at", Mon, 10 Feb 2014 13:22:36 UTC +00:00], ["nombre", "Juan"], ["updated_at", Mon, 10 Feb 2014 13:22:36 UTC +00:00]] 
   (134.2ms)  commit transaction 
```

```
Empleado.create(nombre: nil).valid? 
   (0.2ms)  begin transaction 
[deprecated] I18n.enforce_available_locales will default to true in the future. If you really want to skip validation of your locale you can set I18n.enforce_available_locales = false to avoid this message. 
   (0.1ms)  rollback transaction 
 => false 
```

Las validaciones pueden ser ejecutadas después de crear una instancia del objeto en memoria con new en el siguiente ejemplo se puede apreciar la validez del objeto en p. Después de crear el objeto (tiene nombre = nil) no es válido, pero al asignarle un nombre, pasa a ser válido. Al momento de crear un objeto q, igualmente no es válido y si se intenta almacenar en la tabla no se podrá completar la transacción.

```ruby
2.0.0-p247 :009 >  p= Empleado.new 
 => #<Empleado id: nil, nombre: nil, direccion: nil, edad: nil, created_at: nil, updated_at: nil> 
2.0.0-p247 :010 > p.errors.messages 
 => {} 
2.0.0-p247 :011 > p.valid? 
 => false 
2.0.0-p247 :012 > p.nombre='Pedro' 
 => "Pedro" 
2.0.0-p247 :013 > p.valid? 
 => true  
2.0.0-p247 :014 > q = Empleado.new 
 => #<Empleado id: nil, nombre: nil, direccion: nil, edad: nil, created_at: nil, updated_at: nil> 
2.0.0-p247 :015 > q.save 
   (0.2ms)  begin transaction 
   (0.1ms)  rollback transaction 
 => false 
```
