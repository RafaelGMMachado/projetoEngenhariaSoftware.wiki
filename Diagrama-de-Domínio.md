![Tela_AlugarComputador](https://github.com/RafaelGMMachado/projetoEngenhariaSoftware/blob/main/image/Diagrama%20de%20Dominio/DiagramaDominio.png)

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
| Especificações | Especificações técnicas da maquina. |
| Status | Situação em que a maquina se encontra. |
| Valor | Preço do aluguel por hora associado a máquina. |

***
### Classe: Agendamento
| Atores | Descrição |
| ----- | ------- |
| Status | Situação em que o agendamento se encontra. |
| Preço | Preço total do calculado com a quantidade de horas agendadas. |

***
### Classe: Calendário
| Atores | Descrição |
| ----- | ------- |
| Data | Data disponível para aluguel |
| Hora | Hora de início disponível para aluguel. |

***
## Dicionário diagrama de domínio
### Classe: Pagamento
| Atores | Descrição |
| ----- | ------- |
| Nota_Fiscal | Nota Fiscal do serviço. |
| Status | Status do pagamento |