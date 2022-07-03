#  Leitura Serial (Técnica para imprimir textos no console)
* Chamada ao sistema -> imprimindo conteúdo no console;
* Problema de funcionamento do botão (Bouncing);
    * Geralmente ocorrendo por causa de processos mecânicos;
	 *Técnicas para combater esse defeito (debouncing);
      
# Potenciômetro
* Resistência variável (de 0 ao máximo);
* Vantagens:
    * Substituir um resistor (que perde energia em forma de calor);
    * Dar ao usuário a possibilidade de controlar a potência do sistema;
* Desvantagens: 
    * Uso manual (Pode ser combatido por meio da automação da atividade);

	
# PWM (Pulse Width Modulation)
* Objetivo: Obter resultados analógicos por meios digitais;
* Método: Variação do tempo em que o estado permanece ligado ou desligado;
    * Tempo ligado = largura do pulso / ciclo de trabalho / Duty Cycle;
    * A medição do tempo é medida em porcentagem de período de atividade (Valor médio);
    * Uso da função "analogWrite";
	   * Ela mede a potencial em uma faixa de 0 até 255;
		  1. analogWrite (0)   = 0% Duty Cycle
		  2. analogWrite (64)  = 25% Duty Cycle
		  3. analogWrite (127) = 50% Duty Cycle
		  4. analogWrite (191) = 75% Duty Cycle
		  5. analogWrite (255) = 100% Duty Cycle
    * "PARA USAR A FUNÇÃO PMW É OBRIGAGATORIO O USO DE PINOS QUE POSSUAM UM (~) NA FRENTE;
* Circuito divisor de tensão;	