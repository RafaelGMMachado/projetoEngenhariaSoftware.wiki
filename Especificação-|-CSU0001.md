Por: Fernando Shiraishi
# Especificação CSU0001 - Alterar detalhes da conta

|   	                | **CSU0001 - Alterar detalhes da conta** 	|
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
