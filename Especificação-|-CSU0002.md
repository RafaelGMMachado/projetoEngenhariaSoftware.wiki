Por: Andrias Matheus | 22.221.030-4
# Especificação CSU0002 - Alterar detalhes da máquina

|   	                | **CSU0002 - Alterar detalhes da máquina**     |
| ---	                | ---	                                        |
| Atores                | Locador                                       |	
| Sumário   	        | Alterar detalhes da máquina                   |
| Pré-Condições  	| Ter máquina desatualizada no sistema          |
| Pós-Condições  	| Máquina disponível para locação            	|
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                |
| Ponto de Extensão   	| Não há ponto de Extensão  	                |
--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locador realiza alteração;
2. O sistema valida as informações alteradas e notifica o locador.
~~~

### Fluxo de Exceção
~~~
2.1. O sistema verifica informações inválidas;
2.1.1. A(s) alteração(ões) não é(são) realizada(s).
~~~

### Fluxo Alternativo
~~~
2.1. O locador não confirma as alterações realizadas;
2.1.1. O sistema notifica o locador que as alterações não foram realizadas.
~~~