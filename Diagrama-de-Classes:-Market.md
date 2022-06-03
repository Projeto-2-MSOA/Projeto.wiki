Diagrama de Classes

![m2](https://user-images.githubusercontent.com/80078846/171967518-eb1db207-63e0-4a94-8f33-d073fbc5e5ab.png)

### Classe Cliente

Classe dos clientes que usarão o mercado de ações.

### Classe Market

Classe do Market que criará a conta do Cliente e enviará suas ordens de compra e venda
para o DealBroker.

### Classe DealBroker

Classe que, nesta instância, passará as ordens de compra e venda recebidas do Market para
os Associados.

### Classe Relatório

Classe onde são gerados os relatórios feitos pelo Market para fazer o envio aos Associados.

### Classe Associados

Classe que recebe as ordens de compra e venda, assim como os relatórios.