# Look-KG — Sistema de recomendação de looks com grafos

## Breve descrição

O **Look-KG** é um sistema de recomendação de looks (combinações de roupas) baseado em um **Knowledge Graph (grafo de conhecimento)** e organizado segundo princípios de **Clean Architecture**.

A aplicação é composta por três grandes blocos:

- **API (backend)** – expõe endpoints REST para:
  - cadastrar/gerenciar peças, looks e seus atributos;
  - reconstruir o grafo a partir de dados já persistidos;
  - gerar recomendações de looks conforme filtros do usuário.
- **Web (frontend)** – interface visual para:
  - visualizar o catálogo de peças/looks;
  - testar recomendações de forma interativa;
  - servir como vitrine do grafo de conhecimento em funcionamento.
- **Infra/Ops** – scripts e configuração (Docker + Makefile) para:
  - subir todo o ambiente com um único comando;
  - rodar smoke tests;
  - popular o grafo com dados de exemplo (seed);
  - testar e resetar o ambiente de desenvolvimento.

**Usuários principais:**

- **Usuário final / pessoa usuária de moda**  
  Quer apenas responder a algumas perguntas ou aplicar filtros (ocasião, clima, estilo, cores, etc.) e receber sugestões de looks coerentes com o contexto.

- **Desenvolvedores(as) / equipe técnica**  
  Querem um sistema modular, fácil de subir localmente, testar, estender e integrar com outras aplicações.

- **Natureza do programa:**  
  Prova de conceito com foco em **qualidade de código** e **infraestrutura de produção** (API documentada, testes, Docker, CI), mas com um escopo de catálogo reduzido e voltado a experimentação com grafos de conhecimento e recomendação.


---

## Visão de Projeto

### Cenário Positivo 1 – Usuário final montando um look para um evento

**Contexto:**  
Ana foi convidada para um jantar semi-formal em uma noite fria. Ela não quer perder muito tempo decidindo roupa e resolve usar o Look-KG.

**Ações do usuário:**

1. Acessa a URL do frontend (`http://localhost:5173`) no navegador.
2. Informa alguns filtros (por exemplo: ocasião “jantar”, clima “frio”, preferência por “tons neutros”).
3. Clica em “Gerar recomendações” na interface.
4. Navega pelas combinações sugeridas (camisa + calça + casaco + sapato) e escolhe um look.

**Desempenho do programa:**

- O frontend envia a requisição à API com os filtros selecionados.
- A API consulta o **grafo de conhecimento**, buscando looks conectados a:
  - peças adequadas à ocasião e clima;
  - atributos que batem com as preferências de cor/estilo.
- O sistema ordena os resultados por relevância e devolve uma lista de looks contendo:
  - peças que compõem o look;
  - explicações básicas (por que foi recomendado, ex.: “adequado para frio”, “combina com seu estilo X”).

**Resultado desejado:**  
Ana recebe de 3 a 10 sugestões “prontas”, cada uma coerente com o contexto. Ela escolhe um look em poucos minutos e sai satisfeita, sentindo que o sistema “entendeu” seu problema.

---

### Cenário Positivo 2 – Dev usando a API para experimentos

**Contexto:**  
João é desenvolvedor e quer usar o Look-KG como base para experimentos com recomendação baseada em grafos.

**Ações do usuário:**

1. Clona o repositório e roda:

   ```bash
   make -f ops/Makefile up
   make -f ops/Makefile seed
   ```

2. Acessa `http://localhost:8000/docs` para ver a documentação Swagger da API.
3. Explora os endpoints de:
   - consulta de catálogo de peças;
   - consulta de looks;
   - geração de recomendações.
4. Faz chamadas de teste diretamente pelo Swagger ou via `curl`/HTTP client, variando filtros e parâmetros.

**Desempenho do programa:**

- A API responde com JSON estruturado, adequado para consumo por outros serviços.
- O grafo pode ser reconstruído com um `POST /v1/graph/rebuild`, permitindo testar mudanças nas regras de criação de arestas sem perder os dados persistidos.
- O Makefile oferece alvos de teste (`test`, `test-docker`) para garantir que alterações não quebrem o core de recomendação.

**Resultado desejado:**  
João consegue integrar o Look-KG em um notebook/serviço externo e usá-lo como motor de recomendação básico, sem precisar reimplementar toda a estrutura de grafo.

---

### Cenário Negativo 1 – API não sobe corretamente

