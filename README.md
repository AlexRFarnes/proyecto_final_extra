# Proyecto Final Extra

## Funcionamiento del programa

El siguiente programa permite automatizar el cálculo de los recargos de una cotización para un cliente según los datos del mismo. Estos datos que se requieren del cliente son:

- edad
- edad del conyuge, si aplica
- número de hijos, si aplica
- número de propiedades, si aplica
- sueldo
  Adicionalmente, permite ingresar multiples clientes de manera consecutiva sin necesidad de abrir el programa de nuevo después de terminar con un cliente y continúa así hasta que el usuario ingrese la palabra "Salir" para terminar el programa.

## Partes del problema a considerar

1. Un ciclo **_while_** que permita seguir ingresando cotizaciones hasta que el usuario escriba _"Salir"_.
2. **Recargo por propiedades**: un 35% sobre el precio base de la cotización por cada propiedad que el cliente tenga.
3. **Recargo por salario**: un 5% sobre el salario del cliente.
4. **Reiniciar cotización**: para cada nueva cotizacion se deben de inicializar de nuevo el _recargo_, _recargo total_ y _precio final_.

## Futuras mejoras del programa

El programa sigue el "happy path" pero en la realidad el programa es usado por humanos que pueden cometer errores como ingresar letras o simbolos donde deberian ingresar numeros o ingresar numeros que no hacen sentido como una edad negativa por ejemplo. Por lo que el programa se podria hacer mas robusto usando ciclos while que continuen preguntando un valor mientras este no sea un valor valido.

1. Validar que la edad ingresada sea mayor de 18 años.
2. Validar que se está ingresando un valor válido para el número de hijos/as.
3. Validar que el número de propiedades sea un entero no negativo.
