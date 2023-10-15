# Especificação CSU003 - Cancela Alocação

|   	                | **CSU003 - Cancela Alocação** 	        |
| ---	                | ---	                                        |
| Atores                | Locador                                       |	
| Sumário   	        | Cancela Alocação da máquina                   |
| Pré-Condições  	| FARTech exibirá a página de cancelamento 	|
| Pós-Condições  	|                                       	|
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                |
| Ponto de Extensão   	| Não há ponto de Extensão  	                |

--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locatário acessa área de agendamentos e cancela um agendamento em específico.
2. A FARTech é notificada do cancelamento.
3. Uma multa é acrescida ao perfil do locatário para o próximo agendamento.
4. O período que foi cancelado é habilitado para novo agendamento à FARTech.
~~~

### Fluxo Alternativo
~~~
Não há fluxo alternativo.
~~~

### Fluxo de Exceção:
~~~
1. O locatário não confirma o cancelamento.
1.2. A FARTech mantém o agendamento.
