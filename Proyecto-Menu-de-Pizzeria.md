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

3. 