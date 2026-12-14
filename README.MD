# L.I.A. — Local Intelligent Assistant

Aplicação web de inteligência artificial com backend em Python e Flask integrada a um modelo de linguagem executado localmente.

<p align="center">
  <img src="assets/readme/icon.png" width="180" alt="L.I.A. Logo">
</p>


> **Observação:** Projeto acadêmico desenvolvido no contexto universitário; credenciais, arquivos de configuração locais e pesos dos modelos não devem ser versionados no repositório.

![Demonstração da L.I.A.](assets/readme/Gif.gif)

## Project Overview

A L.I.A. (Local Intelligent Assistant) é uma aplicação web desenvolvida com Python e Flask para gerenciar requisições, autenticação de usuários e comunicação com um modelo de linguagem local, mantendo o controle da infraestrutura e da execução do modelo.

A aplicação também conta com gerenciamento de sessões, interface de conversação, controle de requisições simultâneas ao modelo e acesso web disponível em `https://liassuamente.com.br`.

![Interface da L.I.A.](assets/readme/interface.jpg)

## Desafios

- Separar as responsabilidades entre interface web, backend Flask, autenticação de usuários e comunicação com o modelo local.
- Gerenciar sessões, fluxo de rotas e requisições simultâneas enviadas ao modelo sem comprometer a estabilidade.
- Manter dados sensíveis, configurações locais e pesos de modelos fora do controle de versão.

## Solução

A estrutura adota uma organização modular em Python e Flask, recebendo solicitações via `index.py` (com encaminhamento via Cloudflare Tunnel até o servidor), autenticando usuários e sessões e comunicando-se com uma API local compatível com OpenAI Chat Completions.

As dependências são instaladas em ambiente virtual Python (`requirements.txt`), com variáveis de ambiente para configurações sensíveis e execução sob licença MIT.

![Arquitetura e infraestrutura da L.I.A.](assets/readme/infra.jpg)

## Estrutura Técnica

[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/arthurdcramos/projeto-ia-local?utm_source=readme&utm_medium=badge)

```text
[AppRouter / index.py]
  + routeRequest(req)
  + dispatchResponse(res)

[AuthService]
  - passwordHasher: bcrypt
  + registerUser(data)
  + authenticateUser(credentials)
  + manageSession(sessionId)

[ChatOrchestrator]
  - concurrencyLimit: int
  - modelEndpointUrl: str
  + sendPrompt(prompt, sessionId)
  + streamReply(payload)

AppRouter --> AuthService : valida sessao e usuario
AppRouter --> ChatOrchestrator : envia mensagem e fila
ChatOrchestrator --> LocalModelApi : consulta modelo local
