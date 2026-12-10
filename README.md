# Lava-Jato Gestão

Sistema web (PWA) de controle financeiro para lava-jatos, feito para uso no celular.

```
GitHub Pages (frontend estático, sem segredos) ──► Firebase Authentication (e-mail, senha, "Esqueci minha senha")
      │ HTTPS + Bearer token
Cloudflare Worker (API: CORS → rate limit → autenticação → RBAC → validação → regra de negócio → auditoria)
      │
Cloudflare D1 (SQLite, dinheiro em centavos)
```

## Acessos

| Perfil | Onde entra | O que faz |
|---|---|---|
| Administrador do sistema | Login → "Entrar como administrador do sistema" | Autoriza, bloqueia e desbloqueia lava-jatos |
| Administrador do lava-jato | Login normal | Responsável pelos lançamentos; tudo do lava-jato |
| Operador | Login normal | Registra receitas e despesas, vê o dashboard |

**O que o operador vê:** só o necessário para lançar. Início com "Seus lançamentos de hoje" (apenas o que ele mesmo lançou, sem totais, saldo, margem nem lançamentos de outras pessoas), Lançar, Produtos e estoque (sem custos), Serviços (sem custos), Clientes e mensagens. Painel, Caixa, Análise, listas de lançamentos, relatórios, categorias, usuários, configurações e auditoria são só do administrador; a API recusa (403) mesmo se alguém tentar chamar direto, e o operador só abre o detalhe de um lançamento que ele mesmo fez hoje.

**Mensalidade e acesso (painel Financeiro do administrador do sistema):** o controle é manual, sem cobrança automática: você registra o pagamento recebido e o sistema cuida do vencimento e do acesso.
- Ao autorizar um cliente novo ele ganha **7 dias de teste**. Quem já usava ganhou 30 dias para combinar o plano.
- **Registrar pagamento** (1, 3, 6 ou 12 meses) renova a partir do vencimento atual, se ainda vale, ou de hoje, se já venceu. Só o **último** pagamento pode ser **estornado** (e só se o vencimento não foi ajustado depois).
- Situações: **em dia**, **vencendo** (5 dias ou menos), **em atraso** (até 3 dias de tolerância, ainda usa), **vencida** (sem acesso), **teste**, **cancelada** e **isenta** (cortesia, nunca vence).
- **Acesso cortado** na própria API (login e sessões abertas respondem 403 `SUBSCRIPTION_EXPIRED`) 3 dias depois do vencimento; pagar libera na hora. A assinatura **cancelada** vale até a data já paga (e dá para bloquear na hora).
- Botão **Cobrar** abre o WhatsApp com a mensagem de cobrança pronta (você confere e envia). O administrador do lava-jato vê um aviso no Início quando a mensalidade está para vencer, atrasada ou cancelada; o operador não vê nada disso.
- Tudo fica na auditoria do sistema e nunca aparece para os lava-jatos.

**Regra de perfis:** o administrador do lava-jato é sempre quem pediu o acesso; ninguém é promovido a administrador (nem rebaixado). Ele só cadastra **operadores**, no máximo **2 ativos** por lava-jato (desativar um libera a vaga; reativar também respeita o limite). A API aplica a regra, inclusive com cadastros simultâneos.

Um novo lava-jato usa **"Solicitar acesso"** na tela de login, informando o próprio nome. A conta fica
**pendente** até o administrador do sistema autorizar. O nome do lava-jato aparece no topo do app.

## Etapas

- [x] **Etapa 1:** estrutura, design mobile, PWA, login, painel do administrador do sistema, dashboard visual
- [x] **Etapa 2:** D1, Worker, API, autenticação, sessões, RBAC, usuários e painel do administrador do sistema
- [x] **Etapa 3:** receitas, despesas, categorias, caixa e dashboard com dados reais
- [x] **Etapa 4:** produtos, estoque, custo médio, serviços e custo estimado por serviço
- [x] **Etapa 5:** relatórios (financeiro, categorias, serviços, formas de pagamento), gráficos e ponto de equilíbrio
- [x] **Etapa 6:** telas de auditoria, reforços de segurança, desempenho e testes de ponta a ponta
- [x] **Etapa 7:** tela Configurações, guia de publicação e checklist de teste no celular (a publicação em si depende da sua conta Cloudflare)

