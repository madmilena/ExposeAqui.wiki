s# 🏛️ Arquitetura e Design Patterns: Construindo um Código à Prova de Futuro

Desde o início, o objetivo era construir mais do que um simples script. A meta era criar uma aplicação robusta, manutenível e pronta para evoluir. Para isso, baseámo-nos nos princípios de design de software **SOLID** e no **Strategy Pattern**.

A nossa arquitetura foi inspirada na metáfora de uma cozinha profissional, onde cada componente tem uma responsabilidade clara e bem definida.

### O Princípio da Responsabilidade Única (SRP) em Ação

Quebrámos a aplicação em três camadas lógicas principais:

1.  **A Camada de Coleta (O "Comprador")**
    * **Classe:** `ReclameAquiScraper`
    * **Responsabilidade:** A sua única função é interagir com o mundo exterior. Esta classe é a nossa especialista em "ir ao mercado": ela sabe como imitar um navegador, passar pelas barreiras de segurança do Cloudflare e trazer os "ingredientes crus" (os dados JSON) do Reclame Aqui. Ela não sabe nem se importa com o que será feito com esses dados.

2.  **A Camada de Análise (O "Chef de Cozinha")**
    * **Classe:** `DossieGenerator`
    * **Responsabilidade:** Esta camada é o nosso cérebro. A classe `DossieGenerator` recebe os ingredientes crus do scraper e, seguindo a nossa "receita" (as regras de negócio que descobrimos), transforma esses dados complexos no "prato final": o dossiê 360° estruturado. Ela não faz ideia de como os dados foram obtidos, apenas como os processar.

3.  **A Camada de Orquestração (O "Gerente")**
    * **Classe:** `SearchService`
    * **Responsabilidade:** Esta classe é o "gerente da cozinha". Ela não suja as mãos. A sua única função é coordenar o trabalho: ela recebe um pedido, chama o `ReclameAquiScraper` para buscar os dados, e depois entrega esses dados ao `DossieGenerator` para análise, devolvendo o resultado final.

### O Strategy Pattern para Extensibilidade

Para garantir que o nosso código seguisse o **Princípio Aberto/Fecho**, usámos o **Strategy Pattern**. Criámos duas interfaces (classes base abstratas em Python) que definem os "contratos" para o nosso Comprador e o nosso Chef:

* **`ScraperStrategy`**: Define que qualquer scraper deve ter um método `scrape_company_data(term)`.
* **`AnalysisStrategy`**: Define que qualquer analisador deve ter um método `generate(raw_data)`.

O nosso `SearchService` (o Gerente) não depende das classes concretas `ReclameAquiScraper` ou `DossieGenerator`. Ele depende das interfaces `ScraperStrategy` e `AnalysisStrategy`.

**Por que isto é tão poderoso?** Se amanhã quisermos buscar dados do Serasa, basta criar um novo scraper (`SerasaScraper`) que implemente a `ScraperStrategy` e injetá-lo no `SearchService`, **sem tocar numa única linha do código** que já funciona para o Reclame Aqui. A aplicação está aberta para extensão, mas fechada para modificação.