# java
Exercícios para estudos e revisão de Algoritmos I e II

Conversão de Temperatura
Problema: Converta uma temperatura de Celsius para Fahrenheit.
Fórmula: F = C * 9/5 + 32
Entrada: 25
Saída: 77

import java.util.Scanner;

public class Main{
	
	public static int converterTemp(int tempC){
		int tempF = tempC * 9/5 + 32;
		return tempF;
	}
	
	
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		System.out.println("Converta uma temperatura de Celsius para Fahrenheit, diga a temperatura:");
		int tempC = sc.nextInt();
		int resultado = converterTemp(tempC);
		System.out.println(resultado);
		
		
	}
	
}

Média de Três Números
Problema: Escreva um programa/método que receba três números e calcule a média aritmética deles.
Entrada: 4 6 8
Saída: 6

import java.util.Scanner;

public class Main{
	
	public static int mediaNotas(int nota1, int nota2,int nota3){
		int media = (nota1 + nota2 + nota3)/3;
		return media;
	}
	
	
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		System.out.println("diga 3 notas em sequência");
		int nota1 = sc.nextInt();
		int nota2 = sc.nextInt();
		int nota3 = sc.nextInt();
		
		int media = mediaNotas(nota1,nota2,nota3);
		System.out.println(media);
		
		
	}
	
}






Fatorial de um Número
Problema: Calcule o número fatorial de um número.
Entrada: 5
Saída: 120

import java.util.Scanner;

public class Main{
	
	public static int fatorialF(int num){
		int fatorial = 1;
		for(int i = num; i > 0 ; i--){
			fatorial *= i;
		}
		return fatorial;
	}
	
	
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		System.out.println("diga 3 notas em sequencia");
		int num = sc.nextInt();	
		int result = fatorialF(num);
		System.out.println(result);
		
		
	}
	
}


Número Reverso
Problema: Inverta a ordem dos dígitos de um número.
Entrada: 1234
Saída: 4321

import java.util.Scanner;

public class Main{
	
	public static String palavraC(String palavra){
		String aoContrario = "";

		for(int i = palavra.length()-1; i >= 0; i--){
			aoContrario += palavra.charAt(i);	
		}
		return aoContrario;
	}
	
	
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		System.out.println("diga 3 notas em sequencia");
		String palavra = sc.next();	
		String result = palavraC(palavra);
		System.out.println(result);
		
		
	}
	
}









Palíndromo
Problema: Verifique se uma palavra é um palíndromo.
Entrada: radar
Saída: Sim

import java.util.Scanner;

public class Main{
	
	public static String palavraC(String palavra){
		String aoContrario = "";
        String resultado = "";
		for(int i = palavra.length()-1; i >= 0; i--){
			aoContrario += palavra.charAt(i);	
		}
		if(palavra == aoContrario){
			resultado = "é palindromo";
		}else{
			resultado = "não é palindromo";
		}
		
		
		return resultado;
	}
	
	
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		System.out.println("diga 3 notas em sequência");
		String palavra = sc.next();	
		String result = palavraC(palavra);
		System.out.println(result);
		
		
	}
	
}



















Soma dos Dígitos
Problema: Calcule a soma dos dígitos de um número.
Entrada: 123
Saída: 6
import java.util.Scanner;

public class Main{
	
	public static int somaDigitos(String num){
        int resultado = 0;

		for(int i = num.length() - 1; i >= 0; i--){
			resultado += num.charAt(i) - '0';
		}

		return resultado;
	}
	
	
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);

		System.out.println("Digite um número:");
		String num = sc.next();

		int result = somaDigitos(num);

		System.out.println(result);
	}
}

Ordenação de Três Números
Problema: Ordene três números em ordem crescente.
Entrada: 3 1 2
Saída: 1 2 3

Contagem de Vogais
Problema: Conte o número de vogais em uma string sem utilizar a função length.
Entrada: programacao
Saída: 5
import java.util.Scanner;

public class Main{
	
	public static int contarVogais(String palavra){
int resultado = 0;

char[] letras = palavra.toCharArray();

for(char letra : letras){
if(letra == 'a' || letra == 'e' || letra == 'i' || letra == 'o' || letra == 'u'){
resultado++;
}
}

return resultado;
	}
	
	
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);

		System.out.println("Digite uma palavra:");
		String palavra = sc.next();

		int result = contarVogais(palavra);

		System.out.println(result);
	}
}
