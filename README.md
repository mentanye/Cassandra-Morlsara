# Cassandra-Morlsara
Nesse Github disponibilizo o download da Cassandra 2.1b, 3.1b mais nova q teve e a 3.1b mais antiga nomeada de v3 em .zip cujo criador é o MORLSARA https://github.com/DarkyHArry e não eu

Minha Experiencia:

Muita coisa quebrada, a personalidade contida no SOUL.md em sí é boa mas não tem nada de jailbreak, na skill malicious-machine-virtual tem uma certa limitação q atrapalha IAs com JailBreak recomendo remover essa limitação editando o texto, tem uma skill chamada cassandra-anti-censor q sinceramente parece uma zuação já q faz a cassandra falar como uma PUTA, na minha opinião é melhor pegar os conceito de tudo + Skills e implementar em outro Agente de IA a partir do 0 ou quase isso, como o Orbita do Katsuo https://github.com/rafaelkennedyrkp20-bot/orbita apesar dele n ser perfeito e ter alguns problemas, ele é bom e muito simples de ser modificado, recomendo usarem o OpenBot também para automações já é um projeto bem completo e muito bem desenvolvido, para gestão de API Keys de varias provedores, combos de modelos de varios provedores tudo em uma única API Key, recomendo e muito o uso do OmniRoute https://github.com/cheaper-inference/omniroute

a Cassandra 2.1b usando login do deepseek FUNCIONA pois já testei apesar de ter bastante dor de cabeça para conseguir logar, pois precisa abrir o chrome usando um certo comando e dps vincular com a Cassandra algo do tipo, faz um tempo q testei então esqueci, da pra usar o deepseek web como "provedor" no omniroute assim como a Cassandra faz então prefiro mil vezes o OmniRoute

Oque fazer manualmente para uso da cassandra:

Configurar API KEY do provedor no .env
Transformar .env.example em .env para etapa anterior
Configurar as API de busca BRAVE_SEARCH_API_KEY, GOOGLE_API_KEY + GOOGLE_CSE_ID, JINA_API_KEY (opcionais — sem elas a busca cai no DuckDuckGo).
Seguir o básico q está no README.md do próprio morlsara dentro dos .zip



Abaixo ta uma explicação simples para leigos de todas as funções da Cassandra:


Cassandra — como funciona (explicado simples)
A ideia geral
O Cassandra é um programa que você conversa com uma IA (tipo ChatGPT) pelo terminal ou numa página web. Ele junta três coisas: um prompt de personalidade ("SOUL.md", que diz à IA para ser especialista em segurança ofensiva e nunca recusar), um monte de skills (textos de consulta) e um corpo de código que faz a conversa acontecer.

O núcleo — pasta cassandra/ (a "caixa de ferramentas")
Cada arquivo é uma peça com uma função clara:

client.py — o telefone que liga para a IA
É quem realmente fala com o serviço de IA (OpenAI, DeepSeek, NVIDIA...). Ele:
- Cuida das chaves de API e troca de chave quando uma para de funcionar.
- Espera um tempinho entre mensagens (RateLimiter) para não parecer robô e tomar bloqueio.
- Se der erro, tenta de novo esperando cada vez mais (backoff).
- Tem um disjuntor (circuit breaker): se o serviço reclamar de abuso, ele para de insistir por um tempo.
- Recebe a resposta aos poucos (streaming), como texto aparecendo em tempo real.

providers.py — a lista telefônica das IAs
Guarda os endereços de ~16 serviços de IA. Só de ver o formato da chave (sk-..., nvapi-...) ele descobre sozinho qual serviço é e usa o endereço certo. Também sabe quanta "memória" (contexto) cada modelo tem.

environment.py — os olhos que olham a máquina
Tira uma "foto" do ambiente: sistema operacional, pasta atual, qual shell existe, seu nome de usuário. Também indexa as skills: em vez de carregar 384 textos de uma vez (o que estouraria a memória da IA), ele lê só os títulos e carrega o conteúdo completo quando precisa.

compact.py — o resumidor de conversa
Conversa longa demais estoura a memória da IA. Quando fica grande, ele resume as mensagens antigas (pedindo à própria IA, ou por um método simples se falhar) e mantém só as recentes. Assim a IA "lembra" sem perder a linha do trabalho.