## Rodar localmente

```bash
npm run dev       # frontend em http://localhost:5173
npm test          # testes do frontend
npm run test:e2e  # ponta a ponta em tela de celular (sobe API e site sozinho, banco novo)

cd worker
npm install
cp .dev.vars.example .dev.vars
npx wrangler d1 migrations apply lava-jato-db --local
npm run dev     # API em http://127.0.0.1:8787
npm test        # testes da API (rodam no runtime real dos Workers, com D1 local)
```

Com o frontend aberto em `localhost`, ele usa automaticamente a API local (`http://127.0.0.1:8787`).

Para ter um acesso de administrador do sistema local:

```bash
cd worker
npm run create-system-admin
npx wrangler d1 execute lava-jato-db --local --file=.admin.sql && rm .admin.sql
```

## API (Cloudflare Worker)

| Método | Rota | Acesso |
|---|---|---|
| POST | `/api/auth/login` | público (recebe o token do Firebase; limite por IP) |
| POST | `/api/auth/logout` | lava-jato |
| GET / PUT | `/api/auth/me` | lava-jato (PUT: o próprio nome) |
| POST | `/api/auth/password` | lava-jato (confirma a troca feita no Firebase) |
| POST | `/api/access-requests` | público (limite por IP) |
| GET / POST | `/api/users` | ADMIN (só cadastra operador; a lista informa `limits`) |
| PUT | `/api/users/:id` | ADMIN (nome e ativo; o perfil não muda) |
| POST | `/api/users/:id/password` | ADMIN (audita e devolve o e-mail; o envio é do Firebase) |
| GET | `/api/dashboard?period=` | ADMIN |
| GET | `/api/my-day` | lava-jato (o que a própria pessoa lançou hoje) |
| GET | `/api/reports/financial` · `categories` · `services` · `break-even` | ADMIN |
| GET | `/api/audit?period=&group=&user_id=` | ADMIN (auditoria do lava-jato) |
| GET / PUT | `/api/settings` | ADMIN (nome e telefone do lava-jato) |
| GET | `/api/system/audit?period=` | administrador do sistema |
| GET | `/api/system/billing?state=&q=` | administrador do sistema (financeiro: situação de cada lava-jato, contagens, recebido no mês e previsto) |
| GET / POST | `/api/system/billing/:id/payments` | administrador do sistema (histórico; registrar pagamento) |
| PUT | `/api/system/billing/:id/plan` | administrador do sistema (valor da mensalidade, isenção, vencimento) |
| POST | `/api/system/billing/:id/cancel` · `reactivate` | administrador do sistema (cancelar e reativar a assinatura) |
| POST | `/api/system/payments/:id/reverse` | administrador do sistema (estornar o último pagamento) |
| GET | `/api/categories?kind=` | lava-jato (ADMIN vê inativas) |
| POST / PUT | `/api/categories` · `/:id` | ADMIN |
| GET | `/api/services` · `/:id` | lava-jato (custos e margens só ADMIN) |
| POST / PUT | `/api/services` · `/:id` | ADMIN |
| PUT | `/api/services/:id/costs` | ADMIN (substitui a composição de custo) |
| GET | `/api/products?low_stock=1` · `/:id` | lava-jato (custo só ADMIN) |
| POST / PUT | `/api/products` · `/:id` | ADMIN |
| POST | `/api/products/:id/movements` | compra e consumo: ADMIN e OPERADOR; ajuste: ADMIN |
| GET | `/api/revenues` · `/api/expenses` | ADMIN |
| POST | `/api/revenues` · `/api/expenses` | ADMIN e OPERADOR |
| GET | `/api/revenues/:id` · `/api/expenses/:id` | ADMIN (operador: só o próprio, de hoje) |
| PUT / DELETE | `/api/revenues/:id` · `/api/expenses/:id` | ADMIN (DELETE = cancelar) |
| GET / POST | `/api/customers` | lava-jato (clientes; busca `?q=`, paginação `?page=`) |
| PUT | `/api/customers/:id` | lava-jato (editar, desativar) |
| POST | `/api/customers/:id/contact` | lava-jato (registra que o WhatsApp foi aberto para o cliente) |
| GET | `/api/message-templates` | lava-jato (mensagens prontas) |
| POST / PUT | `/api/message-templates` · `/:id` | ADMIN (criar, editar, desativar) |
| GET / POST | `/api/recurring-expenses` | ADMIN (lista; cria despesa recorrente) |
| PUT | `/api/recurring-expenses/:id` | ADMIN (editar, pausar, retomar) |
| GET | `/api/recurring-expenses/upcoming?days=` | ADMIN (próximos vencimentos, alimenta o aviso do Início) |
| GET | `/api/cash?period=` · `/api/cash/entries` | ADMIN |
| POST | `/api/system/auth/login` · `/logout` | administrador do sistema |
| GET | `/api/system/tenants?status=` | administrador do sistema |
| PUT | `/api/system/tenants/:id` | administrador do sistema (corrigir nome e telefone do cliente) |
| POST | `/api/system/tenants/:id/approve` · `block` · `unblock` | administrador do sistema |

