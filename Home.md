import java.util.*;
public class calculo {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		Scanner leia = new Scanner (System.in);

		int menu;

		System.out.println("     .:Cálculo de Funções:.     ");
		System.out.println("MENU: ");
		System.out.println("1 - Função de 1º Grau;");
		System.out.println("2 - Função de 2º Grau;");
		System.out.println("3 - Função exponencial;");
		System.out.println("4 - Função racional;");
		System.out.println("5 - Função logaritmica;");
		System.out.println("Escolha uma opção do menu acima: ");
		System.out.print(">> ");
		menu = leia.nextInt();

		switch (menu){

		case 1:
			System.out.println("Você escolheu o cálculo de uma função de 1º grau.");
			System.out.println("Resultado da função: " + Caso1());
			
			break;

		case 2:
			System.out.println("Você escolheu o cálculo de uma função de 2º grau.");
			Caso2();
			break;

		case 3:
			System.out.println("Você escolheu o cálculo de uma função exponencial.");
			Caso3();
			break;

		case 4:
			System.out.println("Você escolheu o cálculo de uma função racional.");
			Caso4();
			break;

		case 5:
			System.out.println("Você escolheu o cálculo de uma função logaritmica.");
			Caso5();
			break;
		default:
			System.out.println("Código incorreto. Por favor, digite novamente.");
			break;
		}

	} //fim do main


	public static float Caso1(){
		Scanner leia = new Scanner (System.in);

		float a, b, f, x;

		do{
			System.out.print("Digite o coeficiente de X: ");
			a = leia.nextFloat();

			if (a == 0){
				System.out.println("O coeficiente deve ser diferente de 0. Digite novamente.");
			}
		}while (a == 0);
		System.out.print("Digite um valor para a variável X: ");
		x = leia.nextFloat();

		System.out.print("Digite o valor constante: ");
		b = leia.nextFloat();

		f = (a*x)+ b;

		return f;
		
		
	}

	public static float Caso2(){
		Scanner leia = new Scanner (System.in);
		float f1, f2, a, b, c, x1, x2;
		float f = 0;
		int delta, raiz;

		do{
			System.out.println("Digite um valor para A (coeficiente de X²): ");
			a = leia.nextFloat();

			if(a == 0){
				System.out.println("O coeficiente deve ser diferente de 0. Digite novamente.");
			}
		}while(a == 0);

		System.out.println("Digite um valor para B (coeficiente de X): ");
		b = leia.nextFloat();

		System.out.println("Digite um valor constante: ");
		c = leia.nextFloat();

		//calc delta

		delta = (int) ((Math.pow(b, 2))-4*a*c);

		if(delta < 0){
			System.out.println("Delta é negativo. Sendo assim, não existe raiz para ele. Logo, não é possivel um valor de X.");
			
		}
		else{
			raiz = (int) Math.sqrt(delta);
			x1 = (-b+raiz)/(2*a);
			x2 = (-b-raiz)/(2*a);

			f1 = (float) ((a*Math.sqrt(x1))+(b*x1)+c);
			f2 = (float) ((a*Math.sqrt(x2))+(b*x2)+c);

			System.out.println("O valor para X' é: " + x1);
			System.out.println("O valor para X'' é: " + x2);
			System.out.println("O valor para f(x') = " + f1);
			System.out.println("O valor para f(x'') = " + f2);
		}

		return f;
	}

	public static float Caso3(){
		Scanner leia = new Scanner (System.in);
		float f = 0, base, x, a, b;

		System.out.println("Digite um valor para a base: ");
		base = leia.nextFloat();

		do{
			System.out.println("Digite um valor para o coeficiente de X: ");
			a = leia.nextFloat();

			if(a == 0){
				System.out.println("O coeficiente deve ser diferente de 0. Digite novamente.");
			}
		}while (a == 0);

		System.out.println("Digite um valor para X: ");
		x = leia.nextFloat();

		System.out.println("Digite um valor constante: ");
		b = leia.nextFloat();

		f = (float) Math.pow(base, (a*x+b));

		System.out.println("O valor da função F(X) = " + f);

		return f;
	}

	public static float Caso4(){
		Scanner leia = new Scanner (System.in);
		float f = 0, a1, b1, c1, x, a2, b2, c2, f1, f2;

		System.out.println("Digite um valor para X: ");
		x = leia.nextFloat();

		System.out.println("Numerador: ");
		System.out.println("Digite um valor para A (coeficiente de X²): ");
		a1 = leia.nextFloat();

		System.out.println("Digite um valor para B (coeficiente de X): ");
		b1 = leia.nextFloat();

		System.out.println("Digite um valor constante: ");
		c1 = leia.nextFloat();

		f1 = (float) ((a1*Math.pow(x, 2))+b1*x+c1);

		System.out.println("Denominador: ");
		System.out.println("Digite um valor para A (coeficiente de X²): ");
		a2 = leia.nextFloat();

		System.out.println("Digite um valor para B (coeficiente de X): ");
		b2 = leia.nextFloat();

		System.out.println("Digite um valor constante: ");
		c2 = leia.nextFloat();

		f2 = (float) ((a2*Math.pow(x, 2))+b2*x+c2);
		
		f = f1/f2;
		
		System.out.println("O valor da função F(X) = " + f);

		return f;
	}

	public static int Caso5(){
		int resultado = 0;


		return resultado;
	}


	

}
