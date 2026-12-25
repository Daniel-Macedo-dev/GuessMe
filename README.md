# GuessMe

Frontend do GuessMe, um jogo de investigação no navegador: uma IA escolhe em segredo um personagem e você descobre qual é fazendo perguntas de sim ou não, antes de gastar o limite de perguntas. A lógica do jogo e a integração com o Gemini ficam na [guessme-api](https://github.com/Daniel-Macedo-dev/guessme-api) (Java e Spring Boot). Este repositório é só a interface.

O visual é o "Casefile Noir", escrito em CSS próprio, sem framework de UI.

![Partida em andamento: perguntas com respostas SIM, NÃO e TALVEZ ao lado do Caderno de Evidências](docs/imagens/partida.png)

![Tela inicial do GuessMe, com o botão para abrir um caso e a ficha do caso](docs/imagens/inicio.png)

As imagens vêm das capturas de `npm run screenshots`, com a API simulada (a primeira foi recortada).

## O que o app faz

- Partida por categoria, com as categorias vindas da API. As perguntas recebem respostas SIM, NÃO, TALVEZ ou desconhecido, e o jogador pode pedir dicas.
- Caderno de evidências: cada resposta vira confirmada, refutada ou inconclusiva, e as dicas entram como inteligência.
- Arquivo de casos em `/archive`, com busca, filtros por categoria, período e dicas, ordenação, replay da conversa e indicação de retenção.
- Portabilidade do arquivo: exportação de um caso em JSON ou SVG, exportação do arquivo completo e importação com validação, relatório de duplicados e de capacidade.
- Estatísticas em `/stats`: distribuição de respostas, evidências, categorias e casos de destaque.
- Patente de agente e conquistas, calculadas a partir dos casos resolvidos.
- PWA instalável, com página offline e aviso de conexão.
- Os casos e as estatísticas ficam no `localStorage` do navegador. Não há login nem conta.

Rotas: `/`, `/game`, `/how-it-works`, `/stats` e `/archive`.

## Stack

React 19, TypeScript, Vite 7, React Router 7, `vite-plugin-pwa`, ESLint e Playwright. Docker com nginx para servir o build.

## Como rodar

Requisitos: Node.js e npm. A [guessme-api](https://github.com/Daniel-Macedo-dev/guessme-api) precisa estar rodando em `http://localhost:8080` (ela exige uma chave do Gemini); os testes E2E não precisam dela.

```bash
cd guessme
npm install
npm run dev        # http://localhost:5173
```

A URL da API vem de `VITE_API_BASE_URL` (padrão `http://localhost:8080`). Ela é embutida no bundle em tempo de build; para outro valor, defina a variável antes de `npm run build`. Há um `.env.example` em `guessme/`.

| Script | Função |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção em `dist/` |
| `npm run preview` | Serve o build localmente (use para testar o PWA) |
| `npm run lint` | ESLint |
| `npm run e2e` | Testes Playwright, com a API simulada via `page.route()` |
| `npm run e2e:ui` | Playwright em modo interativo |
| `npm run e2e:report` | Abre o último relatório HTML |
| `npm run screenshots` | Gera as capturas em `visual-screenshots/` |
| `npm run icons` | Regenera os ícones do PWA |

Na primeira vez, instale o navegador do Playwright: `npx playwright install --with-deps chromium`.

## Docker

O `Dockerfile` da raiz compila o app e serve o resultado com nginx, com fallback para `index.html` para as rotas do React Router. `VITE_API_BASE_URL` é argumento de build:

```bash
docker build --build-arg VITE_API_BASE_URL=http://localhost:8080 -t guessme-frontend .
docker run --rm -p 4173:80 guessme-frontend      # http://localhost:4173
```

## Deploy estático

`guessme/vercel.json` reescreve as rotas para o SPA. Na Vercel, use `guessme` como Root Directory e defina `VITE_API_BASE_URL` com a URL pública da API. O backend precisa liberar a origem do frontend em `CORS_ALLOWED_ORIGINS`.

## CI

`.github/workflows/ci.yml` roda em push e pull request para `main`: `npm ci`, lint, build, testes E2E do Playwright e o build da imagem Docker (sem publicar).

Mais detalhes (arquitetura, sistema visual, formato do JSON de exportação, checklist de QA) estão em [`guessme/README.md`](guessme/README.md).

## Licença

MIT. Veja [LICENSE](LICENSE).
