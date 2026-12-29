# 2. Estilo e estrutura

## Estilo inicial: monólito modular

O backend começa como um **monólito modular**: uma única implantação, com um projeto para cada capacidade da loja. Cada módulo tem uma só responsabilidade, o que permite evoluir cada um de forma organizada e deixa visíveis os pontos de acoplamento.

A implantação única também combina com a equipe, que tem três times de cinco pessoas e nenhum time dedicado a infraestrutura.

O módulo de entrega usa ainda o estilo **microkernel**: o núcleo define o contrato comum, e cada transportadora é um adaptador que se encaixa nele.

## Diagrama de módulos

```mermaid
flowchart TB
    subgraph t2["Time 2"]
        carrinho["Carrinho"]
        catalogo["Catálogo"]
        estoque["Estoque"]
    end

    subgraph t1["Time 1"]
        pedidos["Pedidos"]
        pagamentos["Pagamentos"]
        nota["Nota fiscal"]
    end

    subgraph t3["Time 3"]
        notificacoes["Notificações"]
        subgraph entrega["Entrega (microkernel)"]
            nucleo["Núcleo: contrato comum"]
            adA["Adaptador<br/>transportadora A"]
            adB["Adaptador<br/>transportadora B"]
            nucleo --- adA
            nucleo --- adB
        end
    end

    carrinho -->|consulta produto| catalogo
    pedidos -->|lê os itens| carrinho
    pedidos -->|reserva por 10 min| estoque
    pedidos -->|autoriza| pagamentos
    pedidos -->|calcula frete e envia| nucleo
    pedidos -->|emite| nota
    pedidos -->|avisa o cliente| notificacoes
```

As setas indicam qual módulo chama qual. O módulo de pedidos coordena o fechamento da compra.

## Regras entre módulos

1. Um módulo só fala com outro pela interface pública dele.
2. Um módulo não lê nem altera as tabelas de outro.
3. Não existe um objeto de domínio compartilhado. Cada módulo guarda a própria visão do dado, e o que circula entre eles é o identificador.

O produto é o principal exemplo da regra 3:

| Módulo | O que "produto" significa para ele |
| --- | --- |
| Catálogo | Identificador, nome, descrição, fotos e preço atual (dono do cadastro) |
| Estoque | Identificador, quantidade disponível e quantidade reservada |
| Entrega | Identificador, peso e dimensões |
| Pedidos | Identificador, nome e preço **no momento da compra** |

## Importação do catálogo do fornecedor

A importação usa o estilo ***pipes and filters***: cada etapa faz uma só coisa e entrega o resultado para a próxima. Ela roda dentro do módulo de catálogo, separada das compras.

```mermaid
flowchart LR
    arquivo["Arquivo do<br/>fornecedor"] --> ler["Ler"]
    ler --> validar["Validar"]
    validar -->|válidos| transformar["Transformar"]
    transformar --> gravar["Gravar"]
    gravar --> catalogo[("Catálogo")]
    validar -->|com erro| rejeitados[("Rejeitados")]
    rejeitados --> avisar["Avisar o<br/>fornecedor"]
```

| Etapa | Entrada | O que faz | Saída |
| --- | --- | --- | --- |
| Ler | Arquivo do fornecedor | Separa o arquivo em itens | Itens no formato do fornecedor |
| Validar | Itens no formato do fornecedor | Confere os campos obrigatórios, como código e preço | Itens válidos ou rejeitados com o motivo |
| Transformar | Itens válidos | Converte para o formato do catálogo da Aurora | Produtos |
| Gravar | Produtos | Cria ou atualiza pelo código do fornecedor | Catálogo atualizado |

**Itens com erro não param a importação.** Em um arquivo de 5 mil produtos com 30 inválidos, os outros 4.970 são gravados e os 30 vão para os rejeitados. Cada rejeição também é registrada em *log*.

**Aviso ao fornecedor.** No fim da importação, o fornecedor recebe um único aviso com todos os itens rejeitados:

```json
{
  "importacaoId": "imp-2026-001",
  "recebidos": 5000,
  "gravados": 4970,
  "rejeitados": 30,
  "itens": [
    { "linha": 212, "codigo": "AF-123", "campo": "preco", "motivo": "Preço não informado" }
  ]
}
```

O aviso vai por *webhook* para o fornecedor que oferece um *endpoint*. Para os demais, o mesmo conteúdo segue por e-mail. Se o aviso falhar, a importação continua válida e o envio é tentado de novo.

O fornecedor pode corrigir e reenviar o arquivo sem duplicar produtos, porque a gravação usa o código do fornecedor como chave.

[Voltar ao índice](../README.md)
