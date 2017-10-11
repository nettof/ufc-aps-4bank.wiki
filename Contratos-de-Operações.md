#### Operação: liberaSaque ()

Referências: CDU01 – Realizar saque

Pré-condições: Solicitação de saque em andamento

Pós-condições: 
- Criou-se uma instância de Saque com o valor
- Criou-se uma instância de MultiBank com o id
- Associou-se o Saque a Conta
- Reduziu-se o saldo da Conta
- Associou-se o Saque com o MultiBank

#### Operação: liberaDeposito ()

Referências: CDU02 – Realizar depósito

Pré-condições: Solicitação de depósito em andamento

Pós-condições: 
- Criou-se uma instância de Deposito com o valor
- Criou-se uma instância de MultiBank com o id
- Associou-se o Deposito com a Conta
- Foi aumentado o saldo da Conta
- Associou-se o Deposito com o MultiBank

#### Operação: liberaTransferencia ()

Referências: CDU03 – Realizar transferência

Pré-condições: Solicitação de transferência em andamento

Pós-condições: 
- Criou-se uma instância de Transferencia com o valor, agenciaDestinataria e contaDestinataria
- Criou-se uma instância de SistemaExterno
- Associou-se a Transferencia com a Conta
- Reduziu-se o saldo da Conta
- Associou-se o Sistema com o SistemaExterno