**Contexto:**  
Carlos baixa o projeto, roda `make -f ops/Makefile up` e espera acessar o sistema, mas a API não responde em `/health`.

**Ações do usuário:**

1. Roda o comando `make -f ops/Makefile up`.
2. O comando falha, avisando que o check de saúde não foi bem-sucedido.

**Desempenho do programa (esperado):**

- Ao falhar o smoke, o Makefile:
  - mostra os logs da API (`ops/Makefile` chama `docker compose logs api`);
  - derruba o ambiente (`docker compose down`);
  - retorna código de erro para o shell.
- O README orienta a:
  - rodar `make -f ops/Makefile logs-api` para ver detalhes;
  - checar se as portas 8000/5173 já estão em uso;
  - verificar variáveis de ambiente.

**Resultado indesejado:**  
O sistema não fica acessível; o usuário precisa corrigir a configuração.  
**Como contornar:** seguir as orientações de logs/ports do README e, se necessário, executar `make -f ops/Makefile reset` para recriar tudo do zero.

---

### Cenário Negativo 2 – Falta de dados ou recomendações vazias

**Contexto:**  
Beatriz sobe o sistema, mas esquece de rodar o seed. Ela abre a interface web, define filtros e não recebe nenhuma recomendação.

**Ações do usuário:**

1. Sobe o ambiente com `make -f ops/Makefile up`.
2. Acessa o frontend, escolhe filtros e clica em “Gerar recomendações”.
3. A interface mostra uma lista vazia ou mensagem indicando ausência de resultados.

**Desempenho do programa (esperado):**

- A API está saudável, mas o grafo está vazio ou com poucos dados.
- A consulta retorna lista vazia.

**Resultado indesejado:**  
A experiência parece ruim (“o sistema não funciona”), apesar de tecnicamente estar funcionando.

**Como contornar:**

- Rodar:

  ```bash
  make -f ops/Makefile seed
  ```

- Se ainda assim o grafo estiver inconsistente, rodar:

  ```bash
  make -f ops/Makefile reset
  ```

  que derruba tudo, sobe novamente com smoke e aplica o seed do zero.

---

## Documentação Técnica do Projeto

### Especificação de Requisitos

#### Requisitos Funcionais (RF)

- **RF-01 – Cadastro de peças**  
  O sistema deve permitir o cadastro de peças de roupa com atributos básicos (tipo, cor, material, clima indicado, estilo, etc.).

- **RF-02 – Cadastro de looks**  
  O sistema deve permitir o cadastro de looks, definidos como combinações de múltiplas peças relacionadas a uma ocasião/estilo/clima.

- **RF-03 – Representação em grafo**  
  O sistema deve representar peças, looks e atributos em um **grafo de conhecimento**, com nós e arestas descrevendo:
  - qual peça compõe qual look;
  - para qual ocasião/clima um look é adequado;
  - relações entre estilos, cores e categorias.

- **RF-04 – Recomendações de looks**  
  A API deve oferecer endpoints que, dado um conjunto de filtros (por exemplo, ocasião + clima + estilo), retornem uma lista de looks ordenados por relevância.

- **RF-05 – Popular dados iniciais (seed)**  
  O sistema deve prover um mecanismo automatizado de seed para carregar um catálogo inicial de peças, looks e atributos, via script `seed` que conversa com a API.

- **RF-06 – Reconstrução do grafo**  
  Deve existir uma operação que reconstrói as arestas do grafo a partir de dados já persistidos, sem perder o catálogo (`/v1/graph/rebuild`).

- **RF-07 – Interface Web para exploração**  
  O frontend deve permitir que usuários finais testem recomendações de forma visual, sem precisar conhecer os detalhes dos endpoints.

#### Requisitos Não Funcionais (RNF)

- **RNF-01 – Arquitetura em camadas (Clean Architecture)**  
  Separar claramente:
  - **Domínio** (entidades de moda, regras de negócio, contratos de repositório);
  - **Aplicação** (casos de uso, orquestração de regras);
  - **Interface/Infraestrutura** (FastAPI, persistência, drivers).

- **RNF-02 – Reprodutibilidade via Docker + Makefile**  
  O ambiente deve ser fácil de subir em qualquer máquina com Docker, Docker Compose e `make`, utilizando alvos como `up`, `seed`, `reset`.

