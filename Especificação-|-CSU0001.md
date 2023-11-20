Por: Fernando Shiraishi
# Especificação CSU0001 - Disponibilizar máquina para locação

|   	                | **CSU0001 - Disponibilizar máquina para locação** |
| ---	                | ---	                                            |
| Atores                | Locador                                           |	
| Sumário   	        | Disponibilizar máquina para locação               |
| Pré-Condições  	| O locador deve estar cadastrado no sistema  	    |
| Pós-Condições  	| Máquina fica disponível para reserva        	    |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                    |
| Ponto de Extensão   	| Não há ponto de Extensão  	                    |

--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locador informa as características da máquina;
2. O sistema valida as informações e retorna status;
3. O locador informa a agenda da máquina;
4. O sistema valida as informações e retorna status.
~~~

### Fluxo de Exceção
~~~
2.1. O sistema verifica informações inválidas;
2.1.1. A máquina não é adicionada ao sistema;
4.1. O sistema verifica informações inválidas;
4.1.1. A máquina não é disponibilizada para reserva;
~~~

### Fluxo Alternativo
~~~
2.1. O locador não confirma as características da máquina;
2.1.2. O software notifica que a máquina não foi cadastrada.
~~~