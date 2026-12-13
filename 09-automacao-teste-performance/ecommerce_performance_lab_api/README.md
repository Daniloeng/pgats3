# Teste de performance com K6: API de eCommerce

Projeto de teste de performance da [E-commerce Performance Lab API](../README.md).

**SLO:** latência de até **400 ms** (avaliada no percentil 95). Como critério complementar, foi adotado limite de erros **menor que 1%**.

## Como executar

Pré-requisitos: Node.js 18 ou superior e [K6](https://grafana.com/docs/k6/latest/set-up/install-k6/) (testado com a versão 2.4.0).

**1. Suba a API** (na raiz do repositório):

```bash
npm install
npm start
```

**2. Em outro terminal, execute o teste:**

```bash
cd k6
k6 run main.js
```

**Com relatório HTML** (gerado em `k6/reports/relatorio.html`):

```bash
# Linux, macOS ou Git Bash
K6_WEB_DASHBOARD=true K6_WEB_DASHBOARD_PERIOD=2s K6_WEB_DASHBOARD_EXPORT=reports/relatorio.html k6 run main.js
```

```powershell
# Windows PowerShell
$env:K6_WEB_DASHBOARD="true"; $env:K6_WEB_DASHBOARD_PERIOD="2s"; $env:K6_WEB_DASHBOARD_EXPORT="reports/relatorio.html"; k6 run main.js
```

A execução leva cerca de 2 minutos.

> **O teste termina reprovado (código de saída 99), e isso é esperado:** a API tem endpoints com lentidão e erros acima do SLO. Veja [Resultados](#resultados-e-endpoints-problemáticos-bônus).

> A API guarda os dados em memória. Para comparar execuções nas mesmas condições, reinicie a API antes de cada uma.

## Estrutura do projeto

```
k6/
├── main.js               # ponto de entrada e função setup
├── config/
│   ├── env.js            # variáveis de ambiente
│   └── options.js        # cenários, stages e thresholds
├── data/
│   └── buscas.json       # massa de dados externa
├── requests/             # uma função por chamada da API
│   ├── auth.js  cart.js  orders.js  products.js  status.js
├── scenarios/
│   ├── jornadaCompra.js  # jornada do cliente (modelo fechado)
│   └── cargaCatalogo.js  # carga por throughput (modelo aberto)
├── utils/
│   ├── dataGenerator.js  # dados únicos
│   ├── massa.js          # SharedArray
│   ├── metrics.js        # métricas customizadas
│   └── http.js           # URL base, cabeçalhos e tags
└── reports/              # relatório HTML (não versionado)
```

## Cenários

| Cenário | Modelo | Quando | Carga | O que faz |
|---|---|---|---|---|
| `jornada_compra` | Fechado | 0 a 60 s | 0 → 20 VUs → 0 | cadastro, login, listagem, busca, detalhe, carrinho, pedido, consulta e lista de pedidos |
| `carga_catalogo` | Aberto | 60 a 120 s | 10 → 20 → 50 → 80 → 130 → 0 req/s | alterna entre `GET /products`, `GET /search/products` e `GET /orders` |

Os cenários rodam um depois do outro porque a API degrada conforme o **total** de requisições por segundo. Em paralelo, não daria para saber qual carga causou o problema.

## Onde cada conceito foi aplicado

| # | Conceito | Arquivo | Como foi aplicado |
|---|---|---|---|
| 1 | **Rampup e Rampdown (stages)** | [`config/options.js`](config/options.js) | Em `jornada_compra`, `stages` sobe até 20 VUs em 15 s (rampup), mantém por 30 s e desce a 0 em 10 s (rampdown). `carga_catalogo` usa `stages` em degraus de throughput. |
| 2 | **Think Time (sleep)** | [`scenarios/jornadaCompra.js`](scenarios/jornadaCompra.js) | A função `pensar()` aplica `sleep` aleatório de 0,5 a 1,5 s entre as ações do usuário. O modelo aberto não usa `sleep`, pois quem controla o ritmo é a taxa de chegada. |
| 3 | **Checks** | [`scenarios/jornadaCompra.js`](scenarios/jornadaCompra.js), [`scenarios/cargaCatalogo.js`](scenarios/cargaCatalogo.js) | `check` valida o status das respostas e o conteúdo (token presente, busca com resultados, mesmo ID de pedido). |
| 4 | **Thresholds** | [`config/options.js`](config/options.js) | `p(95)<=400` (SLO) e `rate<0.01` (erros), no geral (`http_req_duration`, `http_req_failed`) e nas métricas de cada endpoint monitorado. |
| 5 | **Geração dinâmica de dados** | [`utils/dataGenerator.js`](utils/dataGenerator.js) | `gerarUsuario()` cria um e-mail único (data/hora, VU, iteração e trecho aleatório) para cada cadastro, já que a API rejeita e-mail repetido. |
| 6 | **Reaproveitamento de dados de outra request** | [`scenarios/jornadaCompra.js`](scenarios/jornadaCompra.js), [`main.js`](main.js) | O **token** do `POST /auth/login` autentica carrinho e pedidos; o **ID do produto** vem da busca; o **ID do pedido** criado é usado em `GET /orders/:id`. O token do `setup` é usado no modelo aberto. |
| 7 | **Variáveis de ambiente** | [`config/env.js`](config/env.js) | `__ENV` lê `BASE_URL`, `USER_PASSWORD`, `VUS` e `PEAK_RATE`, todas com valor padrão. |
| 8 | **Shared Array (Data Driven Test)** | [`utils/massa.js`](utils/massa.js), [`data/buscas.json`](data/buscas.json) | `SharedArray` carrega o JSON uma única vez para todos os VUs. Cada iteração usa uma linha (termo, categoria e quantidade). |
| 9 | **Função setup** | [`main.js`](main.js) | `setup()` roda uma vez antes dos cenários: verifica se a API está no ar, cadastra um usuário, faz login e devolve o token. |
| 10 | **Métricas customizadas** | [`utils/metrics.js`](utils/metrics.js) | `Trend` (`duracao_*`) e `Rate` (`erros_*`) por endpoint, e `Counter` (`pedidos_criados`). |
| 11 | **Modelo fechado** | [`config/options.js`](config/options.js) | Cenário `jornada_compra`, executor `ramping-vus`: a carga é definida pela quantidade de usuários virtuais. |
| 12 | **Modelo aberto** | [`config/options.js`](config/options.js) | Cenário `carga_catalogo`, executor `ramping-arrival-rate`: a carga é definida pela taxa de chegada, independentemente do tempo de resposta. |
| 13 | **Modularização** | todo o projeto | Configuração, requisições, cenários, utilitários e dados em pastas separadas, ligados por `import` e `export`. |

## Variáveis de ambiente

| Variável | Padrão | Descrição |
|---|---|---|
| `BASE_URL` | `http://localhost:3000` | endereço da API |
| `USER_PASSWORD` | `Senha@123` | senha dos usuários criados pelo teste |
| `VUS` | `20` | usuários virtuais no modelo fechado |
| `PEAK_RATE` | `130` | pico de requisições por segundo no modelo aberto |

Exemplo:

```bash
k6 run -e BASE_URL=http://localhost:3000 -e VUS=10 -e PEAK_RATE=60 main.js
```

## Resultados e endpoints problemáticos (bônus)

Resultados de uma execução local com os valores padrão. Os números variam um pouco entre execuções e máquinas.

| Endpoint | p95 | Erros | Atende ao SLO? | Problema |
|---|---|---|---|---|
| `GET /products` | 2,5 s | 0% | ❌ | lentidão |
| `GET /search/products` | 2 s | 0% | ❌ | lentidão |
| `GET /orders` | 52 ms | 43,14% | ❌ | erros 503 |
| `POST /orders` | 57 ms | 84,54% | ❌ | erros 503 |

Geral: p95 de 2,5 s e 14,52% de requisições com falha.

**Quatro endpoints com problema foram encontrados.** Para ver a partir de que carga cada um degrada, as requisições da mesma execução foram agrupadas pela quantidade total de requisições no último segundo (saída `--out json`):

| Total de req/s | `GET /products` (mediana) | `GET /search/products` (mediana) | `GET /orders` (erros) | `POST /orders` (erros) |
|---|---|---|---|---|
| até 10 | 52 ms | 52 ms | 0% | 0% (só 3 amostras) |
| 11 a 30 | 51 ms | 51 ms | 0% | 86,9% |
| 31 a 60 | 201 ms | 51 ms | 14,7% | sem amostras |
| 61 a 100 | 801 ms | 2001 ms | 32,1% | sem amostras |
| acima de 100 | 2501 ms | 2001 ms | 77,0% | sem amostras |

### Conclusões

1. **`GET /products`: degradação gradual de latência.** Passa de cerca de 50 ms para 200 ms, 800 ms e 2,5 s. Estoura o SLO acima de 60 req/s.
2. **`GET /search/products`: degradação abrupta de latência.** Acima de 60 req/s salta de cerca de 50 ms para 2 s.
3. **`GET /orders`: aumento gradual de erros.** Acima de 30 req/s começam os erros 503, que crescem com a carga.
4. **`POST /orders`: aumento abrupto de erros.** Acima de 10 req/s a grande maioria dos pedidos falha com 503.

Contraprova: com carga menor (`-e VUS=5 -e PEAK_RATE=60`), `POST /orders` ficou com 0% de erro, o que confirma que a falha depende da carga.

Os limites observados são compatíveis com as regras de simulação em [`src/utils/performance.js`](../src/utils/performance.js).

## GitHub Actions

O workflow [`.github/workflows/k6-performance.yml`](../../../.github/workflows/k6-performance.yml), na raiz do repositório, sobe a API, executa o teste e publica o relatório HTML. Roda a cada push em `09-automacao-teste-performance/` e também manualmente (aba **Actions** → **Teste de performance K6** → **Run workflow**).

A execução fica **vermelha** porque os thresholds reprovam. O relatório é publicado mesmo assim, no artefato `relatorio-k6`, ao final da página da execução.
