# Especificação CSU001 - Realiza agendamento da máquina

|   	                | **CSU001 - Realiza agendamento da máquina** 	|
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
1. O software mostra as máquinas disponíveis
2. O locatário escolhe a máquina que deseja realizar um agendamento
3. O software marca a reserva do agendamento
4. O locatário paga a entrada da reserva
5. Máquina ficará disponível na data do agendamento
~~~

### Fluxo Alternativo
~~~
4.1.1 - O locatário não paga a entrada da reserva
4.1.2 - O software avisa o locatário que a reserva não foi paga
4.1.3 - O software cancela a reserva do locatário
4.1.4 - Retorna ao primeiro passo do Fluxo Principal
~~~

Rafael G.M. Machado | 22.221.052-8