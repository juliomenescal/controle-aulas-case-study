# Controle Aulas

**Um sistema de aulas e pagamentos para um professor particular, construído em torno de uma pergunta: o que acontece entre dar a aula e receber por ela?**

Levei este projeto de um problema do meu próprio trabalho até um produto em uso: requisitos, decisões de produto, critérios de aceitação e publicações. O código foi escrito com IA e avaliado por testes, revisões e esses critérios.

[Estudo de caso (em inglês)](docs/CASE_STUDY.md) · [Arquitetura (em inglês)](docs/ARCHITECTURE.md) · [Vídeo (MP4)](https://github.com/juliomenescal/controle-aulas-case-study/raw/main/assets/demo/controle-aulas-demo.mp4) · [Read in English](README.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="Tela financeira no computador e agenda da semana no celular, ambas com dados sintéticos">
</picture>

<sub>Telas reais do aplicativo, somente com dados sintéticos. O contorno do celular foi acrescentado para a apresentação.</sub>

## O problema

Estudo Engenharia Eletrônica e de Computação na Universidade Federal do Rio de Janeiro (UFRJ). Há cerca de dois anos e meio, também dou aulas particulares de Matemática, Física e Química para alunos do Ensino Fundamental II, do Ensino Médio e do Ciclo Básico de Engenharia.

Com mais alunos, ficou mais difícil acompanhar tudo: aulas recorrentes e pontuais, endereços diferentes e alunos que pagam após cada aula, por semana ou por mês. O Google Agenda organizava meus compromissos, mas eu queria uma ferramenta mais pessoal, que ligasse cada aula ao seu pagamento. Foi assim que surgiu o Controle Aulas.

Uma aula não é apenas um horário: ela tem um preço combinado, pode se repetir, mudar de data ou ser cancelada, e pode acontecer antes de o dinheiro entrar. A agenda sabe quando ela acontece. O extrato sabe quando o dinheiro chegou. Nenhum dos dois sabe qual pagamento quita qual aula.

## A solução

Cada aula é compromisso e também fato financeiro. Por isso, o sistema responde a três perguntas separadas:

- **Quanto eu ganhei?** Pela data da aula.
- **Quanto entrou?** Pela data do pagamento.
- **Quanto falta receber?** Aulas já dadas e ainda não pagas.

Ele também funciona com ferramentas que eu já usava. As aulas são adicionadas ao Google Agenda manualmente, por um link preenchido ou, no caso das recorrentes, por um arquivo `.ics`, e os endereços abrem no Google Maps.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/cash-vs-accrual.pt-BR-dark.svg">
    <img src="assets/diagrams/cash-vs-accrual.pt-BR-light.svg" width="640" alt="Aula de R$ 260 dada em 25 de novembro e paga em 2 de dezembro. A competência conta em novembro, o caixa em dezembro, e o valor está em aberto no fim de novembro.">
  </picture>
</p>

## Destaques de engenharia

1. **Não há saldo gravado para ficar desatualizado.** O que o aluno deve é calculado a partir da aula e dos pagamentos ativos. Um teste compara as versões da regra em SQL e em TypeScript.
2. **Um pedido repetido não cria um segundo pagamento.** Cada pagamento ocorre em uma transação, com trava da aula, chave única do pedido e conferência do teto. [Como funciona](docs/ARCHITECTURE.md#recording-a-payment)
3. **Corrigir não apaga a história.** No início, Desfazer apagava o pagamento. Uma revisão reprovou a versão, e hoje o aplicativo anula o lançamento. [A história completa](docs/CASE_STUDY.md#the-undo-button-that-worked-too-well)
4. **Recorrências com exceções de verdade.** Séries semanais e quinzenais em que uma aula pode mudar ou ser cancelada sem quebrar as outras, com exportação `.ics`.
5. **Uma versão mais rápida foi recusada por segurança.** Ela aceitaria por tempo demais uma chave de sessão já revogada. [O que ficou no lugar](docs/AI_ASSISTED_DEVELOPMENT.md#the-optimisation-that-was-turned-down)

## O produto

<p align="center">
  <a href="https://github.com/juliomenescal/controle-aulas-case-study/raw/main/assets/demo/controle-aulas-demo.mp4"><img src="assets/demo/controle-aulas-preview.webp" width="800" alt="Prévia animada: uma aula pendente é paga por inteiro e a tela financeira se atualiza"></a>
</p>

Uma aula pendente é paga por inteiro, e o Financeiro acompanha. [Baixe o vídeo completo](https://github.com/juliomenescal/controle-aulas-case-study/raw/main/assets/demo/controle-aulas-demo.mp4) (MP4, 74 segundos, 5,7 MB, sem som), gravado no aplicativo real com dados sintéticos.

| Dada, ainda não paga | Paga uma semana depois | Corrigida por anulação |
|:---:|:---:|:---:|
| <img src="assets/screenshots/lesson-pending.png" width="240" alt="Aula de 9 de dezembro, R$ 260, pagamento pendente"> | <img src="assets/screenshots/lesson-paid-late.png" width="240" alt="Aula de 25 de novembro, R$ 260, paga em 2 de dezembro"> | <img src="assets/screenshots/payment-void.png" width="240" alt="Aula paga uma vez, com um lançamento anterior anulado"> |
| A pendência mais comum | Quitada por inteiro, em outro mês | Exceção: o lançamento errado continua visível |

Capturas em tamanho completo: [aula pendente](assets/screenshots/lesson-pending.png) · [paga uma semana depois](assets/screenshots/lesson-paid-late.png) · [lançamento anulado](assets/screenshots/payment-void.png)

![Tela financeira com as aulas dadas e ainda não pagas, ao lado do resumo do mês](assets/screenshots/receivables.png)

## Onde estão as evidências

| Área | O que procurar | Documento (em inglês) |
|---|---|---|
| Produto | Uma rotina real transformada em requisitos, decisões e correções | [Estudo de caso](docs/CASE_STUDY.md) |
| Backend | Transações, travas, pedidos repetidos e regras de acesso | [Arquitetura](docs/ARCHITECTURE.md) |
| Lógica financeira | Caixa e competência, valores em centavos inteiros, correções rastreáveis | [Estudo de caso](docs/CASE_STUDY.md#one-lesson-two-months) |
| Escolhas | O que foi decidido e o que cada escolha custou | [Decisões de engenharia](docs/ENGINEERING_DECISIONS.md) |
| Qualidade | O que cada grupo de testes comprova e o que não comprova | [Qualidade e testes](docs/QUALITY_ASSURANCE.md) |
| Trabalho com IA | Papéis, critérios de aprovação e versões rejeitadas | [Desenvolvimento assistido por IA](docs/AI_ASSISTED_DEVELOPMENT.md) |

## Arquitetura

Feito com Next.js 16, React 19, TypeScript, PostgreSQL, Supabase e Tailwind CSS 4, com hospedagem na Vercel.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/architecture.pt-BR-dark.svg">
    <img src="assets/diagrams/architecture.pt-BR-light.svg" width="640" alt="Navegador, servidor Next.js com proxy, leitura e escrita, e Supabase com Auth e PostgreSQL">
  </picture>
</p>

Uma aplicação Next.js e um banco PostgreSQL. As regras de pagamento que precisam resistir a rede lenta ou toque duplo ficam no banco. Mais em [Arquitetura](docs/ARCHITECTURE.md) e [Decisões de engenharia](docs/ENGINEERING_DECISIONS.md).

## Desempenho

| Métrica | Antes | Depois | Variação |
|---|---:|---:|---:|
| JavaScript inicial do Financeiro (gzip) | 319 KiB | 183 KiB | −43% |
| Resposta do servidor, Semana | 506 ms | 257 ms | −49% |
| Resposta do servidor, Financeiro | 543 ms | 299 ms | −45% |

Resultados de laboratório, não de produção. Os tempos do servidor usam banco simulado a 100 ms por consulta; a 30 ms, as reduções são de 44% e 35%. [Método e limites](docs/PERFORMANCE.md)

## Confiabilidade e testes

355 testes automatizados, todos executados e aprovados em 23 de dezembro de 2026: 220 de regras de negócio, 86 de banco de dados, 25 de interface, 14 de ponta a ponta e 10 de concorrência e isolamento de dados. A cobertura não é medida e não há integração contínua. [O que cada grupo comprova](docs/QUALITY_ASSURANCE.md)

## Meu papel e o uso de IA

O código foi escrito com o Claude Code, e o Codex revisou versões selecionadas separadamente. Eu identifiquei a necessidade, defini requisitos e comportamentos esperados, estabeleci prioridades e critérios de aceitação, avaliei resultados e decidi o que seria aprovado, rejeitado ou publicado. As duas ferramentas são de IA, portanto essas revisões não são auditorias humanas externas. [Como foi o processo](docs/AI_ASSISTED_DEVELOPMENT.md)

## Privacidade

O aplicativo em uso guarda informações reais de alunos reais. Por isso, endereço, código e dados não são publicados aqui. Todos os alunos, valores e endereços exibidos foram inventados para este repositório. [Detalhes](docs/PRIVACY.md)

## Situação do projeto

Projeto pessoal, usado por uma pessoa: eu. O código é privado e não faz parte deste repositório, que documenta o trabalho como caso de portfólio.

**Direitos.** Todos os direitos reservados. Você pode ler e compartilhar o link. Nenhuma licença é concedida para reutilizar textos, imagens ou o aplicativo. Os diagramas incorporam parte da fonte [Geist](https://github.com/vercel/geist-font), que tem licença própria ([SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/)).