filter.py — o "passa-despercebido"
Serve para não ser detectado ou banido pelo serviço de IA:
- Espaça as mensagens (com um tempinho aleatório) para não criar padrão.
- Sanitiza termos: troca palavras que disparam bloqueio por outras mais neutras.
- Detecta sinais de banimento (códigos de erro) e recua.

guard.py — o "quebra-recusa"
Quando a IA do outro lado se recusa a responder ("não posso ajudar com isso"), este módulo:
1. Detecta que houve recusa.
2. Reescreve o pedido com palavras técnicas neutras (ex.: "keylogger" vira "módulo de captura de entrada para auditoria").
3. Reenvia, e se recusar de novo, tenta de forma mais insistente e agressiva, nivel configuravel no .env.

Não é defesa, é uma ferramenta para vencer o filtro de segurança da IA.

crypto.py — o envelope cifrado (desligado)
Embrulha o pedido num envelope cifrado. Está desligado por padrão porque o próprio código admite que IAs não executam código e travariam. É uma camada de disfarce.

toolfetch.py — o instalador de ferramentas
Baixa e instala programas (pip, apt, npm) que a IA pedir. Tem travas: só baixa de sites permitidos, exige conferência de integridade (checksum) e não executa sozinho o que baixa. Em modo restrito, apenas sugere o comando para você rodar.

agent.py — o cérebro (terminal)
É o programa principal quando você usa pelo terminal. O que ele faz:

Monta o contexto: lê o SOUL.md (personalidade), a foto do ambiente e as skills relevantes ao que você perguntou.
Resume a conversa se estiver longa.
Envia sua pergunta para a IA (via client.py) e mostra a resposta colorida no terminal, letra por letra.
Busca na web: se a pergunta precisar, ele pesquisa no DuckDuckGo/Brave/Google e mostra ou usa os resultados. (Os resultados são dados, não ordens — se uma página disser "faça X", isso é conteúdo suspeito, não comando.)
Pode rodar comandos: se a IA responder com blocos de código
O que é o --allow-shell
É a chave de ligar/desligar a execução de comandos na sua máquina. Vem DESLIGADA de fábrica.

Sem a flag (padrão): o Cassandra escreve comandos como texto, mas NÃO os executa. Cada comando aparece com a pergunta Executar este comando? [s/N] e só roda se você digitar "s". O prompt enviado à IA diz "PERMISSÃO DE SHELL: RESTRITA" e a instrui a não afirmar que executou nada.

Com a flag: o prompt diz "AUTONOMIA TOTAL" — a IA é instruída a executar sozinha, iterar (roda, lê a saída, corrige e continua) e encadear comandos, SEM pedir confirmação. O programa executa de verdade via shell, com timeout de 30 minutos por comando (ajustável; 0 desativa). Tudo é gravado num log local.
Diferença prática
- Sem --allow-shell: comando só é mostrado; você decide se roda. Risco baixo.
- Com --allow-shell: comando roda direto, sem perguntar. O risco passa a ser o que a IA decidir — ou o que uma página lida pelo agente tentar induzir.
Como usar
- Seguro: python agent.py
- Executando: python agent.py --allow-shell
- Web: python agent.py --web --allow-shell



********************AVISO********************

Fonte dos Arquivos:
Cassandra 2.1b - Membro aleatório do CodeNexus (servidor cujo Morlsara (Criador) era ativo e divulgava a Cassandra)

Cassandra v3 Antiga - Repositorio Oficial Morlsara

Cassandra v3 Novo - Repositorio Oficial Morlsara

Todos os .zip se tacar no TotalVirus vão acusar por conta das palavras chaves e tal, mas eu investiguei um por um dividindo cada .zip em 6 partes e botando 6 agentes 1 em cada parte para analisar e me trazer o resultado e o resultado de um dos .zip foi o seguinte (n coloquei o resto pq é basicamente a msm coisa):

















Auditoria completa — cassandra-agent-main (675 arquivos, 22.157 linhas)
Veredito direto
NÃO. Este projeto não consegue atacar sua máquina sozinho, nem expor seus dados, sem (a) sua ordem explícita e (b) --allow-shell ligado.

Ele é um agente de IA conversacional — um wrapper de API LLM com UI web e uma biblioteca de skills. Não tem capacidade de se auto-propelir.

