# Especificação CSU004 - Altera Período de Disponibilidade
|   	                | **CSU004 - Altera Período de Disponibilidade** |
| ---	                | ---	                                         |
| Atores                | Locatário                                      |	
| Sumário   	        | Altera Período de Disponibilidade              |
| Pré-Condições  	| FARTech exibirá a página de alteração de agenda|
| Pós-Condições  	|                                       	 |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                 |
| Ponto de Extensão   	| Não há ponto de Extensão  	                 |

--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locatário acessa a página de agendamentos e seleciona a máquina para alteração.
2. O locatário verifica os horários disponíveis e confirma a alteração.
3. A FARTech é notificada sobre a alteração de horário.
~~~

### Fluxo Alternativo
~~~
Não há fluxo alternativo.
~~~

### Fluxo de Excessão
~~~
1. O locatário não confirma a alteração de agendamento.
1.2. A FARTech mantém o agendamento anterior.