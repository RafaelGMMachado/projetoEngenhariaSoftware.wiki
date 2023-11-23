Por: Rafael Machado | 22.221.052-8
# Especificação CSU0003 - Agendar uso de máquina
|   	                | **CSU0003 - Agendar uso de máquina**                                     |
| ---	                | ---	                                                                   |
| Atores                | Locatário                                                                |	
| Sumário   	        | Agendar uso de máquina                                                   |
| Pré-Condições  	| Possuir conta cadastrada no sistema                                      |
| Pós-Condições  	| A reserva é realizada                                                    |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                                           |
| Ponto de Extensão   	| Não há ponto de Extensão  	                                           |

----------------------------------------------------------------------------------------------------

### Fluxo Principal
~~~
1. Locatário escolhe alugar uma máquina
2. O sistema verifica as máquinas disponíveis para reserva;
3. O sistema exibe as máquinas disponíveis para reserva;
4. O locatário escolhe a máquina;
5. O sistema exibe agenda da máquina escolhida;
6. O locatário escolhe período de reserva;
7. O sistema solicita dados bancários;
8. O locatário confirma reserva;
9. O sistema realiza reserva da locação;
~~~

### Fluxo de Exceção
~~~
5.1. O sistema verifica informações inválidas de pagamento;
5.1.1. A reserva não é realizada.
~~~

### Fluxo Alternativo
~~~
7.1. O locatário é notificado que o locador não aceitou o agendamento.
7.1.1. Retorna para o passo 1 do fluxo principal.
~~~
