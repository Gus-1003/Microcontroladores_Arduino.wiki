# Logica de Programação com Arduino:

## Lembretes:

* Sempre dar atenção ao tamanho dos tipos de variáveis. Tipos maiores = maior uso de memoria;
     * Define (constante) = Consome menos memoria por projetar o valor só em tempo de execução;
	   * Void = 0 bits;
	   * Bool = 2 bits = 1 byte;
	   * byte = 8 bits = 1 byte;
	   * int  = 16 bits = 2 bytes;
	   * float = 32 bits = 4 bytes;

## Componentes básicos da programação em Arduino:

* Placa Arduino;
* Componentes eletrônicos:
     * Resistores;
	   * Com LED´S = 330 "OHM´S"
	   * Com Botões = 10000 "OHM´S"
     * Barramento;
     * LED´s;
     * Potenciômetros;
     * Sensores;
* IDE (Ambiente de desenvolvimento) = Link: https://www.arduino.cc/en/software;
* Computador;
	
## Problemas comuns na programção de microcontroladores:
* A placa (Ligações erradas ou inexistentes);
* A porta (Declaração incorreta da porta ou uso do pino errado);

## Sketches (Programas / Software para Arduino):
* Extensão do Arquivo = ".ino";
* Local aonde se armazena esse software = "Sketchbook"; 

## Bibliotecas Arduino:
* Fornecem informações extras para Sketches;
     * Facilitam acesso a novos sensores;
     * Atalhos ou facilidades na manipulação dos dados;
* No ambiente de desenvolvimento já existe algumas instaladas mas pode-se instalar outras;
* Há também a possibilidade da criação de bibliotecas;

## Funções Principais:
* Setup ():
     * Inicialização das variáveis e os modos dos pinos;
     * É executada uma única vez;
* Loop():
     * Bloco executado enquanto o Arduino tiver energia;
     * Controle contínuo do ambiente;
## Operadores:
* Lógicos:
     * E - and - (&&);
     * ou - OR - (||);
     * Não - Not - (!);

* Equivalência:
     * Igualdade (==);
     * Desigualdade (!=);
     * menor que (<);
     * maior que (>);
     * menor ou igual (<=);
     * maior ou igual (>=);

* Aritméticos:
     * Soma (+);
     * Subtração (-);
     * Multiplicação (*);
     * Divisão (/);
     * Resto (%);
     * Atribuição (=);
## Comandos:
		- if / else
			if (input < 500){
				// fazer ação 1
			}
			else // caso contrário, isto é input >= 500{
				// fazer ação 2
			}
****
		- Switch / case
			switch (var) {
				case 1:
					//realiza ação caso var == 1
				case 2:
					//realiza ação caso var == 2
				default:
					// caso nenhum case seja executado, será executado o default
					// default é opcional
				}
****
		- For 
			for (inicialização; condição; incremento){
				//Bloco de instruções
			}
****
		- While 
			var = 0;
			while(var < 200){
				//código que se repete 200 vezes
				var++;
			}
****
		- Do .... While
			do {
				// bloco de instruções
			} while (condição);
	
## Funções Digitais:
* pinMode (pin,mode): Configuração do pino (Entrada / saída);
* digitalRead (pin): Lê os valores em um pino digital especifico (HIGH ou LOW);		
* digitalWrite (pin,valor): Escreve um valor no pino em especifico;
	
## Funções Analógicas:
* analogRead (pin): Lê os valores em um pino analógico especifico (HIGH ou LOW);	
* analogWrite (pin, valor):Escreve um valor no pino analógico especifico;