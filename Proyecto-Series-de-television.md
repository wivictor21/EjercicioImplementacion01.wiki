## Modelo conceptual:

![Diagrama de Clases - Modelo Conceptual ](https://i.ibb.co/6rL8Cj6/Diagrama-de-Clases-Ejercicio-implementacio-n-1-Victor-Huertas.png)

# Glosario de Términos

## Aplicacion:
Esta clase es creada para ser la clase principal en la que puede contener diversas plataformas.

### Metodos:

1. **_mostrarListadoPlataforma()_**: Éste metodo sirve para mostrar el listado de plataformas que hay en la aplicación.

2. **_crearPlataforma()_**: Éste metodo sirve para crear una nueva plataforma.

## Plataforma:
Esta clase es creada para identificar las diversas plataformas que puede tener la aplicacion.

### Atributos:

1. **_nombre:String_**: Éste atributo sirve para indicar el nombre que tengra la plataforma.
2. **_sitioWeb:String_**: Éste atributo sirve para indicar la dirección URL de la plataforma.

### Metodos:

1. **_mostrarListaCategorias()_**: Éste metodo sirve para mostrar el listado de categorias.
2. **_mostrarDetallePlataforma()_**: Éste metodo sirve para mostrar los atributos que tiene la plataforma.
3. **_crearCategoria()_**: Éste metodo sirve para crear una nueva categoria.

## Plan:
Esta clase es creada para identificar los planes de pago que tienen las plataformas.

### Atributos:

1. **_precio:Real_**: Éste atributo sirve para indicar el valor del plan que tiene la plataforma.

## Categoria:
Esta clase es creada para identificar las diferentes categorias de series que pueden haber en una plataforma.

### Atributos:

1. **_nombre_**: Éste atributo sirve para indicar el nombre que tendrá la categoria.

### Metodos:
 
1. **_mostrarListadoSeries()_**: Éste metodo sirve para mostrar el listado de series.
2. **_crearSerie()_**: Éste metodo sirve para crear una nueva serie.

## Serie:
Esta clase es creada para identificar las diferentes series que puede tener una categoria.

### Atributos:

1. **_nombre:String_**: Éste atributo sirve para indicar el nombre que tendrá una serie.
2. **_imagenRepresentativa:String_**: Éste atributo sirve para indicar una imagen representativa de una serie.

### Metodos:

1. **_mostrarDirectores()_**: Éste metodo sirve para mostrar el listado de directores que tendrá una serie.
1. **_mostrarActores()_**: Éste metodo sirve para mostrar el listado de actores que tendrá una serie.
1. **_motrarDetalleSerie()_**: Éste metodo sirve para mostrar los atributos que tiene la serie.
1. **_crearActor()_**: Éste metodo sirve para agregar un nuevo actor a la serie.
1. **_crearDirector()_**: Éste metodo sirve para agregar un nuevo director a la serie.

## Episodio:
Esta clase es creada para identificar las diferentes episodios que tendrá una serie.

### Atributos:

1. **_nombre:String_**: Éste atributo sirve para indicar el nombre que tendrá un episodio.
1. **_resumen:String_**: Éste atributo sirve para indicar el resumen de un episodio.
1. **_duracion:String_**: Éste atributo sirve para indicar la duración que tendrá el capitulo.

## Persona:
Esta clase es creada para identificar las diferentes personas que trabajaran en la serie, esta clase es abstracta por lo que solo se puede implementar sus hijo que son Actor y Director.

### Atributos:

1. **_nombre:String_**: Éste atributo sirve para indicar el nombre que tendrá una persona
1. **_descripcion:String_**: Éste atributo sirve para indicar la descripcion de esa persona
1. **_fotografia:String_**: Éste atributo sirve para indicar la fotografia que tendrá esa persona.


### Metodos:

1. **_mostrarDetalle()_**: Éste metodo sirve para mostrar los atributos que tiene la persona.

## Director:
Esta clase es creada para identificar los directores que tendrá una serie, es una clase hija de Persona por lo que se heredan todos sus atributos, se hereda un metodo abstracto que es mostrarDetalle() para mostrar los atributos de director.

## Actor:
Esta clase es creada para identificar los actores que tendrá una serie, es una clase hija de Persona por lo que se heredan todos sus atributos, se hereda un metodo abstracto que es mostrarDetalle() para mostrar los atributos de actor.