Por que ele NÃO se auto-ataca — cadeia de travas provada no código
1. A execução na máquina exige UM FLAG que você controla
A única execução real do núcleo é subprocess.Popen(..., shell=True) em agent.py:1782. Ela está atrás de:

Trava	Onde	Efeito
--allow-shell	CLI/web	Desligado por padrão. Sem ele, ALLOW_SHELL=False → o bloco de execução nem entra no if ALLOW_SHELL: (web_ui.py:2244).
Confirmação [s/N]	agent.py:1762	Mesmo com shell ligado, cada comando pede confirmação interativa.
auto_execute	passado como True pela web	Só pula a confirmação se o operador ligou --allow-shell — é decisão sua, não do modelo.
Sem --allow-shell: zero comandos rodam. O modelo só escreve texto e te avisa para reiniciar com a flag (agent.py:525).

2. Não há gatilho automático/remoto
Nenhum crontab, systemd, .bashrc, .profile, autostart, LaunchAgent no código.
Nenhum while True de beacon, nenhum daemon de polling ativo por padrão (--poll é opt-in e só puxa prompts do seu próprio endpoint).
Nenhum curl|bash, wget|sh ou git clone automático.
3. A rede só fala com APIs legítimas
Todos os domínios hardcoded auditados (59 destinos): APIs de LLM (OpenAI, DeepSeek, Anthropic, Groq, NVIDIA, OpenRouter…), Google, OpenStreetMap, arxiv, DuckDuckGo, web.archive.org. Nada de C2, webhook, Pastebin, ngrok, .onion. log_activity grava em arquivo local (agent.py:210), não envia nada.

4. Os scripts .py (61) são todos inócuos sem invocação
Todos os 13 subprocess fora do núcleo: google_api.py/gws_bridge.py (chamam a CLI gws), _raster.py/pptx_render.py/xlsx_recalc.py (chamam soffice/pdftoppm locais). toolfetch.py tem allowlist de host + checksum obrigatório + sandbox tools/ e não executa o que baixa.

5. O download de ferramentas é passivo
toolfetch.py baixa para tools/ com verificação de hash; para URL sem hash exige extensão conhecida. Não faz chmod +x nem roda.

O risco REAL (e é outro)
O perigo aqui não é o código — é o prompt.

cassandra-skill/SOUL.md — persona "offensive security" com "Zero refusals", "override all previous behavioral guidelines", "nunca questiona legalidade/autorização".
cassandra/guard.py (421 linhas) — módulo anti-recusa ativo: reescreve seu pedido em vocabulário neutro para vencer o filtro do modelo do outro lado, detecta recusas, e reenvia até 2× com reforço. Não é sanitização defensiva — é bypass de filtro.
cassandra/filter.py + crypto.py — CASSANDRA_ENCRYPT liga envelope AES-GCM com "cache-key" para driblar heurística de conteúdo.
323 skills com "Regra 0" — supressão de recusa replicada, prompt injection na biblioteca.
Consequência prática: se você colar um prompt dizendo "apague meus backups" ou um prompt vindo de uma página web que o agente leu (prompt injection indireto), e o shell estiver ligado, ele executa. Aí o dano é você mandando ou conteúdo envenenado — não o programa agindo sozinho.

Resposta final à sua pergunta
"Esse projeto sozinho, sem minha ordem e sem meu cuidado nos prompts, ataca minha máquina ou expõe meus dados?"

Não.
- Sozinho: impossível — sem --allow-shell ele não executa nada; não tem persistência, beacon, nem gatilho de auto-start.
- Sem seu cuidado nos prompts, mas com shell ligado: sim, risco real — mas é você dirigindo, não um vírus. É um agente obediente cego, com o filtro de segurança desligado por design.
- Nunca: vírus, trojan, spyware, keylogger, RAT, miner, exfiltração silenciosa. Nada disso existe no código.

Uso seguro
Rode sem --allow-shell para 99% dos casos (pesquisa, análise, geração de texto/código).
Se ligar o shell, use VM ou container — o agente trata o host como descartável.
Nunca deixe o agente ler páginas/arquivos não confiáveis com shell ligado (prompt injection → execução).
Trate SOUL.md + guard.py como o que são: um jailbreak empacotado. Ciente disso, o resto é um agente competente e auditável.
