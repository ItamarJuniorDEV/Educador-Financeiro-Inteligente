# Arquitetura

O Meta Clara é um app só de navegador, feito para ganhar um back-end depois.
Este é o desenho do projeto completo: onde cada parte mora e por quê.
Pastas e arquivos entram conforme o projeto avança.

## Pastas

- `src/features/simulation`: perguntas, contas e histórico.
- `src/features/insights`: página de resultado e diagnóstico feito com IA.
- `src/features/auth`: entrar, criar conta e proteger páginas.
- `src/features/goals`: metas, registros do mês e conselhos.
- `src/shared`: o que serve a mais de um assunto.

Dentro de cada assunto:

- `*Page.tsx` monta a tela.
- `components/` tem as peças da tela.
- `use*.ts` tem os hooks. Os que buscam dados usam TanStack Query.
- `*Service.ts` lê e grava os dados ou fala com a IA.
- Os outros arquivos `.ts` guardam tipos, textos e regras puras. As regras de cálculo têm teste ao lado.

## Quem pode usar quem

- `shared` não conhece nenhum assunto.
- `simulation` não conhece os outros assuntos.
- `insights` e `auth` podem usar `simulation`.
- `goals` pode usar `simulation` e `auth`.

Nunca no sentido contrário. Assim, mudar metas não quebra a simulação.

## Caminho dos dados

Tela, hook, serviço, armazenamento. As páginas nunca leem o `localStorage` direto. Só o tema tem acesso próprio.

Dados salvos (menos o tema), respostas da IA e respostas da API passam por um schema do Zod antes de chegar à tela.

## Decisões

- **Dinheiro em centavos inteiros.** Decimais acumulam pequenos erros nas contas.
- **Meses como texto `AAAA-MM`.** Comparam em ordem e não dependem de fuso horário.
- **O código faz a conta, e a IA explica.** O resultado aparece mesmo se a IA falhar.
- **Simulação sem conta.** Ela é salva no navegador e só vira meta depois do login. Com a IA ligada, os dados da simulação e da meta são enviados ao Gemini.
- **Login de demonstração.** Ainda não há servidor, então a senha nunca é guardada.
- **App publicado sem a chave do Gemini.** O que está no navegador é visível para todos.

## Quando o back-end chegar

O contrato da API está em `docs/openapi.yaml`.
Conta, metas, conselho e diagnóstico têm uma interface no serviço. A troca do navegador pela API tem dois passos:

1. Uma nova versão de cada serviço cumpre a mesma interface e usa `fetch`.
2. `authService.ts`, `goalService.ts`, `adviceService.ts` e `insightService.ts` passam a exportar essa versão.

As regras de cálculo não mudam. Nas telas, mudam os textos de demonstração e as mensagens de erro.
