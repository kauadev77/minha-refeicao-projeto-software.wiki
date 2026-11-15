# Implementação do caso de uso

Grupo cadastrado: Kauã de Jesus Soares (10254229) e Luiz Augusto de Sá Alves Ribeiro (10322522). Código e documentação preparados com auxílio de OpenAI Codex em 15/11/2026. Luiz Augusto gravou a apresentação técnica usada na versão atual do vídeo. A apresentação de Kauã e o registro completo da divisão real de trabalho ainda precisam ser complementados pelo grupo.

## Entregáveis técnicos

- [Código-fonte Java](https://github.com/kauadev77/minha-refeicao-projeto-software/tree/main/src).
- [README com instruções](https://github.com/kauadev77/minha-refeicao-projeto-software/blob/main/README.md).
- [Vídeo técnico com apresentação de Luiz Augusto](https://github.com/kauadev77/minha-refeicao-projeto-software/raw/refs/heads/main/demonstracao-tecnica.mp4).
- [Saída real da demonstração](https://github.com/kauadev77/minha-refeicao-projeto-software/blob/main/DEMONSTRACAO.txt).
- [Diagramas de projeto e sequência](Entrega3Modelos).

O vídeo atual usa seis gravações originais de voz de Luiz Augusto, fornecidas em 15/11/2026, sincronizadas com as cenas e com o volume equilibrado. A saída exibida foi capturada do programa. Não há voz sintética nesta versão. SMS e operadora são simuladores locais; nenhum SMS real ou pagamento real é efetuado.

## Compilar e executar

Requisito: JDK 17 ou superior, sem bibliotecas externas. Na raiz do repositório:

```sh
mkdir out
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

```sh
java -cp out Main --demo
java -cp out CenarioTest
```

O modo `--demo` mostra os fluxos principal e FA1, FA2 e FA3. A interface normal permite inserir os dados no terminal. Para reler uma assinatura do modo interativo: `java -cp out Main --consultar UUID`, usando o UUID do protocolo sem o prefixo MR-.

## Mapeamento UML → Java

| Objeto/modelo | Código e responsabilidade |
|---|---|
| Fronteira | TelaAssinatura coleta escolhas e apresenta confirmação |
| Controlador | AssinaturaController coordena a ordem e delega operações |
| Assinante, Plano, Produto, ItemPedido | Tipos de domínio explícitos, com validações |
| Pedido | Guarda composição e conta refeições principais |
| Endereco, Entrega | Dados de entrega e previsão da primeira entrega |
| Assinatura e Pagamento | Transições imutáveis de estado e autorização |
| Coleções | Catalogo lista planos e filtra produtos por preferência |
| Persistência | ArquivoAssinaturas grava/relê agregado completo em TXT |

## Fluxos verificados

**Principal:** celular → código → plano → preferência → principal/acompanhamento/sobremesa → resumo → endereço → pagamento → confirmação completa.

**FA1:** três códigos errados bloqueiam a validação; novo envio permite nova tentativa.

**FA2:** plano de cinco rejeita seis refeições e mantém a seleção aberta para ajuste.

**FA3:** recusa mantém assinatura aguardando pagamento; nova tentativa aprovada ativa assinatura e aprova pedido. Sair mantém a adesão pendente.

## Persistência

Um arquivo `dados/UUID.txt` por assinatura, no formato textual Properties. Endereço confirmado grava a adesão pendente. Aprovação grava assinatura ativa, pedido aprovado, pagamento aprovado, autorização e protocolo. A gravação usa temporário e substituição atômica quando disponível. Códigos SMS e tokens de cartão não são persistidos. `dados-demo/` é separado para demonstração.

## Decisões e limites

- Planos, preços, cardápio e previsão de dois dias são dados/regras demonstrativos.
- Refeição é contada pelo prato principal; complementos não podem superar a quantidade de principais.
- Escolher menos que a capacidade do plano mantém o preço fixo.
- Simuladores não representam integrações produtivas de SMS/cartão.
- A consulta lê registros após reinício; retomar pagamento após reiniciar não foi implementado.
- Apresentação técnica de Luiz Augusto incorporada. A apresentação de Kauã e o registro completo da divisão real de trabalho seguem pendentes.

Verificação local: 31 verificações automatizadas e um fluxo interativo completo do terminal com recusa e nova tentativa.

[[Home]] | [Modelos](Entrega3Modelos)