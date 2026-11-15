# Storyboard e classes candidatas

Versão organizada em 15/11/2026, baseada no caso de uso original e na fronteira Java atual. Preparada com auxílio de IA. Não substitui a gravação de apresentação dos integrantes pedida no enunciado.

| Tela | Dados/ação | Próxima etapa |
|---|---|---|
| 1. Identificação | Celular fictício e código SMS simulado | Código válido libera os planos |
| 2. Plano | Quantidade, periodicidade e preço; escolher ID | Preferências |
| 3. Preferências | Tradicional, vegetariana, sem lactose ou ambas | Cardápio filtrado |
| 4. Cardápio | Principal, acompanhamento e sobremesa; ID e quantidade | Resumo |
| 5. Resumo | Mostrar composição e confirmar | Endereço; excesso retorna à seleção |
| 6. Endereço | Rua, número, bairro, cidade, UF e CEP; confirmar | Adesão aguardando pagamento |
| 7. Pagamento | Total e token SIMULADO | Recusa permite repetir; aprovação conclui |
| 8. Confirmação | Plano, itens, periodicidade, endereço, primeira entrega e protocolo | Encerrar |

```mermaid
flowchart LR
 A[Celular e código] --> B[Plano]
 B --> C[Preferências]
 C --> D[Principal e complementos]
 D --> E[Resumo]
 E --> F[Endereço]
 F --> G[Pagamento]
 G --> H[Confirmação]
 G -->|Recusado| G
 E -->|Quantidade excedida| D
 A -->|Código inválido| A
```

## Classes candidatas

Assinante (celular), PlanoRefeicoes (quantidade, periodicidade, valor), Produto (categoria e compatibilidade), ItemPedido (produto e quantidade), Pedido (itens e status), Endereco, Entrega (previsão), Pagamento (valor, autorização e status), Assinatura (ID, plano, preferência e protocolo).

Fronteira: TelaAssinatura. Controlador: AssinaturaController. Coleções: Catalogo. Persistência: ArquivoAssinaturas. Integrações simuladas: ProcessadorSMS e OperadoraCartao.

[[Home]] | [Entrega 4](Entrega4Implementacao)