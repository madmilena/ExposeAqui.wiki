# 💻 Estrutura de Ficheiros e Tecnologias Utilizadas

A aplicação foi estruturada para seguir as melhores práticas de projetos Python, com uma clara separação de responsabilidades.

### Estrutura de Ficheiros 📂

* `requirements.txt`: Lista de dependências Python. Essencial para recriar o ambiente.
* `Dockerfile`: "Receita" para construir a imagem Docker otimizada da aplicação, usando multi-stage builds.
* `app/main.py`: Ponto de entrada da API (FastAPI). Define os endpoints e lida com as requisições HTTP. **Para adicionar novos endpoints, comece aqui.**
* `app/dtos.py`: Define a estrutura de todos os nossos dados (os "contratos" da API) usando Pydantic. **Se quiser adicionar ou remover um campo no resultado final, é aqui que deve alterar.**
* `app/services/search_service.py`: O orquestrador que coordena o fluxo de trabalho.
* `app/services/scraper_strategy.py`: Contém a lógica de scraping (o "Comprador"). **Se o Reclame Aqui mudar um endpoint de API, é aqui que se corrige.**
* `app/services/analysis_strategy.py`: Contém a lógica de análise (o "Chef"). **Se você quiser criar um novo insight a partir dos dados brutos, adicione a lógica aqui.**

### Tecnologias 💻

* **FastAPI:** Framework web moderno e de alta performance para construir a nossa API. Rápido como um foguete! 🚀
* **Pydantic:** Para validação de dados robusta e serialização de JSON, garantindo que os nossos "dossiês" estejam sempre corretos e bem estruturados.
* **curl_cffi:** A nossa "arma secreta". Uma biblioteca Python que nos permite fazer requisições HTTP imitando perfeitamente um navegador a nível de rede, sendo a chave para o nosso sucesso.
* **Docker:** Para empacotar a nossa aplicação num ambiente portátil e escalável, pronta para a produção.