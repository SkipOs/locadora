# Locadora do Skip0s

Prova de conceito (estudo) de um agregador e buscador client-side de metadados de filmes e séries em **um único arquivo HTML**, sem frameworks, sem etapa de build e sem dependências externas. O projeto demonstra como orquestrar consultas em grafos de conhecimento abertos (Wikidata), validar disponibilidade de endpoints externos via parsing estático e montar URLs de players de forma modular.

> **Aviso:** Este é um projeto estritamente educacional e de pesquisa técnica. Leia os [Termos de Uso e Isenção de Responsabilidade](#termos-de-uso-e-isenção-de-responsabilidade) antes de utilizar, modificar ou distribuir este código.

---

## Objetivo X Arquitetura

O objetivo do projeto é resolver um problema clássico de arquitetura frontend pura (*zero-backend*): **como localizar, classificar e validar a disponibilidade de entidades audiovisuais sem depender de um servidor intermediário ou banco de dados próprio**, mantendo a segurança da aplicação contra vetores comuns na web.

### Como o objetivo foi atingido

1. **Descoberta Agnóstica de Idioma (Wikidata API):**
   * Combina chamadas paralelas em `wbsearchentities` (idiomas prioritários: `pt-br`, `pt`, `en`) com busca full-text (`list=search`) filtrada pela declaração `haswbstatement` para identificadores externos (IMDb `P345`, TMDB Filme `P4947` e TMDB Série `P4983`).
   * Elimina duplicatas por `QID` e realiza leitura em lote (`wbgetentities`), respeitando o teto de 50 entidades por requisição.
2. **Classificação Semântica e Fallback SPARQL:**
   * Identifica rapidamente filmes (`Q11424`) e séries (`Q5398426`) pela propriedade `P31` (*instance of*) ou pelo tipo de ID TMDB.
   * Quando a classificação direta é ambígua (ex.: animes ou minisséries), aciona uma consulta **SPARQL** percorrendo a árvore de subclasses (`wdt:P31/wdt:P279*`) com sanitização estrita de entrada (`/^Q\d+$/`).
3. **Arquitetura Modular de Provedores (`PROVIDERS`):**
   * Desacopla a lógica de busca da montagem de URLs. Cada provedor declara suas próprias regras de roteamento, opções dinâmicas (servidores espelho, tipo de ID, separadores de temporada/episódio) e suporta expansão por produto cartesiano.
4. **Inspeção Passiva de Endpoints e Exibição Progressiva:**
   * Utiliza um pool de concorrência controlada (`mapLimit`) para verificar o HTML bruto dos embeds suportados, extraindo variáveis de estado (`sources`, `title`, `year`, `mainPoster`) sem executar scripts de terceiros.
   * Os cards são renderizados na tela progressivamente conforme são validados, mantendo a ordenação por relevância (`rank`).
5. **Cache em Duas Camadas (`localStorage`):**
   * Separa a validade dos dados estruturais de pesquisa (7 dias) da validade dos metadados dinâmicos de embed (24 horas), com rotina automática de limpeza (`cachePrune`) em caso de estouro de cota.


## Aspectos de Cibersegurança Aplicados

Embora seja uma aplicação cliente leve, o código implementa práticas defensivas importantes para ambientes web que interagem com múltiplas fontes não confiáveis:

* **Prevenção contra XSS (Cross-Site Scripting):** Toda a construção da árvore DOM é feita via helper declarativo (`h()`) utilizando `document.createElement`, `textContent` e `setAttribute`. O uso de `innerHTML` é completamente evitado, neutralizando injeções de HTML malicioso provenientes de metadados externos.
* **Análise Estática Sem Execução (Zero-Execution Parsing):** A leitura dos embeds externos é feita via `fetch` seguido de regex ancoradas, `JSON.parse` e `DOMParser` (`text/html`). O JavaScript retornado pelo servidor de terceiros **nunca é avaliado** (`eval`) nem injetado no contexto principal da página durante a verificação.
* **Sanitização de Queries SPARQL e Schemas de URL:** Antes de interpolar identificadores em consultas SPARQL, o código valida rigorosamente o padrão `/^Q\d+$/` (prevenindo *SPARQL Injection*). URLs de pôsteres extraídas de terceiros são validadas para aceitar apenas o protocolo `https://` (`/^https:\/\//i`), bloqueando esquemas perigosos como `javascript:` ou `data:`.
* **Isolamento de Contexto e Controle de Tabnabbing:** Links externos são abertos com `rel="noopener noreferrer"` para impedir acesso ao objeto `window.opener`. O iframe de reprodução possui política de permissões explícita (`allow="autoplay; fullscreen; encrypted-media; picture-in-picture"`).
* **Resiliência e Controle de Recursos (Anti-DoS Client-Side):** Implementa `AbortController` para cancelar requisições obsoletas a cada nova digitação (*race condition mitigation*), timeouts rígidos por requisição (`CONFIG.timeoutMs`) e semáforo de concorrência (`CONFIG.concurrency = 4`) para evitar exaustão de sockets no navegador.

## Como Usar

Não há necessidade de servidor web, Node.js ou instalação de pacotes:

1. Baixe o arquivo `locadora.html` deste repositório.
2. Abra o arquivo diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).
3. Digite o nome do filme ou série no campo de busca (a pesquisa inicia automaticamente após 400 ms) e clique sobre um card validado para abrir o player.

