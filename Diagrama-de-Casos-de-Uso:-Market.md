Diagrama de Casos de Uso

![m1](https://user-images.githubusercontent.com/80078846/171967301-068aa3fc-68d5-4bdf-aea4-d2795224672c.png)

### Cliente

Deve possuir uma conta corrente e realiza abertura da conta através do Market.
Coloca ordem de compra e ordem de venda e as envia ao DealBroker através do Market.

### Market

Realiza abertura e manutenção da conta de cada cliente após sua solicitação.
Fornece relatório individual das posições e relatório dos ativos dos Clientes aos
Associados. Envia ordem de compra e ordem de venda colocados pelos Clientes ao DealBroker.

### DealBroker

Disponibiliza ordens de compra e ordens de venda recebidos do Market aos associados. 

### Associados

Recebem os relatórios individuais das posições dos Clientes e os relatórios dos ativos 
dos Clientes fornecidos pelo Market.
