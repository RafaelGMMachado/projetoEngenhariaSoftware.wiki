# Especificação CSU004 - Agendar uso da máquina

|   	                | **CSU004 - Agendar uso da máquina** 	        |
| ---	                | ---	                                        |
| Atores                | Locatário                                     |	
| Sumário   	        | Realiza agendamento da máquina 	        |
| Pré-Condições  	| Locatário procurando uma máquina para alocação|
| Pós-Condições  	| Máquina agendada para uso  	                |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                |
| Ponto de Extensão   	| Não há ponto de Extensão  	                |

--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O software mostra as máquinas disponíveis;
2. O locatário escolhe a máquina que deseja realizar um agendamento;
3. O locatário verifica as datas disponíveis e realiza o agendamento;
4. O locatário paga a reserva;
5. O software verifica as informações de pagamento e notifica o locatário e locador sobre a confirmação do agendamento.
6. Máquina ficará disponível na data do agendamento.
~~~

### Fluxo de Exceção
~~~
4.1 - O locatário não paga a entrada da reserva;
4.1.2 - O software avisa o locatário que a reserva não foi realizada.
~~~

### Fluxo Alternativo
~~~
Não há fluxo alternativo.
~~~
Rafael G.M. Machado | 22.221.052-8


# Especificação CSU001 - Alterar detalhes da conta

|   	                | **CSU001 - Alterar detalhes da conta** 	|
| ---	                | ---	                                        |
| Atores                | Locador e Locatário                           |	
| Sumário   	        | Alterar detalhes da conta      	        |
| Pré-Condições  	| Necessário ter uma conta criada na plataforma |
| Pós-Condições  	| Conta apta para uso                           |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                |
| Ponto de Extensão   	| Não há ponto de Extensão  	                |

--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O software mostra os detalhes da conta;
2. O locador/locatário altera o que deseja e confirma alterações;
3. A plataforma analisa as alterações e mostra mensagem de status da alteração.
~~~

### Fluxo de Exceção
~~~
2.1 - O locador/locatário não confirma as alterações realizadas;
2.1.2 - O software avisa o locador/locatário que não foi possível realizar a alteração.
~~~

### Fluxo Alternativo
~~~
Não há fluxo alternativo.
~~~
