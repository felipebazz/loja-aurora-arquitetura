# ADR-001: Monólito modular como estilo inicial

- **Estado:** aceita
- **Data:** 2026-12-29
- **Autor:** Felipe M.

## Contexto

A Loja Aurora vai substituir a aplicação única que atende site, aplicativo e marketplace. Hoje, busca, carrinho e pedido disputam os mesmos recursos, e na última Black Friday isso deixou a página de produto lenta.

São oito capacidades em escopo e três times de cinco pessoas, sem time dedicado a infraestrutura. É preciso escolher como organizar o backend no início. A separação em serviços independentes não faz parte deste registro e é tratada em "Revisão".

## Forças

- **Modificabilidade:** trocar uma transportadora deve alterar só 1 módulo, em até 5 dias úteis.
- **Trabalho em paralelo:** três times precisam evoluir partes diferentes sem se atrapalhar.
- **Operação simples:** ninguém se dedica à infraestrutura.
- **Pico:** 120 pedidos por minuto, com 95% das respostas em até 2 segundos.

## Alternativas

| Força | Camadas | Microkernel | Monólito modular |
| --- | --- | --- | --- |
| Modificabilidade | Fraca: uma mudança de negócio atravessa todas as camadas | Forte para o que é *plugin*, como transportadoras, e fraca para o resto | Forte: a mudança fica no módulo dono do assunto |
| Trabalho em paralelo | Fraco: os três times mexem nas mesmas pastas | Médio: o núcleo é compartilhado por todos | Forte: cada módulo tem um time dono |
| Operação simples | Forte: uma implantação | Forte: uma implantação | Forte: uma implantação |
| Pico | Escala a aplicação inteira | Escala a aplicação inteira | Escala a aplicação inteira, mas as fronteiras permitem separar um módulo depois |

Manter a aplicação atual foi descartado, porque ela é a origem dos seis incidentes do último ano.

## Decisão

O backend começa como **monólito modular**, com um projeto para cada capacidade. O módulo de entrega usa **microkernel** internamente, com um adaptador para cada transportadora.

As três alternativas são iguais em operação. O monólito modular vence em modificabilidade e em trabalho em paralelo, porque segrega cada responsabilidade e deixa visível onde os módulos se acoplam.

**Caso Prime Video.** Um time do Prime Video juntou em um só processo um serviço de monitoração que era distribuído e cortou mais de 90% do custo de infraestrutura. O gasto maior estava em coordenar as etapas e mover dados entre elas. É um argumento a favor de não distribuir antes da hora.

O caso também tem um limite: trata de um único serviço de um único time, e depois o time precisou criar cópias especializadas quando uma instância não bastou. Por isso, esta decisão vale para o início e tem gatilhos de revisão.

## Consequências

**Positivas**

- Cada time evolui os próprios módulos, com fronteiras claras.
- Há uma só aplicação para implantar, monitorar e corrigir.
- Um módulo pode virar serviço depois, porque os outros já o acessam só pela interface.

**Negativas, aceitas**

- **Os times perdem autonomia para publicar.** As mudanças se acumulam e sobem juntas, em uma implantação semanal combinada entre os três times.
- **Uma falha grave em um módulo pode parar todos.** Rodar mais de uma cópia da aplicação e poder voltar à versão anterior reduz o impacto, mas não elimina o risco.
- **Não dá para escalar só um módulo.** Se o catálogo precisar de mais recursos, a aplicação inteira é replicada.

**Trabalho adicional**

- Dar a cada módulo um usuário próprio no banco, com acesso só às suas tabelas e credencial guardada em um cofre de segredos.
- Manter um calendário de release: implantação na quarta-feira e correções na quinta-feira.
- Em incidente crítico, como compra parada, voltar à versão anterior ou publicar a correção em qualquer dia.

**Calendário de release (exemplo: janeiro de 2027)**

<table>
  <tr>
    <th width="200">Dom</th>
    <th width="200">Seg</th>
    <th width="200">Ter</th>
    <th width="200">Qua</th>
    <th width="200">Qui</th>
    <th width="200">Sex</th>
    <th width="200">Sáb</th>
  </tr>
  <tr>
    <td align="center">&nbsp;</td>
    <td align="center">&nbsp;</td>
    <td align="center">&nbsp;</td>
    <td align="center">&nbsp;</td>
    <td align="center">&nbsp;</td>
    <td align="center">1</td>
    <td align="center">2</td>
  </tr>
  <tr>
    <td align="center">3</td>
    <td align="center">4</td>
    <td align="center">5</td>
    <td align="center"><b>6</b><br>🚀 Release</td>
    <td align="center"><b>7</b><br>🔧 Hotfix</td>
    <td align="center">8</td>
    <td align="center">9</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">11</td>
    <td align="center">12</td>
    <td align="center"><b>13</b><br>🚀 Release</td>
    <td align="center"><b>14</b><br>🔧 Hotfix</td>
    <td align="center">15</td>
    <td align="center">16</td>
  </tr>
  <tr>
    <td align="center">17</td>
    <td align="center">18</td>
    <td align="center">19</td>
    <td align="center"><b>20</b><br>🚀 Release</td>
    <td align="center"><b>21</b><br>🔧 Hotfix</td>
    <td align="center">22</td>
    <td align="center">23</td>
  </tr>
  <tr>
    <td align="center">24</td>
    <td align="center">25</td>
    <td align="center">26</td>
    <td align="center"><b>27</b><br>🚀 Release</td>
    <td align="center"><b>28</b><br>🔧 Hotfix</td>
    <td align="center">29</td>
    <td align="center">30</td>
  </tr>
  <tr>
    <td align="center">31</td>
    <td align="center">&nbsp;</td>
    <td align="center">&nbsp;</td>
    <td align="center">&nbsp;</td>
    <td align="center">&nbsp;</td>
    <td align="center">&nbsp;</td>
    <td align="center">&nbsp;</td>
  </tr>
</table>

- 🚀 **Release:** implantação conjunta dos três times.
- 🔧 **Hotfix:** correções do que foi publicado na quarta-feira.
- 🚨 **Incidente crítico:** qualquer dia, fora do calendário.

## Evidências

- [Diagrama de módulos e regras entre eles](../docs/2-estilo-e-estrutura.md).
- [Cenários de qualidade](../docs/1-contexto-e-qualidade.md), que definem as metas usadas nas forças.
- The Stack, [Prime Video service dumps microservices, cuts AWS bill 90%](https://thestack.technology/amazon-prime-video-microservices-monolith/), 2023. Reportagem sobre o artigo de Marcin Kolny, do Prime Video, que saiu do ar.

Ainda não há medição própria da Loja Aurora. O comportamento no pico precisa ser confirmado com teste de carga.

## Revisão

A decisão será reavaliada se ocorrer um destes sinais:

1. **Recursos:** a meta de 2 segundos deixa de ser cumprida no pico, mesmo com cache e mais cópias da aplicação, e **Catálogo ou Pedidos consome mais da metade da CPU**. Nesse caso, avalia-se separar esse módulo em um serviço próprio, que escala sozinho.
2. **Autonomia:** a implantação semanal é adiada ou desfeita **mais de 2 vezes no mesmo mês** por problema em módulo de outro time.

[Voltar ao índice](../README.md)
