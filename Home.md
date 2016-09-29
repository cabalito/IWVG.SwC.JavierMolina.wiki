Welcome to the IWVG.SwC.JavierMolina wiki!
# Proyecto colaborativo.
      Existen cuatro clases principales:

#    * Función de la clase User:
          Almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
###   A parte del constructor y los métodos Getters, la clase posee el método: 
          -FullName: Retorna la concatenación del nombre junto con los apellidos, añadiendo un espacio entre ellos
          -Initial: Obtiene la primera letra mayúscula del nombre seguida de un punto
###   Se plantean las siguientes mejoras para la clase User:       
      Feature 1:
          -Añadir el método "InitialWithFamilyName" a la clase "User": el método  método "InitialWithFamilyName"
          devolverá la inicial del nombre, seguida de un punto y de la inicial del apellido. Por ejemplo: el 
          resultado de la ejecución del método InitialWithFamilyName de un objeto creado con el nombre "Abraham"
          y el apellido "Lincoln" obtendría como resultado "A.L"; Para ello, el programador realizará un clonado    
          de la rama "Feature1" que utilizará para implementar los cambios y actualizarla en el repositorio remoto 
          con los cambios; además, será responsabilidad del creador del método realizar los test que comprueben que
          el nuevo método funciona correctamente.


#    * Función de la clase Point: 
          Maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
###   A parte del constructor y los métodos Getters, la clase posee el método:
          -Phase: Obtiene el valor de la tangente del punto
          -TranslateOrigin: Traslada el punto en los ejes "x" e "y"
          -ToString: Retorna los valores por pantalla con el formato Point[x,y] donde "x" e "y" representan el punto
### Se plantean las siguientes mejoras para la clase Point:
       Feature 2:
          -Añadir el método "Sum" a la clase "Point". La función Sum(Point p) suma a las coordenadas del 
          punto actual a las del punto que se le pasa por parámetro; es decir, new Point(1,2).sum(Point(2,3))
          sumará las coordenadas "x" e "y" y obtendrá el punto (3,5). Para ello, el programador realizará un
          clonado de la rama "Feature2" que utilizará para implementar los cambios y actualizarla en el repositorio 
          remoto con los cambios; además, será responsabilidad del creador del método realizar los test que 
          comprueben que el nuevo método funciona correctamente.


#    * Función de la clase DecimalCollection:
           Maneja una colección de valores decimales de tipo double
###   A parte del constructor y los métodos Getters, la clase posee el método: 
           -Add: Añade un nuevo elemento al array de elementos decimales
           -Size: Obtiene el número de elementos que tiene el array
           -Sum: Obtiene la suma de todos elementos de la colección
           -Higher: Obtiene el mayor elemento de entre los que forman las colección
### Se plantean las siguientes mejoras para la clase DecimalCollection:
          Feature 3:
          -Añadir el método "Remove" a la clase "DecimalCollection". La función Remove(int position) elimina 
          el elemento que ocupa la posición "position" devolviendo su valor; en caso en el que este no exista,
          devolverá "-1". Por ejemplo, si sobre el array de decimales [5.0;6.0;7.0] se invoca el método "Remove(1)"
          se devolverá "6.0" y el array de decimales quedaría [5.0;7.0]; si a continuación sobre el array 
          resultante se invoca "Remove(3)", la función retornará "-1" y el array quedaría [5.0;7.0].
          
          Para la implementación del método mencionado, el programador realizará un clonado de la rama "Feature3"
          que utilizará para implementar los cambios y actualizarla en el repositorio remoto con los cambios; 
          además, será responsabilidad del creador del método realizar los test que comprueben que el nuevo
          método funciona correctamente.


#    * Función de la clase Fraction:
           Maneja fracciones matemáticas.
###   A parte del constructor y los métodos Getters, la clase posee el método: 
           - Decimal: Obtiene el resultado de dividir el numerador entre el denominador
### Se plantean las siguientes mejoras para la clase Fraction:
        Feature 4.1:
          -Añadir el método "sum" a la clase "Fraction". La función sum(Fraction fraction) calcula 
          la suma de la fracción actual con la fracción que se le pasa como parámetro.Por ejemplo, 
          si se invoca el método "suma(new Fraction(3,2))" sobre el objeto  "Fraction(2,2)" la función
          devolverá la fracción "5/2".
        
        Feature 4.2:
          -Añadir el método "subtraction" a la clase "Fraction". La función subtraction(Fraction fraction) calcula 
          la resta de la fracción actual con la fracción que se le pasa como parámetro.Por ejemplo, 
          si se invoca el método "subtraction(new Fraction(2,2))" sobre el objeto  "Fraction(3,2)" la función
          devolverá la fracción "1/2".

        Feature 4.3:
          -Añadir el método "division" a la clase "Fraction". La función division(Fraction fraction) calcula 
          la división de la fracción actual con la fracción que se le pasa como parámetro.Por ejemplo, 
          si se invoca el método "division(new Fraction(4,3))" sobre el objeto  "Fraction(3,5)" la función
          devolverá la fracción "9/20". 
       
        Feature 4.4:
          -Añadir el método "multiply" a la clase "Fraction". La función multiply(Fraction fraction) calcula 
          la multiplicación de la fracción actual con la fracción que se le pasa como parámetro.Por ejemplo, 
          si se invoca el método "multiply(new Fraction(3,4))" sobre el objeto  "Fraction(2,3)" la función
          devolverá la fracción "6/12". 

          
          Para la implementación de los métodos mencionados, el programador realizará un clonado de la rama cuyo
          nombre coincida con el nombre de la mejora (ej. "Feature4.1" en el caso de la primera)
          que utilizará para implementar los cambios y actualizarla en el repositorio remoto con los cambios; 
          además, será responsabilidad del creador del método realizar los test que comprueben que el nuevo
          método funciona correctamente.