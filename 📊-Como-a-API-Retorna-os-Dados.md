# 📊 Entendendo o Dossiê: Como a API Retorna os Dados

A API do **ExposedAqui** foi projetada para devolver um "Dossiê 360°" rico e estruturado sobre a empresa pesquisada. O formato da resposta é JSON, e a sua estrutura adapta-se de forma inteligente dependendo do tipo de empresa encontrada no Reclame Aqui.

O objetivo é sempre fornecer o máximo de informação possível, mas a profundidade dos dados pode variar, principalmente entre empresas "Verificadas" e "Não Verificadas".

---

### A Estrutura do Dossiê

O objeto JSON principal retornado pela API contém as seguintes seções:

* **`identificacao`**: Informações cadastrais básicas da empresa.
* **`operacional`**: Dados sobre o negócio, como setor de atuação e produtos.
* **`engajamentoPlataforma`**: Metadados que mostram como a empresa se relaciona com o Reclame Aqui.
* **`reputacaoPorPeriodo`**: Os painéis de reputação (nota, % de resolução, etc.) para diferentes períodos de tempo.
* **`principaisProblemasHistorico`**: O top 5 de problemas mais comuns ao longo de toda a história da empresa.
* **`principaisProblemas6Meses`**: O top 3 de problemas mais comuns nos últimos 6 meses.
* **`evolucaoMensalDetalhada`**: Um array com os dados brutos de performance, mês a mês, do último ano.

---

### 🧐 Como o Dossiê Muda: Verificada vs. Não Verificada

A nossa aplicação é inteligente e adapta o dossiê com base nas APIs que o Reclame Aqui disponibiliza para cada empresa.

#### ✅ Empresas Verificadas (com Perfil Completo)

Para empresas que são clientes "Premium" do Reclame Aqui (ex: grandes bancos, varejistas), a API nos devolve um dossiê extremamente rico.

* **`identificacao`**: Virá completo, com CNPJ, Razão Social, Nome Fantasia, data de cadastro e **endereço físico**.
* **`operacional`**: Virá completo, com o segmento principal, segmentos secundários, site e a lista de **principais produtos** que a empresa configura no seu atendimento.
* **`engajamentoPlataforma`**: Virá completo, mostrando se a conta é **verificada** (`"verificada": true`) e o **tipo de plano** (ex: `"PREMIUM"`).
* **`reputacaoPorPeriodo`**: Esta seção conterá múltiplos objetos, um para cada período disponível no site (`SIX_MONTHS`, `TWELVE_MONTHS`, `LAST_YEAR`, etc.), com os dados de reputação **exatos** que são exibidos no painel do Reclame Aqui.

#### ❌ Empresas Não Verificadas

Para empresas que não são clientes ativas do Reclame Aqui, a página de perfil é mais simples, e, portanto, o nosso dossiê reflete isso.

* **`identificacao`**: Virá com os dados básicos (ID, Razão Social, Nome Fantasia, CNPJ), mas campos como `dataCadastroPlataforma` e `endereco` virão nulos.
* **`operacional` e `engajamentoPlataforma`**: Estas seções **não existirão** no JSON de resposta, pois a API principal que as fornece não é chamada para este tipo de empresa. O nosso DTO foi projetado para omitir estes campos quando eles estiverem vazios, deixando a resposta mais limpa.
* **`reputacaoPorPeriodo`**: Esta é a parte mais inteligente. Como a API de painéis não é chamada, o nosso `DossieGenerator` entra em modo "fallback". Ele usa a API `indexEvolution` e **calcula os dados de reputação para os últimos 6 meses** a partir do snapshot mais recente, garantindo que você sempre tenha um panorama da reputação atual, consistente com o que é exibido no site.