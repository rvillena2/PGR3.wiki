```java

//Rosana
//Realice una clase Temperatura, la cual convierta grados Celsius a Farenheit y viceversa. Para ello cree dos métodos double celsiusToFarenheit(double) y farenheitToCelsius(double). Pruebe dicha clase
import java.util.*;

public class T3EJ1 
{
	public static class Temperatura 
	{
		public double FaC (double temp) 
		{
			return (temp-32) * 5/9;
		}
	
		public double CaF (double temp)
		{
			return ((temp * 9)/5) + 32;
		}
		
	}


public static void main(String []args)
{
	int opc;
	Scanner teclado = new Scanner (System.in);
	Temperatura consulta = new Temperatura();
	System.out.println("Este programa es un conversor de temperaturas. Introduzca la temperatura:");
	double temp= teclado.nextDouble();
	do {
	System.out.println("Seleccione : \n 0) Salir \n 1) Celsius a Farenheit \n 2) Farenheit a Celsius");
	opc = teclado.nextInt();
	switch (opc) 
	{
	case 1:
		System.out.println(+temp +"ºC de Celsius a Farenheit --> " + consulta.CaF(temp) );
		break;
	case 2:
		System.out.println(+temp +"F de Farenheit a Celsius --> "  + consulta.FaC(temp) );
		break;
	default:
		System.out.println("No válido");
	}
	}while (opc!=0);
	
}
}

```