Sólo pondré algunos de los pasos de manera general

1. Crear el proyecto 
```ruby
 rails new proyecto  -d mysql 
```

Configurar el archivo `config/database.yml` y usar la siguiente instrucción para generar el proyecto.

```ruby
rake db:create
```


2. Agregar Bootstrap al proyecto

Agregar las gemas necesarias  y la configuración respectiva en los demás archivos.
```ruby
gem 'bootstrap', '~> 4.0.0'
gem 'sprockets-rails', :require => 'sprockets/railtie'
gem 'jquery-rails'
gem 'popper_js', '~> 1.12.9'
```

3. Crear un modelo para las categorias y los productos que están asociados a una categoria:


```
rails generate scaffold Cat nombre:string 
rails generate scaffold Product nombre:string descripcion:string precio:decimal  imagen:string cantidad:integer cat:references 
```

Hacer las migraciones necesarias en la base de datos.

```
rake db:migrate
```

4. Agregar algunas categorias

![nuevo product](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/categorias.png)



5. Modificar los archivos necesarios para crear un formulario que permita crear nuevos productos con las categorías asociadas:

![nuevo product](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/nuevoProducto.png)


6. Agregar la gema CarrierWave

```
gem 'carrierwave'
gem 'mini_magick'

```

Modificar **productos** para poder subir imágenes usando este controlador de tal forma que se puedan agregar imágenes de pizzas a cada producto:

![pi](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/productosPizzas.png)


7. Agregar un selector de archivos (File chooser) en la forma (form) de productos

![pi](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/nuevoProducto02.png)

Deberá visualizarse algo como:
![pi](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/listaProductos.png)


8. Configurar la internacionalización i18n.

![pi](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/i18nNuevoProducto.png)



9. Aplicar estilos de bootstrap a la visualización de la lista de pizzas.

![pi](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/menuPizzeria.png)

10. Así mismo para mostrar la información de cada producto.

![pi](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/Producto.png)
