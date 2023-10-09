# Especificação CSU001 - Realiza agendamento da máquina

|   	                | **CSU001 - Realiza agendamento da máquina** 	|
| ---	                | ---	                                        |
| Atores                | Locatário                                     |	
| Sumário   	        | Realiza agendamento da máquina 	        |
| Pré-Condições  	| FARTech exibirá a página de agendamento  	|
| Pós-Condições  	| FARTech registra a locação da máquina  	|
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                |
| Ponto de Extensão   	| Não há ponto de Extensão  	                |

--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locatário acessa o sistema
2. FARTech exibe a página de agendamento 
3. O locatário seleciona a máquina que deseja realizar um agendamento
4. FARTech calcula o preço da alocação
5. FARTech verifica a disponibilidade da máquina selecionada
6. FARTech marca a reserva do agendamento
7. O locatário paga a entrada da reserva
8. Máquina ficará disponível na data do agendamento
~~~

### Fluxo Alternativo
~~~
4.1.1 - O locatário não concorda com o preço da alocação
4.1.2 - Retorna ao segundo passo do Fluxo Principal
~~~

### Fluxo Alternativo
~~~
5.1.1 - A máquina não está disponível
5.1.2 - A FARTech avisa o locatário sobre a indisponibilidade da máquina
5.1.3 - Retorna ao segundo passo do Fluxo Principal
~~~

### Fluxo de Excessão
~~~
7.1.1 - O locatário não paga a entrada da reserva
7.1.2 - A FARTech avisa o locatário que a reserva não foi paga
7.1.3 - A FARTech cancela a reserva do locatário
7.1.4 - Retorna ao segundo passo do Fluxo Principal
~~~