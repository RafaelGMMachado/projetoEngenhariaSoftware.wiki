![Tela_AlugarComputador](https://github.com/RafaelGMMachado/projetoEngenhariaSoftware/blob/main/image/Diagrama%20de%20Dominio/DiagramaDominio.png)


***
## Dicionário diagrama de domínio
### Classe: Pagamento
| Atores | Descrição |
| ----- | ------- |
| Data | Data em que o pagamento foi realizado. |
| Valor | Valor do pagamento. |

***
### Classe: Locador
| Atores | Descrição |
| ----- | ------- |
| CPF/CNPJ | CPF ou CNPJ do locador. |
| E-mail | E-mail do locador. |


***
### Classe: Locatário
| Atores | Descrição |
| ----- | ------- |
| CPF/CNPJ | CPF ou CNPJ do locatário. |
| E-mail | E-mail do locatário. |


***
### Classe: Maquina
| Atores | Descrição |
| ----- | ------- |
| Especificações | Especificações da maquina. |
| Status | Situação em que a maquina se encontra. |

***
### Classe: Agenda
| Atores | Descrição |
| ----- | ------- |
| Data | Tempo em que a maquina foi alocada. |
| Hora | Tempo em Hora que a maquina foi alocada. |
| Status | Condição de tempo em que se encontra o serviço. |

***
### Classe: Alterar disponibilidade
| Atores | Descrição |
| ----- | ------- |
| Data | Data em que seria realizada a alteração da maquina. |
| Hora | Hora em que seria realizada a alteração da maquina. |
| Status | Condição que se encontra a maquina para realizar a alteração da mesma. |

***
### Classe: Cancelar alocação
| Atores | Descrição |
| ----- | ------- |
| Alocação | Localizar a alocação feita para cancelar a mesma. |