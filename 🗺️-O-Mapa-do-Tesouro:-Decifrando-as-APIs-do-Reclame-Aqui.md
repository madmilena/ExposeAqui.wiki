# 🗺️ O Mapa do Tesouro: Decifrando as APIs do Reclame Aqui

Uma das partes mais críticas da nossa investigação foi a engenharia reversa para mapear como o site do Reclame Aqui obtém os seus próprios dados. Descobrimos que ele utiliza uma arquitetura de microsserviços sofisticada, onde diferentes APIs são responsáveis por entregar diferentes pedaços de informação.

### O Fluxo de Dados Desvendado

O processo de coleta de dados segue uma cascata de eventos em duas fases principais:

#### Fase 1: A Busca Inicial (A Porta de Entrada)

Tudo começa na barra de busca da página principal.

* **Ação do Utilizador:** Digitar um termo (CNPJ ou nome).
* **API Acionada:** `GET https://iosearch.reclameaqui.com.br/raichu-io-site-search-v1/companies/modern-search/{termo_de_busca}`
* **Função:** Esta API retorna uma lista de empresas. A nossa aplicação extrai o **`id`** e o **`shortname`** do primeiro resultado, que são as "chaves" para todas as APIs seguintes.

#### Fase 2: O Carregamento da Página de Perfil (A Cascata de Dados)

Ao navegar para a página de perfil da empresa, o site dispara várias chamadas em paralelo. A nossa aplicação "escuta" e captura as seguintes APIs:

1.  **A API de "Problemas Principais" (Histórico Geral)**
    * **Endpoint:** `GET /raichu-io-site-search-v1/query/companyMainProblems/{id}`
    * **O Que Retorna:** As listas de categorias, produtos e problemas mais recorrentes de **todo o histórico** da empresa.

2.  **A API de "Problemas Recentes" (Termómetro Atual)**
    * **Endpoint:** `GET /raichu-io-site-search-v1/query/companyPerformanceProblems6Months/{id}`
    * **O Que Retorna:** Uma lista focada nos problemas mais comuns dos **últimos 6 meses**.

3.  **A API de "Evolução dos Índices" (A Linha do Tempo)**
    * **Endpoint:** `GET /raichu-io-site-v1/company/indexevolution/{id}`
    * **O Que Retorna:** Um array de "snapshots" mensais dos **últimos 12 meses**, detalhando reclamações, resoluções, avaliações, etc.

4.  **A API de "Perfil Completo" (O Dossiê Premium)**
    * **Endpoint:** `GET /raichu-io-site-v1/company/shortname/{shortname}`
    * **O Que Retorna:** Um JSON massivo com todos os dados da empresa (cadastrais, operacionais, etc.) e, crucialmente, os **painéis de reputação (`panels`) já calculados**.

### A Lógica Adaptativa: Verificadas vs. Não Verificadas

A nossa maior descoberta foi que o site se comporta de maneira diferente dependendo do tipo de empresa:

* **Empresas Verificadas (com Perfil):** O site chama **todas as 4 APIs** da Fase 2. A "fonte da verdade" para os números de reputação é a **API de Perfil Completo**. O nosso `DossieGenerator` deteta esta API e usa-a como fonte primária, garantindo que os nossos dados batam perfeitamente com os do site.

* **Empresas Não Verificadas (sem Perfil):** O site **NÃO chama** a API de Perfil Completo. Em vez disso, ele monta o painel de reputação usando os dados do **snapshot mais recente** da API `indexEvolution`. O nosso `DossieGenerator` deteta a ausência da API de perfil e entra em modo "fallback", aplicando esta mesma lógica para construir um dossiê preciso.

Esta lógica adaptativa é o que torna a nossa aplicação robusta e capaz de gerar um dossiê consistente para qualquer empresa na plataforma.