Por: Fernando Shiraishi
# Especificação CSU0002 - Disponibilizar máquina para locação

|   	                | **CSU0002 - Disponibilizar máquina para locação** |
| ---	                | ---	                                            |
| Atores                | Locador                                           |	
| Sumário   	        | Disponibilizar máquina para locação               |
| Pré-Condições  	| FARTech exibirá a página de disponibilização 	    |
| Pós-Condições  	| FARTech registra a máquina e a disponibiliza	    |
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                    |
| Ponto de Extensão   	| Não há ponto de Extensão  	                    |

--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locador seleciona para adicionar novo computador;
2. O locador informa as características da máquina;
3. O locador informa a agenda da máquina;
4. O software notifica o locador que a máquina foi adicionada com sucesso.
~~~

### Fluxo de Exceção
~~~
2.1 O locador não confirma as características da máquina;
2.1.2 O software notifica que a máquina não foi cadastrada.
~~~

### Fluxo Alternativo
~~~
Não há fluxo alternativo.
~~~