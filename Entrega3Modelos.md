# Modelos de projeto e sequência

Versão de 15/11/2026 correspondente ao Java atual, preparada com auxílio de IA. Inclui objetos e criações ausentes na Entrega 3 original.

## Classes de projeto

```mermaid
classDiagram
class TelaAssinatura {
 <<boundary>>
 +executar()
}
class AssinaturaController {
 <<control>>
 +iniciarAssinatura(celular)
 +confirmarCodigo(codigo) boolean
 +confirmarPlano(id)
 +registrarPreferencias(preferencia)
 +confirmarItens(categoria,quantidades)
 +confirmarSelecao()
 +confirmarEndereco(endereco)
 +autorizarPagamento(token) boolean
}
class Catalogo {
 <<collection>>
 +listarPlanos()
 +buscarPlano(id)
 +buscarProduto(id)
 +listar(categoria,preferencia)
}
class ArquivoAssinaturas {
 +salvar(assinatura)
 +carregar(id) Assinatura
}
class ProcessadorSMS {
 +enviarCodigo(celular)
 +validarCodigo(codigo) boolean
}
class OperadoraCartao {
 <<interface>>
 +autorizar(valor,token) Resultado
}
class Assinatura {
 <<entity>>
 +ativar(autorizacao) Assinatura
 +confirmacao() String
}
TelaAssinatura --> AssinaturaController : delega
AssinaturaController --> Catalogo : consulta
AssinaturaController --> ProcessadorSMS : valida
AssinaturaController --> OperadoraCartao : autoriza
AssinaturaController --> ArquivoAssinaturas : persiste
AssinaturaController --> Assinatura : cria
```

As associações entre entidades constam na [Entrega 2](Entrega2Dominio). A fronteira não grava arquivos nem autoriza pagamentos diretamente. O controlador cria o agregado e delega as regras e a persistência.

## Fluxo principal

```mermaid
sequenceDiagram
actor Cliente
participant T as TelaAssinatura
participant C as AssinaturaController
participant S as ProcessadorSMS
participant Cat as Catalogo
participant A as Assinatura
participant O as OperadoraCartao
participant F as ArquivoAssinaturas
Cliente->>T: informar celular
T->>C: iniciarAssinatura(celular)
Note over C: new Assinante(celular)
C->>S: enviarCodigo(celular)
Cliente->>T: informar código
T->>C: confirmarCodigo(codigo)
C->>S: validarCodigo(codigo)
S-->>C: true
T->>C: listarPlanos()
C->>Cat: listarPlanos()
T->>C: confirmarPlano(id)
C->>Cat: buscarPlano(id)
T->>C: registrarPreferencias(preferencia)
loop Principal, acompanhamento, sobremesa
T->>C: listarProdutos(categoria)
C->>Cat: listar(categoria,preferencia)
T->>C: confirmarItens(categoria,quantidades)
C->>Cat: buscarProduto(id)
Note over C: new ItemPedido(produto,quantidade)
end
T->>C: confirmarSelecao()
Note over C: Pedido.contarRefeicoes e Plano.validarQuantidade
Cliente->>T: confirmar endereço
T->>C: confirmarEndereco(endereco)
Note over C,A: new Pedido, Entrega e Pagamento
C->>A: new Assinatura(...,AGUARDANDO_PAGAMENTO)
C->>F: salvar(pendente)
T->>C: autorizarPagamento(token)
C->>O: autorizar(valor,token)
O-->>C: aprovado e autorização
C->>A: ativar(autorizacao)
Note over A: Pedido.aprovar e Pagamento.registrarAprovacao
A-->>C: nova Assinatura ATIVA com protocolo
C->>F: salvar(ativa)
T->>A: confirmacao()
A-->>Cliente: plano, itens, periodicidade, endereço, previsão e protocolo
```

## FA1 — código inválido

```mermaid
sequenceDiagram
actor Cliente
participant T as TelaAssinatura
participant C as AssinaturaController
participant S as ProcessadorSMS
loop Até três erros
Cliente->>T: código inválido
T->>C: confirmarCodigo(codigo)
C->>S: validarCodigo(codigo)
S-->>C: false e decremento de tentativas
T-->>Cliente: erro e tentativas restantes
end
Note over S: Terceiro erro inutiliza código
T->>C: iniciarAssinatura(celular), se cliente pedir reenvio
C->>S: enviarCodigo(celular)
```

## FA2 — excesso de refeições

```mermaid
sequenceDiagram
participant T as TelaAssinatura
participant C as AssinaturaController
participant P as PlanoRefeicoes
T->>C: confirmarSelecao()
C->>P: validarQuantidade(6)
P-->>C: false, limite 5
C-->>T: IllegalArgumentException com limite
T->>C: confirmarItens(PRINCIPAL,quantidades corrigidas)
T->>C: confirmarSelecao()
```

## FA3 — pagamento recusado

```mermaid
sequenceDiagram
participant T as TelaAssinatura
participant C as AssinaturaController
participant O as OperadoraCartao
T->>C: autorizarPagamento(RECUSAR)
C->>O: autorizar(valor,token)
O-->>C: aprovado=false
C-->>T: false
Note over C: Mantém AGUARDANDO_PAGAMENTO e pedido PENDENTE
T->>C: autorizarPagamento(APROVAR), em nova tentativa
C->>O: autorizar(valor,token)
O-->>C: aprovado=true e autorização
Note over C: Retorna à ativação e gravação do fluxo principal
```

[Modelos completos e correspondência com a Entrega 3 anterior](https://github.com/kauadev77/minha-refeicao-projeto-software/blob/main/MODELOS.md).

[[Home]] | [Entrega 4](Entrega4Implementacao)