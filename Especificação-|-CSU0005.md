Por: Rafael Machado | 22.221.052-8
# Especificação CSU0005 - Usar máquina
|   	                | **CSU0005 - Usar máquina**                                               |
| ---	                | ---	                                                                   |
| Atores                | Locatário                                                                |	
| Sumário   	        | Usar máquina                                                             |
| Pré-Condições  	| Possuir um agendamento ativo                                             |
| Pós-Condições  	| O sistema desativa a reserva da máquina                                  |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                                           |
| Ponto de Extensão   	| Não há ponto de Extensão  	                                           |

----------------------------------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locatário escolhe usar uma máquina alocada;
2. O sistema verifica as alocações do locatário;
3. O sistema exibe as alocações do locatário;
4. O locatário escolhe uma máquina que está disponível para ele;
5. O sistema prepara o ambiente virtual da máquina;
6. O sistema inicia o ambiente para uso do locatário;
7. O locatário utiliza a máquina durante o tempo disponível;
8. O sistema desconecta o locatário do ambiente;
9. O sistema disponibiliza a avaliação do uso da máquina para o locatário.
~~~

### Fluxo de Exceção
~~~
Não há fluxo de exceção.
~~~

### Fluxo Alternativo
~~~
Não há fluxo alternativo.
~~~
