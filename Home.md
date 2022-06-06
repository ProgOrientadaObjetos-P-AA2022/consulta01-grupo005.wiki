Python
¿Qué es una clase en Python?
Podemos definir una clase vagamente como una Plantilla o modelo para crear a partir de ella ciertos Objetos. Esta plantilla es la que contiene la información; características y capacidades que tendrá el objeto que sea creado a partir de ella.
Una particularidad de estas clases es que los objetos creados a partir de ella estarán agrupados en esa misma clase.
¿Qué es un Objeto en Python?
Es muy sencillo; cuando pensamos en objetos pensamos en entidades que tienen un comportamiento; un estado; almacenan información y pueden realizar tareas. Refiriéndonos a comportamiento como acciones o capacidades de realizar cambios; y a estados como situación o modo de estar en un momento determinado.
Método Constructor
Si hablamos de métodos de una clase puede existir diferentes tipos de ellos. Pero el más importante es el método constructor; el cual dicho nombre hace referencia a inicializar los atributos del objeto creado a partir de la clase que lo posea. Por supuesto no es necesario que este método exista dentro de una clase para que la clase exista. Pero si es necesario para indicarle al intérprete de Python que cuando se Instancia un objeto a dicha clase debe asignarle los argumentos que nosotros le damos al momento de la instancia. (inicialización de atributos) (Laca, s.f.)

Entonces para crear una clase Python se debe tener en cuenta los siguientes pasos:

1.	Crear clase Python
class ClassName:
    statements
Como puedes ver, la definición de una clase comienza con la palabra clave class, y className sería el nombre de la clase (identificador). Ten en cuenta que el nombre de la clase sigue las mismas reglas que los nombres de variables en Python, es decir, sólo pueden comenzar con una letra o un subrayado _, y sólo pueden contener letras, números o guiones bajos. Además, según PEP 8 (Guía de estilo para la programación en Python), se recomienda que los nombres de las clases estén capitalizados.
Ahora vamos a definir una clase Person (persona), que por el momento no contendrá nada, excepto la declaración de pass. Según la documentación de Python:
La sentencia pass no hace nada. Puede ser utilizada cuando se requiere una sentencia sintácticamente, pero programa no requiere acción alguna.
class Person:
    pass
Para crear una instancia (objeto) de esta clase, simplemente haremos lo siguiente:

jorge = Person ()
Esto significa que hemos creado un nuevo objeto jorge del tipo Person. Date cuenta de que para crear un objeto solo debemos escribir el nombre de la clase, seguido de unos paréntesis.

Podemos identificar de qué clase es jorge, y qué espacio ocupa en la memoria escribiendo: print jorge. En ese caso, obtendrás algo similar a:
< __main__. Person instance at 0x109a1cb48 >
2.	Atributos
Los atributos son como propiedades que queremos añadir a la clase (tipo). Por ejemplo, para nuestra clase Person, vamos a añadir dos atributos: name y school, tal que así:
class Person:
    name = ''
    school = ''
Ahora, vamos a crear un nuevo objeto del tipo Person con más detalle, completando estos atributos que acabamos de añadir:
jorge = Person ()
abder.name = 'Jorge'
abder. school = 'Universidad de la vida'
3.	Métodos
Los métodos son cómo funciones en Python, ya que se definen con la palabra clave def y cuentan con el mismo formato que las funciones. En nuestra clase, vamos a definir un método que imprima el nombre (name) y la escuela (school) de una persona (Person). La clase se verá de la siguiente manera:
class Person:
    name = ''
    school = ''
     
    def print_name(self):
        print self.name
         
    def print_school(self):
        print self.school
     
jorge = Person()
jorge.name = 'Jorge'
jorge.school = 'Universidad de la vida'
jorge.print_name()
jorge.print_school()
4.	Inicialización
En la sección anterior, hemos inicializado name y school, dándoles un valor vacío ''. Pero hay una forma más elegante de inicializar variables con sus valores predeterminados. El inicializador es un método especial, con nombre __init__ (el método se considera especial y será tratado de forma especial, es por eso que tiene subrayados dobles al principio y al final).
Vamos a modificar el programa anterior para utilizar el inicializador. En este caso, el programa se verá como sigue:
class Person:
    def __init__(self, n, s):
        self.name = n
        self.school = s
     
    def print_name(self):
        print self.name
         
    def print_school(self):
        print self.school
     
jorge = Person('Jorge', 'Universidad de la vida')
 
jorge.print_name()
jorge.print_school()

Resumiendo, con las clases serás capaz de crear tus propios tipos de datos, y con los objetos serás capaz de crear instancias de estos tipos de datos. Las clases también se componen de atributos (propiedades) y métodos que son acciones que realizamos en dichos atributos. (Ali, 2016)

Bibliografía
Ali, A.-R. (26 de Febrero de 2016). A Smooth Refresher on Python's Classes and Objects. Obtenido de Classes and Objects: https://code.tutsplus.com/tutorials/a-smooth-refresher-on-pythons-classes-and-objects--cms-25598
Laca, M. (s.f.). Clases en Python (Programación orientada a objetos). Obtenido de Clases en Python (Programación orientada a objetos): https://pythones.net/clases-y-metodos-python-oop/





