Translating the forge docs block states to spanish because I don't want to miss any point. 

# Block States aspañol

Por favor, lee toda esta guia antes de empezar a a programar. Tus conocimientos serán mas comprehensivos y correctos que si vas a salto de mata. Esta guia está diseñada para un nivel introductorio de los Block States. Si ya sabes lo que son los Extended States, notarás que estoy haciendo presumciones muy simples aqui debajo. Es intencional y tiene por objetivo no agobiar a los novatos con información que no necesitan inmediatamente. Si no sabes que son los Extended States, entonces sigue a delante y ya llegarás a ese punto al final. 
## Motivacion 

En minecraft 1.8 y superiores, la directa manipulacion de bloques y valores de metadate han sido abstraidos en una forma que se conoce como blockstates. La premisa de este sistema es eliminar el uso y manipulacion de numeros de metadatos en bruto, los cuales no son descriptivos ni llevan consigo un significado. 
Por ejemplo, considera este switch para un bloque cualquiera que puede encararse en una direccion y estar sobre la mitad del espacio de un bloque. 

```
switch(meta) {

  case 0: // está al sur y en la mitad inferior del bloque. 
  case 1: // está al sur y en la mitad superior del bloque
  case 2: // está al norte y en la mitad inferior del bloque
  case 3: // está al norte y en la mitad superior del bloque
  ... etc.
}
```

Los numeros en si no llevan ningún significado. Si los comentarios no estuviesen ahi, no tendrías ni idea de que es cada número. 
## Una nueva forma de pensar

Y qué tal si, en vez de estar trasteando con numeros por todas partes, tuviesemos un sistema que abstrae los detalles de la semantica del block en si? Aquí es donde entra ``IProperty<?>``. Cada bloque tiene un set de cero o más de esteos objectos, que describen, obviamente, propiedades del bloque en donde están. Ejemplos de esto incluyen colores  ``(IProperty<EnumDyeColor>)``, horientación ``(IProperty<EnumFacing>)``, integer and booleanos, etc. Cada propiedad puete tener un valor del tipo parametrizado por ``IProperty<?>``. Por ejemplo, segun las ejemplos respectivos, podemos tener valores como ``EnumDyeColor.WHITE``, `` EnumFacing.EAST``, ``1``, o ``false``.

## Creando mágica con nuestros bloques y sus propiedades

Ahora que te he convencido de lo maravilloso de las propiedades y sus valores más alla de numeros arbitrarios, vamos al tajo. 
En tu clase Block, crea un objeto static final ``IProperty<>`` para cada propiedad que tu bloque contenga. Vainilla nos provee con varios implementaciones convenientes:
* ``PropertyInteger``: Implementa ``IProperty<Integer>``. Creado llamando a PropertyInteger.create(““, , );
* ``PropertyBool``: Implementa ``IProperty<Boolean>``. Creado llamando a PropertyBool.create(““);
* ``PropertyEnum<E extends Enum<E>>``: Implementa ``IProperty<E>``, define una propiedad que puede tomar los valores de una clase Enum. Creado llamando a PropertyEnum.create(“name”, );
  * Tambien puedes usar solo un subset de valores Enum (Por ejemplo, puedes usar solo 4 de los 16 ``EnumDyeColor``‘s. Hechale un ojo a los otros overloads de ``PropertyEnum.create``)
* ``PropertyDirection``: Esta es una implementacion conveniente de ``PropertyEnum<EnumFacing>``
  * Otros tanto predicates son también facilitados. Por ejemplo, una propiedad que representa la direcion cardinal, puedes llamarla  ``PropertyDirection.create("<name>", EnumFacing.Plane.HORIZONTAL)``. O copnseguir la direccion X   ``PropertyDirection.create("<name>", EnumFacing.Axis.X)``

OBserva que eres libre de hacer tus propias implementaciones de ``IProperty<>``, pero como hacerlo no entra parte de este tutorial. Además, fijate que puedes compartir el mismo objeto ``IProperty<>`` por diferentes bloques si lo deseas. Vainilla, generalmente, los tiene separados para cada bloque, pero eso son preferencias personales. 

``Nota: Si tu mod tiene una API o va a interactuar con otros mods, es muy recomendable que pongas tus IProperty (Y cualquier clase que sea usada como valor) en tu API. De esta manera la gente puede usar las propiedades y valores de tus bloques en el mundo, en vez de tener que sufrir con numeros arbitrarios, como solía pasar.  ``

Después de que hayas creado tus objetos ``IProperty<>``, haz override ``createBlockState`` en tus clases Block. En ese metodo, simplemente escribe ``return new BlockState()``. 