# Modelo de domínio

Versão atualizada em 15/11/2026, preparada com auxílio de IA. Representa o domínio da implementação atual; não altera os arquivos já avaliados na Entrega 2.

```mermaid
classDiagram
class Assinante {
 +celular String
}
class PlanoRefeicoes {
 +quantidadeRefeicoes int
 +periodicidadeEntrega String
 +valor BigDecimal
}
class Assinatura {
 +id UUID
 +preferencia Preferencia
 +status StatusAssinatura
 +protocolo String
}
class Pedido {
 +status StatusPedido
}
class Produto {
 +id String
 +nome String
 +categoria Categoria
}
class ItemPedido {
 +quantidade int
}
class Endereco {
 +rua String
 +numero String
 +bairro String
 +cidade String
 +uf String
 +cep String
}
class Entrega {
 +previsao LocalDate
}
class Pagamento {
 +valor BigDecimal
 +aprovado boolean
 +autorizacao String
}
Assinatura "0..*" --> "1" Assinante : pertence a
Assinatura "0..*" --> "1" PlanoRefeicoes : contrata
Assinatura "1" *-- "1" Pedido : possui
Pedido "1" *-- "1..*" ItemPedido : contem
ItemPedido "0..*" --> "1" Produto : seleciona
Assinatura "1" *-- "1" Endereco : entrega em
Assinatura "1" *-- "1" Entrega : agenda
Assinatura "1" *-- "1" Pagamento : registra
```

Composição indica objetos mantidos no agregado da assinatura; plano e produto são referenciados do catálogo. Produto não guarda a quantidade escolhida: essa responsabilidade pertence a ItemPedido. Assinante representa o cliente validado.

São entidades/valores imutáveis em `src/Dominio.java`. Preferência e estados são enumerações. Nenhum número de cartão real ou código SMS é persistido.

[[Home]] | [Entrega 3](Entrega3Modelos)