### Caso de uso
Un usuario quiere ver los posteos que estan guardados en el sistema

#### Primer paso
El usuario hace click en la barra lateral la seccion Posts

![](https://image.ibb.co/hqOWX9/2018_09_07.png)

El componente Posts utiliza el servicio postsService para obtener los posts del backend

`ngOnInit() {
    	this.postsService.getPosts()
    	  .subscribe( data => {
    	    this.posts = data;
    	  });
 	}` 

El postsService lanza una request una de las rutas del servidor Laravel, mas precisamente a la ruta /api/posts, la ruta get('posts') esta asociada al controller PostsController y a la funcion index

`Route::get('posts','PostsController@index');`

Desde el PostsController se utiliza la clase Posts que extiende de Eloquent Model (Eloquent es el ORM de Laravel) para traer todo el listado de posts

` public function index(Request $request){
        return response() -> json(Post::all());
    }`

una vez que obtiene todos los posts se lanza un response que lo obtiene el PostsService en el frontend y posteriormente el PostsComponent, luego de esto se utiliza ese response para armar el listado de Posts

` <tr *ngFor="let post of posts"><td > {{posts.id}}</td><td > {{post.content}}</td> <td > {{post.url}}</td> <td > {{post.site}}</td> <td > {{post.creation_date}}</td></tr>`

![](https://preview.ibb.co/cXJvQU/2.png)





