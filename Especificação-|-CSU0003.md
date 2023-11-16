Por: Andrias Matheus | 22.221.030-4
# Especificação CSU0003 - Alterar detalhes da máquina

|   	                | **CSU0003 - Alterar detalhes da máquina**      |
| ---	                | ---	                                        |
| Atores                | Locador                                       |	
| Sumário   	        | Alterar detalhes da máquina                   |
| Pré-Condições  	| Locador encontrou algum detalhe desatualizado |
| Pós-Condições  	| Máquina disponível para locação            	|
| Ponto de Inclusão   	| Não há ponto de Inclusão  	                |
| Ponto de Extensão   	| Não há ponto de Extensão  	                |
--------------------------------------------------------------------------

### Fluxo Principal
~~~
1. O locador acessa área de máquinas cadastradas e verifica as informações;
2. O locador seleciona máquina que deseja realizar alteração;
3. O locador realiza a alteração; 
4. O software notifica o locador que a alteração foi realizada com sucesso.
~~~

### Fluxo de Exceção
~~~
3.1 O locador não confirma as alterações realizadas;
3.1.1 O software notifica o locador que as alterações não foram realizadas.
~~~

### Fluxo Alternativo
~~~
Não há fluxo alternativo.
~~~