# 1. Tecnología: 
El componente se ha diseñado con tecnología **Blazor**, para ser utilizado en aplicaciones del tipo “**blazor server side**” en cuanto al lenguaje es **C#**. El desarrollo se llevó a cabo utilizando  “**Visual Studio 2019**” como IDE (Entorno de Desarrollo Integrado).

# 2. Uso básico:
En caso de no establecerse las propiedades, el componente “**TMultiSelectTore**” las inicializara con valores por defecto (default values).

![](https://github.com/HoracioAldoTore/blazor-multi-select/blob/main/MultiSelect/ImageDocumentation/UsoBasico.png)

# 3. Lista de ítems:
La propiedad “**Items**” nos permite establecer la lista que el componente debe manejar. Podemos ver que el “**Volvo**” está marcado ya que la propiedad “**Checked**” así lo indica.

![](https://github.com/HoracioAldoTore/blazor-multi-select/blob/main/MultiSelect/ImageDocumentation/Lista%20de%20items.png)

# 4. Propiedades:
La siguiente imagen presenta algunas de las propiedades y su correspondiente impacto en el componente.

![](https://github.com/HoracioAldoTore/blazor-multi-select/blob/main/MultiSelect/ImageDocumentation/Propiedades.png)

# 5. Visibilidad y ocultamiento:
Las propiedades que inician con el prefijo “**Visible**”, nos permiten ocultar funcionalidad no deseada. El ejemplo siguiente muestra la propiedad “**VisibleSearch**” establecida como verdadero, razón por la cual el comportamiento de búsqueda de ítems por parte de su texto, es otorgado al componente. En contraposición a las propiedades “**VisibleViewOnlyChecked**="false"” y “**VisibleCheckAll**="false"”, que desactivan la funcionalidad  de filtro por ítems marcados y el marcado automático de todos los ítems, respectivamente.

![](https://github.com/HoracioAldoTore/blazor-multi-select/blob/main/MultiSelect/ImageDocumentation/Visibilidad%20y%20ocultamiento.png)

# 6. Evento OnCheckChange:
El evento se dispara cada vez que un ítem es marcado o desmarcado. El siguiente código muestra un método de atención al evento “**OnCheckChange**”, que recibe como parámetro el ítem que ha cambiado de estado.

![](https://github.com/HoracioAldoTore/blazor-multi-select/blob/main/MultiSelect/ImageDocumentation/Evento%20OnCheckChange.png)

# 7. Archivos: 
El componente consta de tres archivos de código, “**TItem.cs**”, “**TMultiSelectTore.razor**” y “**TOrderByTypes.cs**” que se encuentran en el directorio “**ComponentMultiSelectTore**”. En al archivo “Pages\Index.razor”, encontrara un ejemplo de uso del componente embebido dentro de una página con sus propiedades y eventos. Puede el desarrollador estudiar el código, modificarlo y mejorarlo ya que el mismo se encuentra abierto (Open Source).

![](https://github.com/HoracioAldoTore/blazor-multi-select/blob/main/MultiSelect/ImageDocumentation/Archivos.png)

# 8. Relación entre los archivos y el código:
Podemos ver como el nombre de los archivos coinciden con los de las clases y del propio componente.

![](https://github.com/HoracioAldoTore/blazor-multi-select/blob/main/MultiSelect/ImageDocumentation/Relacion%20entre%20los%20archivos%20y%20el%20codigo.png)

# 9. Order By: 
Mediante una enumeración, la propiedad “OrderBy” nos permite darle un orden a los ítems de la lista. Siendo esta propiedad opcional y su valor por defecto “TOrderByTypes.Nothing”, sin orden. Pudiendo tomar alguno de los siguientes valores:

a) **Label**: Ordena por la etiqueta o texto que ve el usuario.

b) **Value**: Ordena por el valor, no es visto por el usuario.

c) **Checked**: Muestra los ítems marcados primero y los no marcados después.

d) **Nothing**: No ordena, respetando de esta manera el orden natural o predefinido en la lista de ítems.

![](https://github.com/HoracioAldoTore/blazor-multi-select/blob/main/MultiSelect/ImageDocumentation/Order%20By.png)

# 10. Cantidad de ítems:
Se han realizado pruebas con listas de 1000 ítems y la performance es, ¿Cómo decirlo?, hunamente usable, en cuanto a los tiempos de respuesta de la carga inicial y de las búsquedas, aunque estos tiempos dependerán de la potencia de la maquina sobre la que se esté ejecutando el código.

# 11. Accediendo al listado de ítems:
Puede acceder al listado de ítems mediante una referencia al componente y luego accediendo a su propiedad “**Items**” para determinar cuál está marcado y cual no. Otra manera es suscribirse utilizar el evento “**OnCheckChange**” ya visto en este documento.

![](https://github.com/HoracioAldoTore/blazor-multi-select/blob/main/MultiSelect/ImageDocumentation/Accediendo%20al%20listado%20de%20items.png)