Respostas: `{ "success": true, "data": … }` ou `{ "success": false, "error": { "code", "message" } }`.
Períodos: `period=today|7d|month|last_month|year` ou `period=custom&start=AAAA-MM-DD&end=AAAA-MM-DD`.

**Regras financeiras**
- Faturamento = receitas ativas. Custos = despesas do tipo *custo variável*. Despesas = *fixas* + *outras*.
- Resultado = faturamento − custos − despesas. Margem = resultado ÷ faturamento.
- Serviços = receitas ligadas a um serviço. Ticket médio = faturamento ÷ número de receitas.
- Lançamentos não são apagados: cancelar guarda quem, quando e o motivo, e o valor sai dos totais.
- Datas de lançamento não podem ser futuras; "hoje" segue o fuso `TIMEZONE` (America/Sao_Paulo).

**Despesas recorrentes** (Mais → Despesas recorrentes, só administrador)
- Frequência diária, semanal (dia da semana) ou mensal (dia 1 a 31; 31 vale como último dia do mês).
- O sistema lança a despesa sozinho em cada vencimento: Cron diário (03:17 em Brasília) e ao abrir o app. Cada lançamento é uma despesa comum, que pode ser editada ou cancelada no Caixa; cancelar não faz o lançamento voltar.
- Nunca lança a mesma data duas vezes (nem com execuções simultâneas). Pausar não acumula: ao retomar, segue de hoje.
- O Início mostra um aviso com os vencimentos dos próximos 7 dias (destaque para hoje e amanhã); as diárias ficam fora do aviso.

