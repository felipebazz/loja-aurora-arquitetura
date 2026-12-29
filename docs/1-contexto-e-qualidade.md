# 1. Contexto e qualidade

## Problema

A Loja Aurora atende site, aplicativo e marketplace com uma aplicação única. São em média 3 mil pedidos por dia, e a última Black Friday teve 28 mil, com pico de 120 por minuto. Seis incidentes no último ano motivaram a nova arquitetura.

## Diagrama de contexto

```mermaid
flowchart LR
    cliente["Cliente<br/>(site e aplicativo)"]
    atendimento["Atendimento"]
    operacao["Operação logística"]
    marketplace["Marketplace parceiro"]

    aurora["Backend da Loja Aurora<br/>catálogo, carrinho, pedidos, pagamentos,<br/>estoque, entrega, nota fiscal, notificações"]

    pagamento["Provedor de pagamento"]
    transportadora["Transportadora"]
    nota["Emissor de nota fiscal"]

    cliente -->|compra e acompanha pedidos| aurora
    atendimento -->|consulta pedidos| aurora
    operacao -->|separa e despacha| aurora
    marketplace -->|envia pedidos| aurora

    aurora -->|autoriza pagamento| pagamento
    aurora -->|cota frete e solicita entrega| transportadora
    aurora -->|emite nota| nota
```

Fora do escopo: recomendação de produtos, marketing e contabilidade. Os dados pessoais seguem a LGPD, e os dados do meio de pagamento ficam somente no provedor.

## Cenários de qualidade

| | Pico | Estoque | Contrato | Modificabilidade |
| --- | --- | --- | --- | --- |
| **Fonte** | Clientes | Dois ou mais clientes | Time de desenvolvimento | Área de negócio |
| **Estímulo** | 120 pedidos por minuto | Compram a última unidade ao mesmo tempo | Muda um campo da API de Pedidos | Troca ou adiciona uma transportadora |
| **Ambiente** | Black Friday, com busca e carrinho em uso intenso | Operação normal ou pico | Produção, com versões antigas do aplicativo em uso | Desenvolvimento |
| **Elemento** | Fechamento de pedido | Estoque | API de Pedidos | Entrega |
| **Resposta** | Pedidos são aceitos sem disputar recursos com a busca | Só um pedido reserva a unidade, e os outros são avisados antes do pagamento | A versão antiga continua funcionando e é marcada como obsoleta | Só o módulo de entrega muda |
| **Meta (medida)** | **95% das respostas em até 2 segundos** | **Zero pedidos confirmados sem unidade reservada** | **Zero quebras na versão antiga por pelo menos 30 dias após o aviso** | **1 módulo alterado, em até 5 dias úteis** |

## Como a arquitetura atende às metas

### Pico: 95% das respostas em até 2 segundos

A arquitetura vai prover meios de escalar os recursos de forma automática, conforme são utilizados.

As páginas de produto são respondidas por um cache, para que a consulta ao catálogo não dispute o banco com o fechamento de pedido. O cache pode ficar até 1 minuto desatualizado, e por isso a disponibilidade é sempre confirmada no checkout.

> **Consequência aceita:** de vez em quando, um cliente vê o item como disponível e descobre no checkout que ele acabou. O aviso vem antes do pagamento, então ninguém paga por um item que não existe, como ocorreu nos 312 pedidos cancelados.

### Estoque: zero pedidos confirmados sem unidade reservada

No início do checkout, o serviço de estoque reserva o item para o cliente por 10 minutos. Se não houver pagamento nesse prazo, o item volta a ficar disponível.

### Contrato: zero quebras na versão antiga

O que foi publicado em produção e está em uso não pode ser alterado de forma incompatível. O contrato pode receber campos novos, mas alterações que quebrem o contrato atual não são permitidas.

Duas medidas complementam essa regra:

- **Trava por versão no aplicativo:** encerrado o prazo de vida de uma versão, o aplicativo exige a atualização.
- **Backend for frontend (BFF):** uma camada entre o aplicativo e os serviços, que reduz o impacto de mudanças internas no contrato usado pelo aplicativo.

### Modificabilidade: 1 módulo alterado, em até 5 dias úteis

A arquitetura vai definir um contrato interno, com propriedades, métodos e *callbacks* comuns a todas as transportadoras. Cada transportadora mantém a própria API, e a Loja Aurora escreve um **adaptador** que traduz essa API para o contrato comum.

Assim, os outros módulos conhecem só o contrato comum, e é possível incluir, trocar ou desativar transportadoras via *feature flag*, inclusive por região.

Essa escolha deixa a complexidade com a Loja Aurora, que precisa criar e manter um adaptador para cada transportadora. Para mitigar isso, os times partem de um template de adaptador com testes prontos do contrato comum.

A meta de 5 dias úteis cobre escrever o adaptador, testar no ambiente da transportadora e publicar em produção.

[Voltar ao índice](../README.md)