- **RNF-03 – Observabilidade mínima**  
  A API deve expor um endpoint de saúde (`/health`) e logs dos serviços devem ser acessíveis via comandos do Makefile (`logs`, `logs-api`, `logs-web`).

- **RNF-04 – Testes automatizados**  
  Deve haver suporte a testes automatizados com `pytest` (no host ou dentro do Docker), com smoke tests obrigatórios na subida (`up`/`up-ci`).

- **RNF-05 – Portabilidade de desenvolvimento**  
  O projeto deve funcionar em WSL, Linux e macOS, desde que os pré-requisitos (Docker, Docker Compose, make, Python) estejam instalados.

- **RNF-06 – Coesão e legibilidade do código**  
  Código organizado, nomes de arquivos e módulos coerentes com o domínio, e comentários/docstrings para facilitar a manutenção.

---

### Arquitetura e Tecnologias

**Arquitetura geral**

- **Backend (API):**
  - Framework: **FastAPI**.
  - Exposição de endpoints REST para:
    - gerenciamento do grafo (cadastro/consulta/rebuild);
    - recomendações de looks.

- **Frontend (Web):**
  - Aplicação SPA em **TypeScript** (framework moderno baseado em componentes).
  - Consumindo os endpoints do backend para exibir:
    - catálogo de peças/looks;
    - sugestões filtradas.

- **Infra/Ops:**
  - **Docker Compose** para orquestrar os containers:
    - `api` – backend FastAPI;
    - `web` – frontend.
  - **Makefile** em `ops/Makefile` para padronizar operações de:
    - `up`, `up-ci`, `down`, `down-v`, `stop`, `restart`, `ps`;
    - `logs`, `logs-api`, `logs-web`;
    - `wait-api`, `seed`, `test`, `test-docker`, `reset`, `rebuild`.

**Organização lógica (Clean Architecture)**

- **Camada de Domínio**
  - Entidades principais: `Peça`, `Look`, `Atributo` (ocasião, clima, estilo, cor, etc.).
  - Contratos de repositório/serviços, por exemplo:
    - repositório de catálogo de peças;
    - repositório de looks;
    - serviço de recomendação baseado em grafo.

- **Camada de Aplicação (Use Cases)**
  - Orquestra regras de negócio para:
    - sugerir looks a partir de filtros (ocasião/clima/estilo);
    - reconstruir o grafo (`rebuild`);
    - sincronizar o catálogo com os dados enviados pelo `seed.py`.

- **Camada de Interface/Infraestrutura**
  - Implementa os repositórios (persistência local) e adaptadores (FastAPI, HTTP).
  - Expõe endpoints REST e traduz os modelos de domínio para DTOs de entrada/saída.
  - Contém o código do script `ops/seed.py`, que consome a própria API para registrar nós/arestas.

- **Camada de Testes**
  - Testes unitários e de integração com `pytest` na pasta `tests/`.
  - Smoke tests (`ops/smoke.py`) garantindo que, ao subir a API, operações básicas estão funcionando.

---

### Modelo de Dados e de Conhecimento

O modelo central do Look-KG é um **grafo de conhecimento** voltado para o domínio de moda/looks.

**Tipos de nós (conceitual):**

- **Peça (Item)**  
  Ex.: “Camisa branca”, “Calça jeans azul”, “Casaco de lã cinza”.
- **Look**  
  Combinação de peças que faz sentido como conjunto (top + bottom + calçado + opcional).
- **Atributos de moda**  
  - Ocasião (trabalho, festa, jantar, evento formal, casual etc.);
  - Clima (frio, quente, meia-estação, chuva);
  - Estilo (esportivo, casual, social, streetwear etc.);
  - Cores (preto, branco, colorido, tons neutros, pastel etc.).

**Tipos de arestas (conceitual):**

- `PEÇA_COMPÕE_LOOK` – conecta uma peça a um look que ela compõe.
- `LOOK_RECOMENDADO_PARA_OCASIAO` – conecta um look a uma ocasião alvo.
- `LOOK_APROPRIADO_PARA_CLIMA` – conecta um look ao clima para o qual é adequado.
- `PEÇA_TEM_ESTILO` – conecta uma peça a um estilo predominante.
- `PEÇA_TEM_COR` – conecta uma peça a uma cor principal.

**Uso do grafo na recomendação:**