**Clientes e WhatsApp** (Mais → Clientes e mensagens; administrador e operador)
- Cadastro de clientes com nome, telefone (com DDD), veículo, placa e observação; busca por nome, telefone, placa ou veículo; desativar esconde sem apagar.
- Mensagens prontas (por lava-jato; já vêm 6, como "Veículo pronto", "Agradecimento" e "Chave PIX"); só o administrador cria e edita. Campos: `{nome}`, `{veiculo}`, `{placa}`, `{lavajato}` e `{pix}`.
- **Chave PIX** (Mais → Configurações, só administrador): tipo (CPF, CNPJ, e-mail, telefone ou aleatória), chave e nome do recebedor. CPF e CNPJ têm os dígitos conferidos. A mensagem "Chave PIX" leva a chave (e o recebedor); sem chave cadastrada, o texto avisa e o envio é bloqueado. Trocar a chave pede confirmação e a auditoria guarda só o final dela (`••••4725`). O operador usa a chave nas mensagens, mas não a altera.
- **Excluir produto/insumo:** no detalhe do produto, o administrador toca em "Excluir". Sem nenhuma movimentação, ele é apagado; com histórico de estoque, é desativado (some das listas e do lançamento, mas o histórico e os custos continuam). Se estiver na composição de custo de um serviço, o app pede para tirá-lo de lá antes (`DELETE /api/products/:id`, só ADMIN).
- **Primeiros passos (tutorial):** no Início, o administrador vê um cartão com os principais pontos a preencher (serviços e preços, chave PIX, clientes, primeira receita; opcionais: despesas fixas, agendamento online, operador e instalar o app), com barra de progresso e check que se marca sozinho pelos dados (`GET /api/onboarding`, só ADMIN). Pode ser ocultado e reaberto em Mais → "Primeiros passos (tutorial)".
- **Importar contatos do celular:** em Clientes → "Importar contatos", o app lê um arquivo `.vcf` (Android, iPhone/iCloud, Google Contatos) ou `.csv`, ou, em Chrome no Android, escolhe direto da agenda. Mostra quantos contatos encontrou e importa em lotes de até 200 (`POST /api/customers/import`); telefones já cadastrados (com ou sem +55) e inválidos são ignorados, ninguém é alterado, e a auditoria guarda só as quantidades.
- **Cliente na receita:** ao lançar uma receita (administrador ou operador) dá para indicar o cliente que fez a limpeza: busca por nome, telefone ou placa, ou cadastro na hora. O nome aparece no lançamento, no caixa, no "Meu dia" e na busca do caixa. - **Placa na receita:** o lançamento de receita tem o campo "Placa do veículo" (opcional), com ou sem cliente cadastrado; ao escolher um cliente que tem placa cadastrada, ela já vem preenchida. A placa aparece no caixa, no detalhe e no "Meu dia", e a busca do caixa acha pela placa (aceita "abc-1234"). O administrador corrige pela edição do lançamento.
- **Agendamento online por link:** em Mais → Agenda → "Link de agendamento", o administrador liga o recurso, define horário de funcionamento por dia, duração de cada horário, carros ao mesmo tempo, antecedência mínima e quantos dias à frente se pode marcar, e envia o link (copiar ou WhatsApp). O cliente abre o link sem login, escolhe serviço, dia e horário livre e informa nome e WhatsApp; recebe um link próprio para consultar/cancelar. Por padrão o dono confirma cada pedido (há opção de confirmar sozinho). A vaga é reservada de forma atômica (ninguém passa da capacidade), com campo-isca anti-robô, limites por IP e por telefone (máx. 3 agendamentos em aberto) e código aleatório de 12 caracteres (dá para gerar outro). A agenda do dia (administrador e operador) permite confirmar, concluir, remarcar, cancelar, marcar "não veio", cadastrar manualmente e avisar o cliente pelo WhatsApp. API pública: `/api/public/booking/:code*` e `/api/public/appointments/:token*`; do lava-jato: `/api/booking/settings` (ADMIN) e `/api/appointments*`. Migração `0009`.
- O cadastro do cliente mostra o histórico (lavagens e última visita; o total gasto só o administrador vê). Receitas canceladas não contam.
- "WhatsApp" abre o `wa.me` com o texto preenchido; a pessoa confere e toca em enviar. Nenhuma mensagem passa pelo servidor nem é enviada sozinha.
- O telefone e as observações dos clientes ficam fora da auditoria; ela registra só o nome e a mensagem usada.
- Administradores criam categorias de despesa na hora do lançamento ("+ Nova categoria").

**Estoque e custos**
- Quantidades na menor unidade (ml, g, un); custo médio em micro-reais por unidade (R$ 17,00/L = 17.000 µR/ml).
- Compra recalcula o custo médio ponderado e pode lançar a despesa (custo variável) no caixa, ligada à movimentação.
- Consumo e ajuste usam o custo médio atual; o estoque nunca fica negativo (baixa condicional na transação).
- Custo do serviço = consumo de produtos × custo médio + valores rateados. É uma **estimativa**;
  a receita guarda o custo estimado do momento da venda.

**Ponto de equilíbrio**
- Ponto de equilíbrio = despesas fixas (fixas + outras) ÷ margem de contribuição.
- Margem de contribuição = (faturamento − custos variáveis) ÷ faturamento. Os custos variáveis são o
  **custo estimado dos serviços vendidos** (consumo, não a data da compra); sem composição de custo
  cadastrada, usa os custos variáveis lançados no caixa. A tela informa qual base foi usada.
- Cálculo em inteiros (BigInt): sem erro de arredondamento mesmo com valores altos.

**Gráficos**: Chart.js 4.5.1 (MIT) salvo em `frontend/js/vendor/`, carregado só na tela Análise.
Paleta validada para daltonismo e contraste nos temas claro e escuro; cada gráfico tem versão em tabela.

As permissões de cada rota ficam numa única tabela em `worker/src/index.js`.

### Primeiro deploy da API

