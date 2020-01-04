```java
package poo;

//Rosana
//Realiza una clase Finanzas que convierta dólares a euros y viceversa. Codifica los métodos dolaresToEuros y eurosToDolares. Prueba que dicha clase funciona correctamente haciendo conversiones entre euros y dólares. La clase tiene que tener: • Un constructor Finanzas () por defecto, el cual establecerá el cambio Dólar-Euro en 1.36. • Un constructor Finanzas (double), el cual permitirá configurar el cambio dólar-euro.

public class Finanzas 
{
		//Atributos
		private double tCambio;
		double euro, dolar; 
		//Constructor
		Finanzas() 
		{
			tCambio = 1.36;
		}
		Finanzas(double param) 
		{
			tCambio = param ;
		}
		//Métodos
		public double DolaresToEuros(double dolar) 
		{
			euro = dolar / tCambio;
			return euro;
		}
		public double EurosToDolares(double euro) 
		{
			dolar = euro * tCambio;
			return dolar;
		}
	}



-------------------------------FinanzasTest---------------------------------
	package poo;
	import java.util.*;
	public class FinanzasTest 
	{
		public static void main(String[] args) 
		{
			//Instanciamos la clase
			Finanzas tipoCambio = new Finanzas();
			Finanzas tipoCambioIntroducido = null;
			int operacion;
			Scanner teclado = new Scanner (System.in);
			
			do {
				System.out.println("Este programa realiza una conversión USD-EUR y EUR - USD \n Por favor selecciona: \n 1 Establecer tipo de cambio \n 2 Conversión EUR- USD \n 3 conversión USD- EUR \n 4 Salir ");
				operacion = teclado.nextInt();
			
				switch (operacion)
				{
				case 1:
					System.out.println("Introduzca el tipo de cambio ");
					double valorCambio = teclado.nextInt(); 
					tipoCambioIntroducido = new Finanzas(valorCambio);
					break;
					
				case 2: 
					System.out.println("Introduzca la cantidad en USD");
					double dolar = teclado.nextDouble();
					//Si el user no introduce valor Cambio, utilizará el cambio por defecto 
					if(tipoCambioIntroducido != null)
					{
						System.out.println("El valor en euros es " + tipoCambioIntroducido.DolaresToEuros(dolar));
					}
					else
					{
						System.out.println("El valor en euros es " + tipoCambio.DolaresToEuros(dolar));
					}
					break;
				case 3: 
					System.out.println("Introduzca la cantidad en EUR");
					double euro = teclado.nextDouble();
					//Si el user no introduce valor Cambio, utilizará el cambio por defecto 
					if(tipoCambioIntroducido != null)
					{
						System.out.println("El valor en dolares es " + tipoCambioIntroducido.EurosToDolares(euro));
					}
					else
					{
						System.out.println("El valor en euros es " + tipoCambio.EurosToDolares(euro));
					}
					break;
				case 4: 
					System.out.println("El programa ha terminado");
					teclado.close();
					break;
					
					default: 
						System.out.println("La opción seleccionada no existe");
				}
			} while (operacion!=4);
			
			
		}

	}


```