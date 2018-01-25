## Instrucciones

Usando el siguiente link: [Bootstrap Ruby Gem](https://github.com/twbs/bootstrap-rubygem).

Supongamos un nuevo ejemplo:

```ruby
$ rails new ejemplo -d mysql
      create  
      create  README.md
      create  Rakefile
      create  config.ru
      create  .gitignore

      ...
```

Enseguida se genera la base de datos:

```ruby
$ cd ejemplo
$ rake db:create
``` 

Supongamos que se desea crear recetas de cocina:

```ruby
rails g scaffold Recipe tittle:string instructions:text 
Running via Spring preloader in process 5579
      invoke  active_record
      create    db/migrate/20180125005150_create_recipes.rb
      create    app/models/recipe.rb
      invoke    test_unit
      create      test/models/recipe_test.rb
      create      test/fixtures/recipes.yml
      invoke  resource_route
       route    resources :recipes
      invoke  scaffold_controller
      create    app/controllers/recipes_controller.rb
      invoke    erb
      create      app/views/recipes
      create      app/views/recipes/index.html.erb
      create      app/views/recipes/edit.html.erb
      create      app/views/recipes/show.html.erb
      create      app/views/recipes/new.html.erb
      create      app/views/recipes/_form.html.erb
      invoke    test_unit
      create      test/controllers/recipes_controller_test.rb
      invoke    helper
      create      app/helpers/recipes_helper.rb
      invoke      test_unit
      invoke    jbuilder
      create      app/views/recipes/index.json.jbuilder
      create      app/views/recipes/show.json.jbuilder
      create      app/views/recipes/_recipe.json.jbuilder
      invoke  test_unit
      create    test/system/recipes_test.rb
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/recipes.coffee
      invoke    scss
      create      app/assets/stylesheets/recipes.scss
      invoke  scss
      create    app/assets/stylesheets/scaffolds.scss

```

No olvidar migrar la base de datos:

```ruby
$ rake db:migrate
== 20180125005150 CreateRecipes: migrating ====================================
-- create_table(:recipes)
   -> 0.0022s
== 20180125005150 CreateRecipes: migrated (0.0024s) ===========================
```

## Agregando la gema de bootstrap 4

Se usará la información de [bootstrap rubygem](https://github.com/twbs/bootstrap-rubygem#bootstrap-ruby-gem--)

1. Agregar  bootstrap al archivo **Gemfile** (en la raíz del proyecto):

```
gem 'bootstrap', '~> 4.0.0'
```

y ejecutar la siguiente línea en la raíz del proyecto para instalar la gema.

```
bundle install 
```

## Importando bootstrap


Modificar el archivo `app/assets/stylesheets/application.scss`,  agregar al final el siguiente fragmento:

```
@import "bootstrap";
```