> **Nota sobre CORS:** Para que a etapa de verificação de fontes (`fetchEmbedMeta`) leia o HTML de domínios externos diretamente pelo navegador, o ambiente precisa permitir requisições *cross-origin* (ou utilizar uma extensão/proxy local de desenvolvimento). Caso contrário, os itens não verificados são ocultados por segurança.

## Configuração

Os parâmetros operacionais ficam centralizados no objeto `CONFIG` e no array `PROVIDERS` dentro de `locadora.html`:

| Parâmetro (`CONFIG`) | Padrão | Descrição |
| :--- | :--- | :--- |
| `cacheTTL` | `7 dias` | Tempo de retenção dos resultados de pesquisa no `localStorage`. |
| `embedTTL` | `24 horas` | Tempo de retenção dos metadados extraídos dos embeds. |
| `timeoutMs` | `10000` | Tempo limite (ms) para requisições de rede e detecção de falha no player. |
| `debounceMs` | `400` | Atraso (ms) após o usuário parar de digitar antes de disparar a busca. |
| `maxCandidates` | `40` | Número máximo de entidades do Wikidata avaliadas por pesquisa. |
| `concurrency` | `4` | Limite de verificações simultâneas de embeds em paralelo. |
| `probeAttempts` | `2` | Quantidade de servidores espelho testados antes de descartar um item. |

---

## Escopo de Issues e Melhorias Técnicas

Ao abrir uma **Issue** ou **Pull Request**, mantenha o foco exclusivamente na **engenharia do motor de busca, parsing e resiliência da aplicação**.

**O que é bem-vindo nas Issues:**
* **Otimização de Consultas:** Melhorias nas queries do Wikidata (`wbsearchentities`, `list=search` ou SPARQL) para reduzir falsos positivos, melhorar o ranqueamento por relevância ou lidar com títulos homônimos.
* **Estratégias de Parsing e Detecção:** Novos padrões de extração estática de metadados, tratamento de respostas HTTP inesperadas ou detecção inteligente de disponibilidade de player sem depender apenas do evento `load` do iframe.
* **Performance e Cache:** Melhorias no gerenciamento de memória, compressão de dados no `localStorage` ou ajustes no controle de concorrência (`mapLimit`).
* **Novos Provedores Modulares:** Sugestões de estruturação para a interface `PROVIDERS` (ex.: suporte a legendas externas, seleção automática de qualidade ou fallback dinâmico).

**Fora de escopo (serão fechadas):**
* Solicitações de adição, remoção ou correção de filmes, séries ou episódios específicos (o catálogo é indexado dinamicamente a partir de bases públicas).
* Relatos de links de terceiros fora do ar ou problemas de reprodução internos aos servidores externos.

## Licença e Termos de Uso

Este software é distribuído sob a **Licença MIT**. Consulte o arquivo [LICENSE](LICENSE) para o texto integral.

### Termos de Uso e Isenção de Responsabilidade

De acordo com os termos da Licença MIT aplicável a este repositório:

1. **Permissões Concedidas:** É concedida permissão gratuita a qualquer pessoa que obtenha uma cópia deste software para usar, copiar, modificar, mesclar, publicar, distribuir, sublicenciar e/ou vender cópias do software, desde que o aviso de direitos autorais (`Copyright (c) 2026 Skip0s`) e o aviso de permissão sejam mantidos em todas as cópias ou partes substanciais do código.
2. **Natureza da Ferramenta:** Este projeto consiste exclusivamente em um código-fonte cliente que consulta metadados públicos (Wikidata) e formata endereços URL com base em regras configuráveis. **Nenhum arquivo de mídia, vídeo ou fluxo protegido por direitos autorais é hospedado, armazenado ou transmitido por este repositório.**
3. **Serviços de Terceiros:** Os domínios configurados como exemplo no código pertencem a terceiros independentes. O autor não mantém vínculo, controle ou ingerência sobre tais serviços, nem endossa o conteúdo por eles disponibilizado.
4. **Responsabilidade Integral do Usuário:** O usuário que executa, hospeda ou modifica este código é o único responsável por configurar fontes legítimas e por assegurar que sua utilização esteja em conformidade com as leis locais e direitos autorais vigentes em sua jurisdição.
5. **Isenção de Garantias (As-Is):** CONFORME PREVISTO NA LICENÇA MIT, O SOFTWARE É FORNECIDO "COMO ESTÁ", SEM GARANTIA DE QUALQUER TIPO, EXPRESSA OU IMPLÍCITA, INCLUINDO, MAS NÃO SE LIMITANDO ÀS GARANTIAS DE COMERCIALIZAÇÃO, ADEQUAÇÃO A UM FIM ESPECÍFICO E NÃO VIOLAÇÃO. EM NENHUMA CIRCUNSTÂNCIA O AUTOR OU TITULARES DOS DIREITOS AUTORAIS SERÃO RESPONSÁVEIS POR QUALQUER REIVINDICAÇÃO, DANOS OU OUTRA RESPONSABILIDADE DECORRENTE DO USO OU DA INCAPACIDADE DE USO DO SOFTWARE.
