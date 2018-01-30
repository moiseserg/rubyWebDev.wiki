Rutas dentro de la aplicación
Las rutas generadas por el scaffold son generadas de manera dirtecta  por el controlador, pero deben ser declaradas de manera directa en el archivo **config/routes.rb**. Este archivo es modificado de manera automática por el scaffold, cada vez que se crea un modelo, el scaffold actualiza la lista de modelos en este archivo mismas que son generadas de manera dinámica a partir de las convenciones  de nombrado. 

```rails
Rails.application.routes.draw do
  resources :recipes
end
```

En este archivo, también es posible cambiar directamente la página que saldrá al momento de cargar la raíz del proyecto en el servidor web (http://localhost:3000). 

```rails
Rails.application.routes.draw do
  resources :recipes
  root "recipes#index"
end
```



Para ello, en la figura 14 se agregó la linea 9 que indica que cuando se cargue la raíz del proyecto se ejecute http://localhost:3000/empleados de manera interna.