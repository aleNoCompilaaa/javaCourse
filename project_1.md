# Resolviendo un problema planteado en el curso

"Se espera que creemos un programa que permita: 

- ingresar edad
- ingresar 3 notas
- mostrar el promedio de las calificaciones
- evaluar si aprobó (promedio >= 6)

Teniendo en cuenta que el programa tiene que poder permitirnos volver a realizar este proceso."

## Conocimientos adquiridos hasta hasta el momento
"Se espera que se pongan en práctica los mismos a la hora de resolver el problema y no otros" 

- Variables y constantes
- Operadores básicos: (aritméticos, lógicos, ternarios, relacionales y de asignación)
- Condicionales (if, switch)
- Bucles (for, while, doWhile)
- Clase Scanner
- Buenas prácticas vistas en el curso 

## Resolución hecha por mi
```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        final double NOTA_MINIMA = 6;
        final int OPCION_CONTINUAR = 1;

        Scanner scanner = new Scanner(System.in);

        int respuesta;
        double promedioNotas;
        boolean aprobo;

        do {
            System.out.println("Ingresar edad del estudiante: ");
            int edad = scanner.nextInt();

            System.out.println("Ingresar nota numero 1:");
            double nota1 = scanner.nextDouble();

            System.out.println("Ingresar nota numero 2:");
            double nota2 = scanner.nextDouble();

            System.out.println("Ingresar nota numero 3:");
            double nota3 = scanner.nextDouble();

            promedioNotas = (nota1 + nota2 + nota3) / 3;
            System.out.println("El promedio del estudiante es =" + promedioNotas);

            aprobo = promedioNotas >= NOTA_MINIMA;
            if (aprobo) {
                System.out.println("El estudiante aprobo");
            } else {
                System.out.println("El estudiante no aprobo");
            }

            System.out.println("\n¿Desea intentarlo denuevo?\n'1' Para si, '0' Para no.");
            respuesta = scanner.nextInt();

        } while (respuesta == OPCION_CONTINUAR);

        System.out.println("Fin del programa");
        scanner.close();
    }
}
```
### Correcciones de la resolución 
- Achicar el scope de variables:
    las variables 'aprobo' y 'promedioNotas' se usan dentro del bucle. Entonces conviene declararlas dentro del bucle.
- Notar que no se le da uso a la variable de 'edad':
    Si una variable no se usa, se descarta. (En este caso no se decia que hacer con ella)

## Aprendizaje 
- Java garantiza que las variables que se declaran dentro de un {} solo existen ahí dentro. Si uno intentara acceder a esas variables por fuera, le daría un error(cannot find symbol).
- Esas mismas variables en cada itración se declaran e inicializan de nuevo sin arrastrar el valor de la iteración anterior (Con la condición de que se le asigne un valor, en caso contrario da el error 'variable might not have been initialized').