```bash
cd worker
npx wrangler login
npx wrangler d1 create lava-jato-db          # copie o database_id para wrangler.toml
npx wrangler d1 migrations apply lava-jato-db --remote
npx wrangler secret put IP_HASH_SALT         # cole um texto aleatório longo
# antes do deploy: FIREBASE_PROJECT_ID em wrangler.toml (docs/PUBLICACAO.md, Parte 1B)
npm run deploy                               # anote a URL *.workers.dev

npm run create-system-admin                  # cria o SEU acesso (senha não aparece na tela)
npx wrangler d1 execute lava-jato-db --remote --file=.admin.sql && rm .admin.sql
```

Depois, em `frontend/js/config.js`, troque a URL de produção pela do Worker (+ `/api`).

## Publicação

**Guia completo, passo a passo, para quem não é programador: [docs/PUBLICACAO.md](docs/PUBLICACAO.md).**

### Publicação do frontend

1. No GitHub: **Settings → Pages → Source: GitHub Actions**.
2. Cada push na branch `main` roda os testes e publica a pasta `frontend/`.

## Segurança (resumo)

- Nenhum segredo no frontend nem no repositório (segredos via `wrangler secret`; `.dev.vars` ignorado).
- CSP rígida em todas as páginas (sem scripts inline, sem CDN); texto sempre inserido via `textContent`.
- Toda validação feita no cliente é repetida no Worker; a interface só esconde, quem bloqueia é a API.
- Dinheiro em centavos (inteiros) para evitar erros de ponto flutuante.
- O service worker nunca armazena respostas da API.
- Senhas dos lava-jatos ficam no **Firebase Authentication** (nunca passam pelo Worker nem pelo banco); o Worker só confere a assinatura do token (RS256, chaves públicas do Google, emissor, público e validade). O administrador do sistema usa senha local (PBKDF2-SHA256, 100 mil iterações). Do token de sessão, só o hash vai ao banco.
- Redefinição de senha: o próprio cliente usa "Esqueci minha senha" (e-mail do Firebase); sem códigos de recuperação e sem depender do administrador do sistema.
- Bloquear um lava-jato, desativar um usuário ou trocar senha derruba as sessões na hora.
- Cada lava-jato só enxerga os próprios dados: filtro por `tenant_id` em toda consulta e chaves
  estrangeiras compostas no banco.
- Auditoria de login, logout, falhas, lançamentos, cancelamentos, preços, estoque, usuários, permissões e
  autorizações, gravada na mesma transação da alteração, sem senhas e com IP guardado só como hash.
  Telas: **Mais → Auditoria** (administrador do lava-jato) e **Clientes → Auditoria** (administrador do sistema).
  Ações do administrador do sistema (autorizar, bloquear, desbloquear, editar cliente) aparecem só na auditoria do sistema, nunca para o lava-jato.
- Sessão: renovada com o uso (7 dias), mas com validade máxima de 30 dias (7 para o administrador do sistema).
- Limites: tentativas de senha limitadas pelo Firebase e 30 logins por IP a cada 15 min (5 por e-mail no login do administrador do sistema); 3 solicitações de acesso por IP por hora;
  120 gravações por minuto por usuário.
- Limpeza diária automática (Cron Trigger) de sessões vencidas e contadores antigos; lançamentos e auditoria nunca são apagados.
- O app se recusa a rodar dentro de um frame de outro site (proteção contra clickjacking).
- Dependências sem vulnerabilidades conhecidas (`npm audit`); o Worker publicado não tem dependências de execução.

## Testes

- **API** (`worker/test`): rodam no runtime real dos Workers com D1 local. Cobrem login, permissões,
  isolamento entre lava-jatos, receitas, despesas, saldo, margem, ponto de equilíbrio, estoque (inclusive
  concorrência), custos, relatórios, auditoria, valores negativos e gigantes, datas e IDs inválidos,
  SQL injection, XSS, CORS, limites e acesso direto à API. Também garantem que as consultas principais usam índices.
- **Ponta a ponta** (`tests/e2e`, com um Firebase falso que imita a API e assina tokens): fluxo completo em tela de 360px — solicitação de acesso, autorização,
  cadastros, lançamentos, caixa, cancelamento, análise, auditoria, restrições do operador e ausência de
  rolagem lateral em todas as telas.
- O GitHub Actions roda tudo a cada envio.
