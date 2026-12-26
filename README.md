# GuessMe

Jogo de investigação no navegador: uma IA escolhe em segredo um personagem e você descobre qual é fazendo perguntas de sim ou não, antes de gastar o limite de perguntas. O repositório tem as duas partes do projeto: a interface web (`frontend/`) e a API que conduz a partida e fala com o Gemini (`backend/`).

O visual é o "Casefile Noir", escrito em CSS próprio, sem framework de UI.

![Partida em andamento: perguntas com respostas SIM, NÃO e TALVEZ ao lado do Caderno de Evidências](docs/imagens/partida.png)

![Tela inicial do GuessMe, com o botão para abrir um caso e a ficha do caso](docs/imagens/inicio.png)

As imagens vêm das capturas de `npm run screenshots`, com a API simulada (a primeira foi recortada).

## O que o projeto faz

- Partida por categoria: Geral, Anime, Games, Filmes, Séries e Quadrinhos. As perguntas recebem respostas SIM, NÃO, TALVEZ ou desconhecido, e o jogador pode pedir dicas.
- Caderno de evidências: cada resposta vira confirmada, refutada ou inconclusiva, e as dicas entram como inteligência.
- Arquivo de casos em `/archive`, com busca, filtros por categoria, período e dicas, ordenação, replay da conversa e indicação de retenção.
- Portabilidade do arquivo: exportação de um caso em JSON ou SVG, exportação do arquivo completo e importação com validação, relatório de duplicados e de capacidade.
- Estatísticas em `/stats`, patente de agente e conquistas, calculadas a partir dos casos resolvidos.
- PWA instalável, com página offline e aviso de conexão.
- Os casos e as estatísticas ficam no `localStorage` do navegador. Não há login nem conta.
- A API mantém as partidas em memória, com limite de sessões, de perguntas e de dicas e intervalo mínimo entre pedidos. Reiniciar o processo encerra as partidas em andamento.

Rotas do app: `/`, `/game`, `/how-it-works`, `/stats` e `/archive`.

## Estrutura

```
frontend/             app React + Vite (package.json, src/, tests/, Dockerfile)
backend/              API Spring Boot (pom.xml, src/, Dockerfile)
docs/imagens/         capturas usadas neste README
docker-compose.yml    sobe os dois em contêineres
.github/workflows/    um workflow para cada lado
```

## Stack

- **Frontend:** React 19, TypeScript, Vite 7, React Router 7, `vite-plugin-pwa`, ESLint e Playwright; nginx na imagem Docker.
- **Backend:** Java 21, Spring Boot 3.5, Spring WebFlux (`WebClient`), Lombok, Maven (wrapper incluído) e a API do Google Gemini.

## Como rodar

Requisitos: Node.js com npm e JDK 21. Para jogar é preciso uma chave do Gemini; sem ela a API sobe e lista as categorias, mas perguntas e dicas respondem com erro.

Terminal 1, a API em `http://localhost:8080`:

```bash
cd backend
export GEMINI_API_KEY=...        # PowerShell: $env:GEMINI_API_KEY = "..."
./mvnw spring-boot:run           # Windows: .\mvnw.cmd spring-boot:run
```

Terminal 2, a interface em `http://localhost:5173`:

```bash
cd frontend
npm install
npm run dev
```

### Com Docker

```bash
export GEMINI_API_KEY=...        # ou um arquivo .env na raiz (ignorado pelo Git)
docker compose up --build
```

A interface fica em `http://localhost:4173` e a API em `http://localhost:8080`.

## Variáveis de ambiente

| Variável | Lado | Obrigatória | Padrão |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | backend | para perguntas e dicas | nenhum |
| `GEMINI_MODEL` | backend | não | `gemini-2.0-flash-lite` |
| `GOOGLE_API_KEY` | backend | não (imagem do personagem) | nenhum |
| `GOOGLE_SEARCH_CX` | backend | não (imagem do personagem) | nenhum |
| `PORT` ou `SERVER_PORT` | backend | não | `8080` |
| `CORS_ALLOWED_ORIGINS` | backend | não | `http://localhost:5173` (no compose, `http://localhost:4173`) |
| `VITE_API_BASE_URL` | frontend, em tempo de build | não | `http://localhost:8080` |

A URL da API é embutida no bundle pelo `npm run build`; há um exemplo em `frontend/.env.example`.

Em desenvolvimento, as chaves também podem ficar em `gemini.properties` e `google.properties` (há arquivos `.example` em `backend/src/main/resources/`). Esses arquivos são ignorados pelo Git, mas o build do Docker os copiaria para a imagem: para usar Docker, prefira as variáveis de ambiente.

## Testes

```bash
cd backend
./mvnw test                                    # sem chave e sem chamada externa

cd frontend
npx playwright install --with-deps chromium    # só na primeira vez
npm run lint
npm run build
npm run e2e                                    # Playwright, com a API simulada via page.route()
```

## CI

`.github/workflows/frontend.yml` e `.github/workflows/backend.yml` rodam em push e pull request para `main`, cada um só quando a sua pasta (ou o próprio workflow) muda. O do frontend faz `npm ci`, lint, build, testes E2E e o build da imagem Docker; o do backend roda `./mvnw test` e o build da imagem. Nenhuma imagem é publicada.

## Deploy

`frontend/vercel.json` reescreve as rotas para o SPA. Na Vercel, use `frontend` como Root Directory e defina `VITE_API_BASE_URL` com a URL pública da API. O backend precisa liberar essa origem em `CORS_ALLOWED_ORIGINS`. O passo a passo para publicar a API está em [`backend/README.md`](backend/README.md).

## Mais detalhes

- [`backend/README.md`](backend/README.md): endpoints, contrato de sessão e de `verdict`, limites do jogo e deploy.
- [`frontend/README.md`](frontend/README.md): arquitetura, sistema visual, formato do JSON de exportação e checklist de QA.

## Licença

MIT. Veja [LICENSE](LICENSE).
