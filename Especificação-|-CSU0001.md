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
1. O locador/locatário altera o que deseja na conta;
2. O sistema analisa as alterações e mostra status da alteração.
~~~

### Fluxo de Exceção
~~~
2.1 - O sistema verifica informações inválidas;
2.1.2 - O locador/locatário é informado.
~~~

### Fluxo Alternativo
~~~
2.1 - O locador/locatário não confirma as alterações realizadas;
2.1.2 - O sistema avisa o locador/locatário que não foi possível realizar a alteração.
~~~
