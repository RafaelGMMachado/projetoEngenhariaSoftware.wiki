Por: Andrias Matheus | 22.221.030-4
# Especificação CSU0006 - Cancelamento de agendamento
|   	                | **CSU0006 - Cancelamento de agendamento**                                |
| ---	                | ---	                                                                   |
| Atores                | Locatário                                                                |	
| Sumário   	        | Cancelamento de agendamento                                              |
| Pré-Condições  	| Possuir reserva ativa                                                    |
| Pós-Condições  	| A reserva é deletada do sistema                                          |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                                           |
| Ponto de Extensão   	| Não há ponto de Extensão  	                                           |

----------------------------------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locatário acessa as reservas;
2. O sistema exibe todas as reservas disponíveis;
3. O locatário seleciona o cancelamento de uma reserva;
4. O sistema informa a incorrência de multa por cancelamento;
5. O locatário confirma o cancelamento;
6. O sistema deleta a reserva.
~~~

### Fluxo de Exceção
~~~
Não há fluxo de exceção.
~~~

### Fluxo Alternativo
~~~
5.1. O locatário não confirma o cancelamento da reserva;
5.1.1. A reserva é mantida sem alterações.
~~~