- Ao receber filtros do usuário (ocasião, clima, estilo, cores preferidas), o motor:
  - percorre o grafo a partir dessas entidades (nós de ocasião/clima/estilo);
  - encontra looks fortemente conectados a esses nós;
  - verifica a composição dos looks (peças) e seus atributos;
  - retorna os looks com maior evidência de compatibilidade.

O script `ops/seed.py` preenche o grafo com um conjunto inicial de peças e looks, permitindo que o sistema ofereça recomendações mesmo sem cadastro manual prévio.

---

### Modelo Funcional

**Fluxo 1 – Subida do ambiente com verificação (smoke)**

1. Usuário executa `make -f ops/Makefile up`.
2. O Makefile:
   - sobe o container `api` com build;
   - aguarda a API responder em `/health`;
   - roda `ops/smoke.py` para checar operações básicas;
   - se tudo estiver ok, sobe o container `web`;
   - exibe as URLs de acesso (`http://localhost:8000/docs`, `http://localhost:5173`).

**Fluxo 2 – Popular o grafo (seed)**

1. Com API e Web no ar, o usuário executa:

   ```bash
   make -f ops/Makefile seed
   ```

2. O Makefile chama `wait-api` e, em seguida, roda `python3 ops/seed.py`.
3. O `seed.py` faz chamadas HTTP para a API, cadastrando:
   - peças e seus atributos;
   - looks;
   - arestas entre peças, looks e atributos.
4. Ao final, o grafo está pronto para ser usado nas recomendações.

**Fluxo 3 – Recomendar looks via frontend**

1. Usuário acessa o frontend (`http://localhost:5173`).
2. Informa filtros de contexto (ocasião, clima, estilo, etc.).
3. Frontend faz requisição para o endpoint de recomendação.
4. API consulta o grafo, monta lista de looks e devolve ao frontend.
5. Frontend exibe as sugestões, possivelmente com alguma explicação simples.

**Fluxo 4 – Reconstruir grafo**

1. Usuário (geralmente dev) executa:

   ```bash
   make -f ops/Makefile rebuild
   ```

2. O Makefile:
   - garante que a API está de pé (`wait-api`);
   - faz `POST /v1/graph/rebuild` com corpo `{}`.
3. A API recalcula as arestas do grafo com base em dados já persistidos, útil após alterações de regra de negócio.

---

### Sobre o Código

- **Linguagens principais:**
  - Python (backend, scripts de ops e testes);
  - TypeScript (frontend);
  - Makefile (orquestração de comandos e Docker);
  - HTML (estrutura da aplicação web).

- **Organização (alto nível):**
  - Diretório do projeto de aplicação (API + frontend) com o código de domínio, aplicação e infraestrutura.
  - Pasta `ops/`:
    - `docker-compose.yml` com definição dos serviços (`api`, `web`);
    - `Makefile` com alvos de subida, testes, seed e manutenção;
    - scripts auxiliares (`seed.py`, `smoke.py`).
  - Pasta `tests/` (no backend) com testes de unidade/integração.

- **Padrões e boas práticas:**
  - Separação de responsabilidades por camadas (Clean Architecture).
  - Endpoints documentados automaticamente via Swagger (`/docs`).
  - Scripts de automação para padronizar fluxo de desenvolvimento e CI (`up-ci`, `test`, `test-docker`, `reset`, `rebuild`).

---

## Manual de utilização para usuários contemplados

### Usuários contemplados

1. **Usuário Final (Pessoa usuária de moda)**  
   Quer apenas consumir recomendações de looks via interface web.

2. **Desenvolvedor(a) / Colaborador(a)**  
   Quer clonar o projeto, subir localmente, rodar testes, modificar regras de recomendação e integrar com outras aplicações.

---

### Tarefas & Guia de Instruções

#### Tarefa A – Subir o sistema localmente (para qualquer usuário)

**Objetivo:** ter API e frontend rodando localmente.

**Passo a passo:**

1. Clonar o repositório:

   ```bash
   git clone https://github.com/EricRLeao1311/ProjetoOrientado.git
   cd ProjetoOrientado/look-kg-clean-arch-full-fixed   # ou diretório raiz onde está o pyproject.toml
   ```

2. Garantir os pré-requisitos instalados:
   - Docker + Docker Compose;
   - `make`;
   - (Opcional) Python + pip para rodar testes fora do Docker.

3. Rodar o comando de subida:

   ```bash
   make -f ops/Makefile up
   ```

