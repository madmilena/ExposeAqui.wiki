# 🎮 Como Usar e Testar a API

A API do **ExposedAqui** foi construída com o framework FastAPI, que gera automaticamente uma documentação interativa fantástica. Esta é a maneira mais fácil de testar, mas você também pode usar ferramentas como Insomnia, Postman ou o bom e velho `curl`.

A aplicação precisa estar a rodar (localmente ou em Docker) para que os exemplos abaixo funcionem.

---

### Método 1: Usando a Documentação Interativa (Swagger UI) - O Mais Fácil

1.  Com o servidor da aplicação no ar, abra o seu navegador e vá para o seguinte endereço:
    * **`http://localhost:8000/docs`**

2.  Você verá a interface do Swagger UI. Clique na barra do endpoint `GET /search/{term}` para expandi-la.

3.  Clique no botão **"Try it out"** no canto superior direito.

4.  No campo de parâmetro **`term`**, digite um CNPJ ou o nome de uma empresa que você queira pesquisar.
    * **Exemplo (Verificada):** `60701190000104` (Itaú)
    * **Exemplo (Não Verificada):** `google`

5.  Clique no grande botão azul **"Execute"**.

Abaixo, na seção "Responses", você verá o código de status e o corpo da resposta com o dossiê completo em JSON.

![Swagger UI Exemplo](https://i.imgur.com/vH9L27e.png)

---

### Método 2: Usando Insomnia, Postman ou `curl`

Se você prefere usar uma ferramenta de API ou a linha de comando, o processo é igualmente simples.

* **Método:** `GET`
* **Endpoint:** `http://localhost:8000/search/{term}`

Substitua `{term}` pelo CNPJ ou nome da empresa.

#### Exemplo com `curl` no terminal:

**Buscando uma empresa verificada:**
```bash
curl -X GET "http://localhost:8000/search/60701190000104"
```

**Buscando uma empresa não verificada:**
```bash
curl -X GET "http://localhost:8000/search/google"
```

**Buscando uma empresa que não existe:**
```bash
curl -X GET "http://localhost:8000/search/99999999000199"
```

#### Respostas Esperadas

* **Sucesso (`200 OK`):** Você receberá o corpo da resposta em formato JSON, contendo o dossê 360° da empresa.
* **Empresa Não Encontrada (`500 Internal Server Error`):** Se o scraper não encontrar a empresa na busca inicial, a API retornará um erro 500 com uma mensagem detalhada no corpo, por exemplo:
    ```json
    {
      "detail": "ValueError: Nenhuma empresa encontrada para o termo: 99999999000199"
    }
    ```
* **Outros Erros (`500 Internal Server Error`):** Se ocorrer qualquer outro erro durante o processo de scraping ou análise, a API retornará um erro 500 com detalhes sobre a exceção.