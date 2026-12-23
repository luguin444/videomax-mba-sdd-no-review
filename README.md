# VideoMax: SDD sem validação independente

> Fork de estudo de [`devfullcycle/videomax-mba-sdd-no-review`](https://github.com/devfullcycle/videomax-mba-sdd-no-review), do MBA de Engenharia de Software com IA da Full Cycle.
>
> Projeto par: [`mba-ia-videomax-harness-scaffold`](https://github.com/luguin444/mba-ia-videomax-harness-scaffold), o mesmo produto feito com um loop de avaliação e correção.

O VideoMax recebe vídeos, transcreve e gera resumos com IA. Aqui ele foi feito com SDD (*Spec-Driven Development*): a IA escreve PRD, spec e plano, e depois implementa.

O repositório não explica o "no-review". Pelo conteúdo, a leitura é que falta uma revisão independente: o agente que implementa também roda os testes e confere os critérios de aceite.

As conclusões vêm da leitura do código de auth, upload, pipeline e admin. O app não foi executado.

## Diferenças

| | Este repositório | [`harness-scaffold`](https://github.com/luguin444/mba-ia-videomax-harness-scaffold) |
|---|---|---|
| Fluxo | PRD → spec + plano → implementa | PRD → spec + plano + **contrato** → implementa → **avalia** → **corrige** → avalia |
| Quem confere | O mesmo agente que implementou | Um agente separado, que não pode alterar o código |
| Skills | [`prd-writer`](.claude/skills/prd-writer/SKILL.md), [`spec-writer`](.claude/skills/spec-writer/SKILL.md), [`implement-feature`](.claude/skills/implement-feature/SKILL.md) | As mesmas, evoluídas, mais as de avaliação, correção e arquitetura |
| Arquitetura | Next.js único | Monorepo: backend em clean architecture + web em Next.js |
| Features com spec | 6 | 12 |
| Histórico | Commits por etapa, bom para acompanhar a evolução | Um commit `init` |

**Nenhum dos dois tem um código muito melhor.** Este é mais simples de seguir. O outro é mais estruturado e segue melhor o contrato. As diferenças também não vêm só da validação, porque a arquitetura e as skills mudaram junto.

## O que ficou bom sem validação

- **Fila segura para vários workers**, com [`FOR UPDATE SKIP LOCKED`](app/_lib/pipeline/queue.ts#L60).
- **Transições de status condicionais.** Só mudam se o [status atual for o esperado](app/_lib/pipeline/status.ts), o que evita sobrescrever outra alteração.
- **Atualizações pontuais.** Renomear [grava só o título](app/_lib/videos/libraryRepository.ts#L31). O projeto par regrava o registro inteiro e pode perder a mudança.
- **Testes de integração com Postgres real**, via [Testcontainers](tests/setup/testcontainers.ts).

## O que uma validação teria pegado

### 1. O retry que não reprocessa

O botão de retry da biblioteca chama [`requestRetry`](app/_lib/videos/actions.ts#L176), que muda o status para `validating`. O job continua marcado como falho, e a fila [ignora jobs falhos](app/_lib/pipeline/queue.ts#L58). O vídeo fica preso em `validating`.

A causa está nas specs, escritas para features da mesma leva:

- A [F04](docs/F04-video-library/spec.md?plain=1#L158) diz que a F07 vai pegar o vídeo no próximo scan.
- A [F07](docs/F07-background-processing-pipeline/spec.md?plain=1#L176) cria um endpoint de retry e diz que a F04 vai ligar o botão nele.

Cada uma contou com a outra, e ninguém conferiu depois. Os testes dessa ação só verificam a troca de status, não se o vídeo volta a ser processado.

### 2. Upload que pode nunca ser processado

Se a criação do job falhar, o upload segue normalmente. O [comentário](app/_lib/videos/upload.ts#L143) diz que isso se corrige sozinho, mas o backfill só existe na migration, que roda uma vez.

## Melhorias neste projeto

- [ ] Fazer o botão da biblioteca usar [`POST /api/videos/:id/retry`](app/api/videos/%5Bid%5D/retry/route.ts), que já recoloca o job na fila, e remover `requestRetry`.
- [ ] Criar um teste de ponta a ponta: vídeo falha, usuário clica em retry, vídeo chega a `ready`.
- [ ] Criar uma rotina que ache vídeos em `validating` sem job.
- [ ] Mudar status e etapa do job na mesma transação. Hoje são [duas gravações](app/_lib/pipeline/stages/transcribe.ts), e uma queda entre elas deixa os dois divergentes.
- [ ] Guardar só o hash do token de sessão. Hoje o [token é o próprio ID](app/_lib/auth/session-store.ts) no banco.

## Aprendizados para uma skill de validação

1. **Testar a jornada, não o passo.** "O status mudou" passou, mas "o vídeo foi reprocessado" falharia.
2. **Listar o que uma feature espera da outra** e conferir quando as duas estiverem prontas.
3. **Desconfiar de comentários que prometem recuperação automática.** Procurar o código que cumpre a promessa.
4. **Quem implementa não deve dar o veredito.** O agente testa o que entendeu, então repete o próprio engano.
5. **Validar não substitui revisar o código.** O projeto par tinha avaliador e ainda assim ficou com código de teste em produção.

O rascunho da skill `validate-implement`, que junta os aprendizados dos dois projetos, está no [README do projeto par](https://github.com/luguin444/mba-ia-videomax-harness-scaffold#rascunho-skill-validate-implement).

---

*README original do projeto:*

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
