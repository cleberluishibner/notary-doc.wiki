## Campos Principais

| Campo             | Descrição                                                                                                  |
|-------------------|------------------------------------------------------------------------------------------------------------|
| **id**            | Identificador único da conta a receber.                                                                    |
| **customerId**    | Identificador do cliente.                                                                                  |
| **userId**        | Identificador do usuário responsável.                                                                      |
| **serviceId**     | Identificador do serviço relacionado.                                                                      |
| **createdAt**     | Data de criação da conta.                                                                                  |
| **totalAmount**   | Valor total da conta.                                                                                      |
| **discountAmount**| Valor de desconto aplicado.                                                                                |
| **description**   | Descrição da conta.                                                                                        |
| **paymentMethod** | Forma de pagamento:<br> - **cash**: baixa imediata ou lançamento (recebido)<br> - **installment**: parcelamento e vencimentos futuros (parcial ou pendente)<br> - **check**: realizar a baixa após o depósito/recebimento (pendente) |
| **status**        | Situação da conta:<br> - **pending**<br> - **paid**<br> - **partial**<br> - **canceled**                  |

---

## Campos Somente Leitura ou Calculados

| Campo             | Descrição                                 |
|-------------------|--------------------------------------------|
| **receivedAmount**| Valor já recebido.                         |
| **amountDue**     | Valor ainda a receber.                     |

---

## Parcelas

Cada conta a receber pode conter uma ou mais parcelas.

| Campo                  | Descrição                                                        |
|------------------------|------------------------------------------------------------------|
| **id**                 | Identificador único da parcela.                                  |
| **receivableId**       | Identificador da conta a receber associada.                      |
| **dueDate**            | Data de vencimento da parcela.                                   |
| **installmentAmount**  | Valor total a receber nesta parcela.                           |
| **receivedAmount**     | Valor já recebido nesta parcela.                                 |
| **discountAmount**     | Valor de desconto aplicado na parcela.                           |
| **amountLateInterest** | Valor dos juros em atraso.                                        |
| **amountLateFee**      | Valor da multa por atraso.                                       |
| **status**             | Status da parcela:<br> - **PENDING**<br> - **PAID**<br> - **OVERDUE** |

---

## Observações
- O status das parcelas e da conta refletem o andamento dos recebimentos.