4. Aguardar a finalização do processo. Ao terminar com sucesso, o Makefile mostrará as URLs:
   - API: `http://localhost:8000/docs`
   - Web: `http://localhost:5173`

**Exceções / problemas comuns:**

- **API não responde em `/health`:**
  - Verifique logs:

    ```bash
    make -f ops/Makefile logs-api
    ```

  - Cheque se as portas 8000/5173 não estão em uso.
- **Erro de Docker:** verifique se o Docker Desktop/daemon está rodando.

---

#### Tarefa B – Popular o grafo com dados de exemplo (seed) – dev/usuário curioso

**Objetivo:** carregar um catálogo básico de peças/looks para permitir recomendações.

**Passo a passo:**

1. Certificar-se de que o ambiente está rodando (`make up` já foi executado com sucesso).
2. Rodar:

   ```bash
   make -f ops/Makefile seed
   ```

3. Aguardar a conclusão; o script `seed.py` vai:
   - aguardar a API (`wait-api`);
   - registrar itens, looks e relacionamentos no grafo.

4. Confirmar via API:
   - abrir `http://localhost:8000/docs`;
   - testar endpoints de listagem de peças/looks para ver se há dados.

**Exceções / problemas comuns:**

- Se o comando falhar:
  - Verificar se a API está de pé (`make -f ops/Makefile ps`);
  - Checar logs da API (`make -f ops/Makefile logs-api`).
- Em caso de muitos erros, usar `make -f ops/Makefile reset` para recriar o ambiente do zero.

---

#### Tarefa C – Obter recomendações de looks via interface web – Usuário Final

**Objetivo:** usar o sistema como uma “assistente de look”.

**Passo a passo:**

1. Com a aplicação rodando e o grafo populado (`make up` + `make seed` concluídos), acessar:

   ```text
   http://localhost:5173
   ```

2. Na interface:
   - selecionar ocasião (ex.: “jantar”, “trabalho” etc.);
   - selecionar clima (ex.: “frio”, “quente”);
   - opcionalmente selecionar estilo e cores preferidas.

3. Clicar no botão de gerar/ver recomendações.
4. Analisar os looks sugeridos e escolher um.

**Exceções / problemas comuns:**

- Se não aparecer nenhuma recomendação:
  - confirmar se o `seed` foi executado;
  - tentar relaxar alguns filtros (ex.: tirar alguma restrição de cor).
- Se o frontend não carrega:
  - conferir se o container `web` está rodando (`make -f ops/Makefile ps`);
  - verificar `make -f ops/Makefile logs-web`.

---

#### Tarefa D – Explorar e testar a API (Swagger) – Desenvolvedor(a)

**Objetivo:** exercitar a API diretamente, sem depender do frontend.

**Passo a passo:**

1. Com o sistema no ar, abrir no navegador:

   ```text
   http://localhost:8000/docs
   ```

2. Explorar os endpoints (por ex.):
   - listar peças;
   - listar looks;
   - obter recomendações;
   - reconstruir o grafo (se houver endpoint exposto).

3. Usar o próprio Swagger para:
   - enviar corpos de requisição JSON;
   - testar respostas com diferentes parâmetros.

4. Opcionalmente, usar um HTTP client (Insomnia, Postman, `curl`) para automatizar chamadas.

**Exceções / problemas comuns:**

- Se `/docs` não responde:
  - verificar se a API está de pé (`make -f ops/Makefile ps`);
  - conferir logs: `make -f ops/Makefile logs-api`.

---

#### Tarefa E – Resetar o ambiente e reconstruir o grafo – Desenvolvedor(a)

**Objetivo:** recomeçar do zero em caso de problemas de dados ou configuração.

**Passo a passo:**

1. Rodar o reset completo:

   ```bash
   make -f ops/Makefile reset
   ```

   Esse comando:
   - derruba containers;
   - remove volumes/imagens locais;
   - sobe tudo de novo com smoke;
   - roda automaticamente o `seed`.

2. Caso queira apenas reconstruir arestas do grafo:

   ```bash
   make -f ops/Makefile rebuild
   ```

   Isso envia um `POST` para `/v1/graph/rebuild`, sem perder dados do catálogo.

**Exceções / problemas comuns:**

- Reset demora (download de imagens, rebuilds) – comportamento esperado em primeira execução.
- Se o `rebuild` falhar:
  - verificar logs da API;
  - rodar `reset` para garantir um estado consistente.
