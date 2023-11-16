Por: Rafael Machado | 22.221.052-8
# Especificação CSU0004 - Agendar uso de máquina
|   	                | **CSU0004 - Agendar uso de máquina**                                      |
| ---	                | ---	                                                                   |
| Atores                | Locatário                                                                |	
| Sumário   	        | Agendar uso de máquina                                                   |
| Pré-Condições  	| Locatário deseja realizar o agendamento                                  |
| Pós-Condições  	| O software informa o locatário e locador que o agendamento foi realizado |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                                           |
| Ponto de Extensão   	| Não há ponto de Extensão  	                                           |

----------------------------------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locatário acessa página de locação e seleciona o computador;
2. O locatário verifica os detalhes do computador anunciado;
3. O locatário verifica a agenda do computador anunciado e seleciona a data e período que deseja fazer uso da máquina;
4. O locatário informa os dados bancários e confirma o agendamento;
5. O locador é notificado e aprova o agendamento;
6. O locatário recebe a notificação do agendamento.
~~~

### Fluxo de Excessão
~~~
4.1. O locatário não confirma o agendamento/pagamento;
4.1.1. O locatário é notificado que o agendamento não foi realizado.
4.1.2. Retorna para o passo 1 do fluxo principal.
~~~

### Fluxo Alternativo
~~~
5.1. O locador não aceita o agendamento;
5.1.1. O locatário é notificado que o locador não aceitou o agendamento.
5.1.2. Retorna para o passo 1 do fluxo principal.
~~~
