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
        final int CONDICION_CONTINUAR = 0;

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

            System.out.println("\n¿Desea intentarlo denuevo?\nSi es asi, ingrese '0'");
            respuesta = scanner.nextInt();

        } while (respuesta == CONDICION_CONTINUAR);

        System.out.println("Fin del programa");
        scanner.close();
    }
}
```
