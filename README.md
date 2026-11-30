# 🌤️ Weather Bot

Bot de previsão do tempo para **cidades do Brasil**, feito com **Java + Spring Boot**. Consulta a [Open-Meteo](https://open-meteo.com/) (gratuita, sem chave de API) e responde por uma **interface de chat web** ou por **API REST**.

## 🚀 Como rodar

### Pré-requisitos

- **Java 17+** (`java -version`)
- Internet (a aplicação consulta a Open-Meteo)
- *Opcional:* Docker, para rodar em container

### Opção 1: com Maven (recomendado para desenvolver)

```bash
./mvnw spring-boot:run
```

No Windows (CMD/PowerShell):

```bat
mvnw.cmd spring-boot:run
```

Depois abra **http://localhost:8080/** para usar o chat.

> Se a porta 8080 já estiver em uso, rode em outra:
> `./mvnw spring-boot:run "-Dspring-boot.run.arguments=--server.port=8081"`

### Opção 2: com Docker

```bash
docker compose up --build
```

Acesse **http://localhost:8080/**. Para parar: `docker compose down`.

### Rodar os testes

```bash
./mvnw clean test
```

### Endereços úteis

| O quê | URL |
|---|---|
| Chat (interface web) | http://localhost:8080/ |
| Swagger UI (documentação interativa) | http://localhost:8080/swagger-ui.html |
| Especificação OpenAPI (JSON) | http://localhost:8080/v3/api-docs |
| Health check | http://localhost:8080/actuator/health |

---

## ✨ Funcionalidades

- 🌡️ Temperatura atual, sensação térmica, umidade, vento e probabilidade de chuva
- 🌅 Horário do nascer e do pôr do sol (no fuso da cidade consultada)
- 📅 Previsão de 7 dias com máxima e mínima
- 🇧🇷 **Somente cidades do Brasil**: o geocoding é filtrado por país (`countryCode=BR`) e qualquer resultado estrangeiro é descartado
- 📍 **Desambiguação de cidades homônimas**: "Santa Cruz" mostra botões com as opções (cidade e estado)
- 🔎 Refinamento por estado: `Santa Cruz, Rio Grande do Norte`, **`Campinas, SP`** (nome ou sigla do estado)
- 💬 Interface de chat com cartão de previsão, tema claro/escuro e layout para celular
- 🛡️ Mensagens de erro amigáveis quando a cidade não existe ou a API externa está fora do ar

## 🔌 API

### `GET /api/weather?city={cidade}`

Retorna o clima atual e a previsão de 7 dias em JSON. Usa o primeiro resultado do geocoding (apenas cidades do Brasil); para cidades homônimas, prefira o chat.

```bash
curl "http://localhost:8080/api/weather?city=Recife"
```

| Status | Quando |
|---|---|
| `200` | Clima encontrado |
| `400` | Parâmetro ausente ou inválido (2 a 100 caracteres) |
| `404` | Cidade não encontrada no Brasil |
| `503` | Open-Meteo indisponível |

### `GET /api/chat/welcome`

Mensagem de boas-vindas do bot.

### `POST /api/chat`

Recebe uma mensagem e devolve a resposta do bot. Cada chamada é independente (sem sessão).

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"Campinas, SP"}'
```

O campo `type` da resposta indica o que o bot fez:

| `type` | Significado | Campos preenchidos |
|---|---|---|
| `WELCOME` | Saudação ou mensagem vazia | `message` |
| `WEATHER` | Previsão encontrada | `message` (texto formatado) e `weather` (dados estruturados) |
| `DISAMBIGUATION` | Várias cidades com o mesmo nome | `message` e `options` (`label` e `query` de cada opção) |
| `NOT_FOUND` | Cidade não encontrada | `message` |

Regras do chat:
- A mensagem tem no máximo **150 caracteres** (acima disso: `400`).
- Saudações ("oi", "bom dia", "Oi, tudo bem?") retornam as boas-vindas.
- Se uma cidade tem pelo menos 5x a população da segunda maior com o mesmo nome (ex.: Recife, São Paulo), o bot responde direto, sem perguntar.

Erros seguem sempre o mesmo formato:

```json
{
  "status": 404,
  "error": "Not Found",
  "message": "Cidade não encontrada no Brasil: xyzabc123",
  "path": "/api/weather",
  "timestamp": "2026-11-30T18:00:00.000-03:00"
}
```

---

## 🏗️ Arquitetura

```
controller → service → client → Open-Meteo
                ↓
        mapper / formatter / dto
```

```
com.seunome.weatherbot
├── client        GeocodingClient, ForecastClient, ResilientExecutor
├── config        RestClient, cache, resiliência, OpenAPI, propriedades
├── controller    WeatherController, ChatController
├── dto           records da API externa e das respostas
├── exception     exceções e GlobalExceptionHandler
├── formatter     WeatherMessageFormatter (texto com emojis)
├── mapper        WmoCodeMapper (código do tempo → descrição/emoji), BrazilianStates
└── service       WeatherService, ChatService
```

O front-end (HTML, CSS e JavaScript puro, sem build) fica em `src/main/resources/static/` e é servido pelo próprio Spring Boot.

### Decisões técnicas

- **`RestClient`** do Spring com timeouts de conexão (3s) e leitura (5s).
- **Cache (Caffeine):** geocoding por 24h e previsão por 10 min, nos clients. Resultados vazios e exceções não são guardados.
- **Resiliência (Resilience4j, sem starter):** retry (3 tentativas) por fora do circuit breaker (abre com 50% de falhas, 30s de espera). Só falhas transitórias (timeout e 5xx) contam. Cada API tem seu próprio circuito.
- **Tratamento global de erros** com `@RestControllerAdvice`: o usuário nunca vê stack trace.
- **DTOs imutáveis** (`record`), separando o formato da Open-Meteo do formato da própria API.
- **Fuso horário:** `timezone=auto` faz a Open-Meteo devolver datas e horários no fuso da cidade.

## ⚙️ Configuração

Em `src/main/resources/application.yml`:

```yaml
weatherbot:
  open-meteo:
    geocoding-url: https://geocoding-api.open-meteo.com
    forecast-url: https://api.open-meteo.com
    connect-timeout: 3s
    read-timeout: 5s
  cache:
    geocoding-ttl: 24h
    forecast-ttl: 10m
```

## 🧪 Testes

- **Unitários** (JUnit 5 + Mockito): `WmoCodeMapper`, `BrazilianStates`, `WeatherMessageFormatter`, regras do `ChatService`, validação do `ChatRequest`, retry e circuit breaker.
- **Integração** (WireMock): simulam a Open-Meteo e cobrem sucesso, cidades homônimas, cidade inexistente e API fora do ar (com confirmação das 3 tentativas), sem depender da internet.
- Teste de inicialização do contexto Spring.

## 🛠️ Stack

Java 17 · Spring Boot 4.1 · Maven · Caffeine · Resilience4j · springdoc-openapi · JUnit 5 · Mockito · WireMock · Docker

## 🗺️ Próximos passos

- Rate limiting, caso a API seja publicada na internet
- Resolver cidades por `id` na desambiguação (hoje o botão reenvia "cidade, estado")
- Resolução de cidades unificada entre `/api/weather` e `/api/chat`
- Alternar °C/°F e histórico de cidades recentes
- Integração com Telegram/WhatsApp reaproveitando o `ChatService`

## 📄 Licença

Defina a licença do projeto (por exemplo, MIT) antes de publicar.

---

Dados meteorológicos por [Open-Meteo](https://open-meteo.com/).
