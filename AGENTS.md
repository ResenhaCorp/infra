# AGENTS.md

Orientação para agentes de IA (e pessoas) neste repositório. As regras gerais estão no
[CONTRIBUTING da organização](https://github.com/ResenhaCorp/.github/blob/main/CONTRIBUTING.md).

## Onde estão as decisões

O repositório privado [`docs`](https://github.com/ResenhaCorp/docs) é a fonte das regras do
produto e da arquitetura. Leia antes de mudar comportamento:
- `CONTEXT.md`: glossário do domínio. Use esses nomes no código.
- `docs/adr/`: decisões numeradas. A citação "ADR 0074" aponta para lá.
- `docs/system-design.md` e `docs/arquitetura.md`: visão geral do sistema.

Regra nova ou mudança de arquitetura entra primeiro como ADR no `docs`.

## Stack

- Terraform da AWS e da Cloudflare.
- Conferir: `terraform fmt -check -recursive`, `terraform validate`, `tflint --recursive`, `trivy config .`.
- Todo valor secreto entra por variável; `terraform apply` só pelo CI com aprovação no ambiente `producao`.

## Regras

- Branch curta a partir da `develop`; PR para a `develop`. Nunca push direto na `develop` nem na `main`.
- Commits e título do PR em Conventional Commits, português, infinitivo: `feat(palpite): calcular pontos`.
- Nomes do domínio em português; teste com nome em português descrevendo a regra.
- Rodar lint, tipos, build e testes antes de abrir o PR. O SonarQube exige 80% de cobertura no código novo.
- Nenhum segredo no repositório, nem em exemplo ou teste.

## Modelo do sistema e datasets

O repositório `modelo` diz o que cada subsistema tem que fazer e quais datasets o cobrem.

- Mudança em `datasets/`, `modelo/` ou num `esperado.json` precisa ser avisada na descrição
  do PR e levar a label `datasets`: exige 2 aprovações humanas.
- Agente de IA nunca aprova PR, nem o próprio nem o dos outros.
