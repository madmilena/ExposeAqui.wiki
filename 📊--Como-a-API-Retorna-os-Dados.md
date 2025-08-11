# 📊 Entendendo o Dossiê: Como a API Retorna os Dados

A API do **ExposedAqui** foi projetada para devolver um "Dossiê 360°" rico e estruturado sobre a empresa pesquisada. O formato da resposta é JSON, e a sua estrutura adapta-se de forma inteligente dependendo do tipo de empresa encontrada no Reclame Aqui.

O objetivo é sempre fornecer o máximo de informação possível, mas a profundidade dos dados pode variar, principalmente entre empresas "Verificadas" e "Não Verificadas".

---

### A Estrutura do Dossiê

O objeto JSON principal retornado pela API contém as seguintes seções. Abaixo, detalhamos o que cada campo significa.

* **`identificacao`**: Informações cadastrais básicas da empresa.
    * `idReclameAqui`: O ID único da empresa na plataforma.
    * `cnpj`: O CNPJ da empresa.
    * `razaoSocial`: A razão social oficial.
    * `nomeFantasia`: O nome pelo qual a empresa é conhecida.
    * `dataCadastroPlataforma`: A data em que a empresa foi cadastrada no Reclame Aqui.
    * `endereco`: Um objeto contendo os detalhes do endereço físico (`cep`, `logradouro`, `cidade`, `estado`).

* **`operacional`**: Dados sobre o negócio da empresa.
    * `segmentoPrincipal`: O setor de mercado principal (ex: "Bancos e Financeiras").
    * `segmentosSecundarios`: Uma lista de outros setores em que a empresa atua.
    * `sitePrincipal`: O website oficial da empresa.
    * `principaisProdutosAtendimento`: Uma lista dos principais produtos ou serviços que a empresa configura para o seu próprio atendimento no Reclame Aqui (uma informação muito rica!).

* **`engajamentoPlataforma`**: Metadados que mostram como a empresa se relaciona com o Reclame Aqui.
    * `statusConta`: Se a conta está `"ACTIVE"` ou não.
    * `verificada`: Um booleano (`true`/`false`) que indica se a identidade da empresa foi verificada.
    * `tipoPlano`: O nível do plano pago da empresa na plataforma (ex: `"PREMIUM"`).

* **`reputacaoPorPeriodo`**: Um objeto contendo os painéis de reputação para diferentes períodos de tempo. As chaves podem ser `SIX_MONTHS`, `TWELVE_MONTHS`, `LAST_YEAR`, `PAST_LAST_YEAR`, `LAST_THREE_YEARS`. Cada período contém:
    * `reputacao`: A classificação (ex: "BOM", "REGULAR", "RA1000").
    * `notaFinal`: A nota de 0 a 10.
    * `totalReclamacoes`: O número total de reclamações no período.
    * `percentualResolucao`: A percentagem de reclamações resolvidas.
    * `percentualVoltariaFazerNegocio`: A percentagem de clientes que voltariam a fazer negócio.

* **`principaisProblemasHistorico`**: O top 5 de problemas mais comuns ao longo de **toda a história** da empresa.

* **`principaisProblemas6Meses`**: O top 3 de problemas mais comuns nos **últimos 6 meses**.

* **`evolucaoMensalDetalhada`**: Um array com os dados brutos de performance, mês a mês, do último ano, para quem deseja fazer uma análise de tendência aprofundada.

---

### 🧐 Como o Dossiê Muda: Verificada vs. Não Verificada

A nossa aplicação é inteligente e adapta o dossiê com base nas APIs que o Reclame Aqui disponibiliza para cada empresa.

#### ✅ Empresas Verificadas (com Perfil Completo)

Para empresas que são clientes "Premium" do Reclame Aqui (ex: grandes bancos, varejistas), a API nos devolve um dossiê extremamente rico, e **todos os campos acima estarão preenchidos** com os dados mais completos e precisos.

**Exemplo (Estrutura para Empresa Verificada):**
```json
{
  "identificacao": {
    "idReclameAqui": "2406",
    "cnpj": "60701190000104",
    "razaoSocial": "Itaú Unibanco",
    "nomeFantasia": "Banco Itaú",
    "dataCadastroPlataforma": "2003-04-28T10:16:00",
    "endereco": { ... }
  },
  "operacional": {
    "segmentoPrincipal": "Bancos e Financeiras",
    "segmentosSecundarios": [ "Corretoras e Bancos de Investimentos" ],
    "sitePrincipal": "[https://www.itau.com.br/](https://www.itau.com.br/)...",
    "principaisProdutosAtendimento": [ "Cartão de crédito", "Conta corrente", ... ]
  },
  "engajamentoPlataforma": {
    "statusConta": "ACTIVE",
    "verificada": true,
    "tipoPlano": "PREMIUM"
  },
  "reputacaoPorPeriodo": {
    "SIX_MONTHS": { ... },
    "TWELVE_MONTHS": { ... }
  },
  "principaisProblemasHistorico": [ ... ],
  "principaisProblemas6Meses": [ ... ],
  "evolucaoMensalDetalhada": [ ... ]
}
```

#### ❌ Empresas Não Verificadas

Para empresas que não são clientes ativas do Reclame Aqui (ex: Google), a página de perfil é mais simples, e o nosso dossiê reflete isso de forma inteligente.

* **`identificacao`**: Virá com os dados básicos, mas campos como `dataCadastroPlataforma` e `endereco` virão nulos.
* **`operacional` e `engajamentoPlataforma`**: Estas seções **não existirão** no JSON de resposta, deixando o resultado mais limpo.
* **`reputacaoPorPeriodo`**: O nosso `DossieGenerator` entra em modo "fallback". Ele usa a API `indexEvolution` e **calcula os dados de reputação para os últimos 6 meses** a partir do snapshot mais recente, garantindo que você sempre tenha um panorama da reputação atual.

**Exemplo (Estrutura para Empresa Não Verificada):**
```json
{
  "identificacao": {
    "idReclameAqui": "8986",
    "cnpj": "06990590000123",
    "razaoSocial": "Google Brasil",
    "nomeFantasia": "Google Brasil",
    "dataCadastroPlataforma": null,
    "endereco": null
  },
  "reputacaoPorPeriodo": {
    "SIX_MONTHS": {
      "periodo": "SIX_MONTHS",
      "reputacao": "NOT_RECOMMENDED",
      "notaFinal": 0.0,
      "totalReclamacoes": 5256,
      "percentualResolucao": 2.6,
      "percentualVoltariaFazerNegocio": 19.6
    }
  },
  "principaisProblemasHistorico": [ ... ],
  "principaisProblemas6Meses": [ ... ],
  "evolucaoMensalDetalhada": [ ... ]
}
```