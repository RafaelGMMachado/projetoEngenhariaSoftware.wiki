Por: Andrias Matheus | 22.221.030-4
# Especificação CSU0005 - Alterar agendamento
|   	                | **CSU0005 - Alterar agendamento**                                         |
| ---	                | ---	                                                                   |
| Atores                | Locador e Locatário                                                      |	
| Sumário   	        | Alterar agendamento                                                      |
| Pré-Condições  	| Locador/locatário deseja(m) alterar o agendamento                        |
| Pós-Condições  	| O software informa o locatário e locador que a alteração foi realizada   |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                                           |
| Ponto de Extensão   	| Não há ponto de Extensão  	                                           |

----------------------------------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locador/locatário acessa página de agendamentos e seleciona a reserva;
2. O locador/locatário altera o agendamento desejado;
3. O software notifica o locador/locatário que a alteração foi realizada.
~~~

### Fluxo de Exceção
~~~
2.1. O locador/locatário não confirma a alteração;
2.1.1. O software mantém o agendamento anterior.
~~~

### Fluxo Alternativo
~~~
Não há fluxo alternativo.
~~~
