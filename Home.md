# Series de televisión
### Enlace a genmymodel
https://app.genmymodel.com/api/projects/_RfxJ4PvzEe2JlLbgf0QSMg/diagrams/_RfxJ4_vzEe2JlLbgf0QSMg/svg

* `Serie`
>Tiene dos atributos `imagen, nombre` y se relaciona con las clases `Categoria, Persona, Plataforma, SeriesDeTelevision` pero incluye con `Episodio`

* `Categoria`
> Tiene un unico atributo `categoria` y extiende la clase `Serie` de uno a muchos. Se relaciona con la clase `SeriesDeTelevision` de muchos a muchos

* `Persona`
>  Tiene los atributos `nombre, fotografia, descripcion` y le heredan dos clases `Actor, Director`. Se relaciona con `Serie` de muchos a muchos

* `Director`
> Hereda de Persona

* `Actor`
> Hereda de Persona

* `Episodio`
> Tiene los atributos `nombre, resumen, duracion` e incluye de `Serie` de uno a muchos

* `Plataforma` 
> Tiene los atributos `nombre, dominio` y tiene una relación de inclusión con `Plan`. Se realciona con `Serie, SeriesDeTelevisión`

* `Plan`
> Tiene los atributos `precio, tipo` e incluye de `Plataforma` de uno a muchos

* `SeriesDeTelevision`
> No tiene atributos propios, funciona como base de datos para almacenar y manipular las demas clases mediante metodos y se relaciona con `Serie, Persona, Categoria, Plataforma` con un cardinalidad de muchos a muchos
