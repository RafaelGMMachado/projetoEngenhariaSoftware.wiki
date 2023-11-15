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
~~~

# Especificação CSU003 - Alterar detalhes da máquina

|   	                | **CSU003 - Alterar detalhes da máquina**      |
| ---	                | ---	                                        |
| Atores                | Locador                                       |	
| Sumário   	        | Alterar detalhes da máquina                   |
| Pré-Condições  	| Locador encontrou algum detalhe desatualizado |
| Pós-Condições  	| Máquina disponível para locação            	|
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                |
| Ponto de Extensão   	| Não há ponto de Extensão  	                |

--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locador acessa área de máquinas cadastradas e verifica as informações;
2. O locador seleciona máquina que deseja realizar alteração;
3. O locador realiza a alteração; 
4. O software notifica o locador que a alteração foi realizada com sucesso.
~~~

### Fluxo Alternativo
~~~
Não há fluxo alternativo.
~~~

### Fluxo de Exceção:
~~~
3.1 O locador não confirma as alterações realizadas;
3.1.1 O software notifica o locador que as alterações não foram realizadas.
~~~

