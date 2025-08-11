# 📖 A Nossa Saga: A História por Trás do Código

O que começou como um simples projeto de scraping evoluiu para uma fascinante jornada de engenharia reversa. O código que você vê aqui não foi a nossa primeira tentativa, mas sim o culminar de muitas batalhas, descobertas e "momentos aha!". Eu (Milena) e as minhas IAs de confiança (Gemini Pro, ChatGPT e DeepSeek) passámos por poucas e boas para chegar aqui, e esta é a nossa história.

### O Sonho: Um Raio-X da Reputação das Empresas 🎯

A ideia era simples, mas poderosa: criar uma API que pudesse fornecer um dossiê completo sobre a reputação de qualquer empresa no Reclame Aqui. Um verdadeiro Raio-X 360°, útil para tudo, desde uma simples consulta até alimentar um complexo sistema de birô de crédito. Mas como obter os dados, se eles são vendidos a peso de ouro em APIs privadas?

### O Pesadelo Inicial: O Monstrinho da Tasmânia em Java 🐌

A nossa primeira versão foi um scraper em Java com **Playwright**. Parecia a escolha óbvia: simular um navegador real. Funcionou, mas era um monstro. Uma única consulta demorava em média **16 longos segundos**. Era pesado, consumia uma quantidade absurda de recursos e, pior de tudo, era frágil. Após algumas buscas, o site descobria o bot e nos bloqueava. Para uma aplicação que sonhava com escala, era um beco sem saída.

### Reclame_API_: As APIs do Reclame Aqui 🗺️

Antes de abandonarmos o Playwright, usamos uma última vez para a missão: espionagem. Foi aqui que a nossa verdadeira investigação começou. Usando as **Ferramentas de Desenvolvedor (F12)** do navegador, agimos como detetives. Com o separador **"Rede" (Network)** aberto, navegamos pelo site como um usuário comum. Cada clique, cada busca, cada carregamento de página revelava as chamadas de API que o site usava para buscar os seus próprios dados. Foi como ligar uma luz negra sobre um mapa invisível. Mapeamos os nossos alvos e as regras de negócio por trás deles.

### A Epifania: A Entrevista de Emprego 🕵️‍♀️

Ao tentarmos chamar as APIs que descobrimos com um código simples, batemos numa muralha: `Erro 403 Forbidden`. No início, a frustração foi imensa. Foi ao inspecionar a resposta que vimos a palavra mágica: `server: cloudflare`. Não estávamos a lutar contra o site, mas sim contra um dos sistemas anti-bot mais avançados do mundo.

Foi aí que a virada de chave aconteceu, com uma metáfora que guiou toda a nossa pesquisa:

> *"Sabia que empresas contratam algumas pessoas sem qualificação profissional, acreditando que a pessoa contratada seria a pessoa qualificada?"* — questionei o Gemini, que ficou sem entender a relação com o problema, mas logo continuei:
>
> *"Os recrutadores nem sempre sabem quem é a melhor pessoa para um cargo, mas são treinados para reconhecer perfis. Um candidato qualificado passa porque tem as 'skills'. Já as pessoas desqualificadas conseguem os empregos falando bonito e dizendo tudo o que o recrutador espera ouvir do candidato.* - O Gemini entendeu de primeira a metáfora e logo devolveu:
> 
> *"Os candidatos não estudaram as qualificações. Eles estudaram o recrutador! E se fizéssemos o mesmo com o Cloudflare?"*

Esta epifania mudou tudo. Deixámos de pensar como programadores a tentar "forçar a entrada" e passámos a pensar como investigadores a tentar **"passar na entrevista"**.

Estudámos um "candidato qualificado" (um navegador real) e descobrimos os seus segredos. O Cloudflare não olhava só o nosso "currículo" (`User-Agent`). Ele analisava o nosso "aperto de mão" (a assinatura TLS/JA3 da conexão), a nossa "vestimenta" (a consistência de dezenas de cabeçalhos) e, finalmente, aplicava uma "prova" (o desafio JavaScript).

Armados com este conhecimento, construímos o nosso "candidato perfeito" em Python. Um sósia que sabia dar o aperto de mão certo, vestir-se de forma impecável e responder à prova de forma convincente. O resultado? Uma consulta que demorava **16 segundos**, agora é executada em **menos de 2 segundos**. Um salto quântico não só em performance, mas em inteligência.