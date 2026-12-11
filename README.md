# Sistema de Gerenciamento Acadêmico — Centro Universitário UniAteneu

Aplicação web de gerenciamento acadêmico desenvolvida para o **Centro Universitário UniAteneu** no contexto da disciplina de **Interface Homem-Máquina (IHM)** do curso de **Análise e Desenvolvimento de Sistemas (ADS)**. O projeto evolui o protótipo de interface para uma plataforma funcional com autenticação, controle de acesso por cargos (RBAC), painel do estudante, tema claro/escuro e persistência em tempo real com **Supabase (PostgreSQL)** e fallback offline em `localStorage`.

- **Aplicação em Produção (Vercel):** https://centrouniversitariouniateneu.vercel.app
- **Repositório (GitHub):** https://github.com/Matheusvs1998/gereciamento-academico

---

## Sumário

- [Visão Geral e Funcionalidades](#visão-geral-e-funcionalidades)
- [Perfis de Acesso e Permissões (RBAC)](#perfis-de-acesso-e-permissões-rbac)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Banco de Dados (Supabase PostgreSQL)](#banco-de-dados-supabase-postgresql)
- [Instalação e Execução Local](#instalação-e-execução-local)
- [Scripts Disponíveis](#scripts-disponíveis)
- [Credenciais e Fluxo de Acesso](#credenciais-e-fluxo-de-acesso)
- [Testes e Diagnóstico do Backend](#testes-e-diagnóstico-do-backend)
- [Deploy na Vercel](#deploy-na-vercel)
- [SEO, Acessibilidade e Navegação Agêntica](#seo-acessibilidade-e-navegação-agêntica)
- [Créditos](#créditos)

---

## Visão Geral e Funcionalidades

### Tela de Login e Cadastro (`index.html`)
- **Autenticação flexível:** Login utilizando e-mail institucional, matrícula ou identificador cadastrado.
- **Visualização de senha:** Botão dedicado para alternar a exibição da senha digitada (`👁️` / `🙈`).
- **Auto-cadastro imediato de alunos:** Novos usuários podem criar conta diretamente pelo modal **Novo Cadastro de Aluno**, sendo registrados com cargo `aluno`, status `ativo` e matrícula institucional gerada automaticamente no formato `AAAA.S.NNNN` (ano, semestre e código numérico).
- **Modais de apoio:** Instruções de primeiro acesso, recuperação de senha e link direto para atendimento via WhatsApp.

### Painel Acadêmico (`painel.html`)
- **Cabeçalho responsivo e personalizado:**
  - Saudação automática conforme o horário do dia (`Bom dia,`, `Boa tarde,`, `Boa noite,`).
  - Exibição do nome com abreviação inteligente para nomes extensos (mantendo o nome completo no atributo `title`) e badge visual do cargo (`Aluno`, `Docente` ou `Coordenação`).
  - Alternância entre **Modo Claro** e **Modo Escuro**, persistida em `localStorage` (`ateneu_theme`).
- **Indicadores Acadêmicos:** Cards com total de disciplinas ativas no semestre, média geral calculada e taxa média de presença.
- **Grade Curricular e Boletim:**
  - Listagem de disciplinas com docente, frequência (%), Nota 1 (NP1), Nota 2 (NP2), média final e situação automática:
    - **Aprovado:** média >= `7.0`
    - **Em Exame:** média >= `6.0` e < `7.0`
    - **Reprovado:** média < `6.0`
  - Alerta visual para frequência abaixo de `75%`.
  - Barra de pesquisa em tempo real por nome da disciplina ou professor e filtros rápidos por status (`Todas`, `Aprovadas`, `Cursando / Exame`).
- **Mural de Avisos Acadêmicos:** Timeline de comunicados com tags de categoria e destaque visual para avisos de prioridade `urgente`.
- **Notificações Toast:** Sistema de alertas flutuantes com barra de progresso, pausa ao passar o mouse e botão de fechamento.

### Sincronização em Tempo Real e Resiliência
- **Supabase Realtime:** Subscrição via `postgres_changes` nas tabelas `disciplinas`, `avisos`, `usuarios` e `alunos`, atualizando a interface automaticamente quando há inserções, edições ou exclusões no banco.
- **Modo Resiliente / Offline:** Caso o banco esteja inacessível ou não configurado, o sistema utiliza dados iniciais de demonstração e armazenamento local (`localStorage`).

### Modo de Manutenção (`manutencao.html`)
- Controlado pela constante `MAINTENANCE_MODE` em `script.js`. Quando `false`, acessos à rota `/manutencao` redirecionam automaticamente para `painel.html` (se autenticado) ou `index.html`.

---

## Perfis de Acesso e Permissões (RBAC)

| Funcionalidade | `aluno` (Aluno) | `professor` (Docente) | `admin` (Coordenação) |
| :--- | :---: | :---: | :---: |
| Visualizar boletim, médias e frequência | Sim | Sim | Sim |
| Filtrar e pesquisar disciplinas | Sim | Sim | Sim |
| Visualizar mural de avisos | Sim | Sim | Sim |
| Lançar/editar notas (NP1, NP2) e frequência | Não | Sim | Sim |
| Publicar novos comunicados no mural | Não | Sim | Sim |
| Adicionar novas disciplinas (`+ Adicionar Disciplina`) | Não | Não | Sim |
| Acessar seção **Coordenação & Usuários** (`#adminSecao`) | Não | Não | Sim |
| Cadastrar usuários com escolha de cargo | Não | Não | Sim |
| Aprovar ou recusar solicitações pendentes | Não | Não | Sim |
| Excluir usuários cadastrados | Não | Não | Sim |

---

## Tecnologias Utilizadas

- **Frontend:** HTML5 semântico, CSS3 moderno (variáveis CSS, Flexbox, Grid, Glassmorphism, tema Dark/Light) e JavaScript (ES6+).
- **Tipografia:** Google Fonts (`Plus Jakarta Sans`, `Inter` e `Fira Code` na página de diagnóstico).
- **Backend / BaaS:** Supabase (`@supabase/supabase-js@2` via CDN) com PostgreSQL, Row Level Security (RLS) e Realtime.
- **Ferramentas e Scripts (Node.js):**
  - `sync-env.js`: injeta variáveis de ambiente (`.env` ou `process.env`) em `supabase-config.js` durante o build.
  - `test-backend.js`: suíte de verificação automatizada de configuração e conectividade com o Supabase.
  - `live-server` e `serve` como dependências de desenvolvimento para execução local.
- **Hospedagem:** Vercel (deploy estático a partir da raiz com rewrites de URLs limpas).

---

## Estrutura do Projeto

```text
Sistema-de-gereciamento-academico/
├── .well-known/
│   └── ai-catalog.json       # Manifesto de recursos para descoberta por agentes de IA
├── assets/
│   ├── aluno-uniateneu-original.jpg
│   ├── aluno-uniateneu.png
│   ├── aluno-uniateneu.webp
│   ├── campus-uniateneu.jpg
│   └── logo-uniateneu.png
├── .env.example              # Modelo das variáveis de ambiente do Supabase
├── .gitignore                # Arquivos ignorados pelo Git (.env, node_modules, etc.)
├── ai-catalog.json           # Cópia na raiz do catálogo de recursos para IA
├── documento_requisitos.txt  # Enunciado e critérios da atividade prática de IHM
├── index.html                # Tela de login, primeiro acesso e cadastro de alunos
├── llms.txt                  # Resumo estruturado do portal para LLMs
├── manutencao.html           # Página exibida quando MAINTENANCE_MODE está ativo
├── package.json              # Metadados, scripts de build/dev/test e devDependencies
├── painel.html               # Painel acadêmico principal (boletim, avisos e coordenação)
├── README.md                 # Documentação do projeto
├── robots.txt                # Diretrizes de rastreamento para buscadores
├── script.js                 # Lógica de UI, autenticação, RBAC, filtros, modais e WebMCP
├── sitemap.xml               # Mapa de URLs públicas para indexação
├── style.css                 # Folha de estilos principal (login, painel, modais e responsividade)
├── supabase-config.js        # Configuração gerada dinamicamente para o cliente Supabase
├── supabase.js               # Camada de integração com PostgreSQL, Realtime e fallback local
├── supabase_schema.sql       # Script SQL completo (tabelas, sequence, função, RLS e seeds)
├── sync-env.js               # Script Node.js para sincronizar .env -> supabase-config.js
├── test-backend.js           # Script CLI de diagnóstico e testes do backend (8 verificações)
├── teste-backend.html        # Página visual de diagnóstico do backend
└── vercel.json               # Configuração de build, cleanUrls e rewrites na Vercel
```

---

## Banco de Dados (Supabase PostgreSQL)

O esquema completo está definido em `supabase_schema.sql`:

### Sequence e Função de Matrícula
- `seq_matricula_academica`: sequência iniciando em `1000`.
- `gerar_proxima_matricula()`: função PL/pgSQL que gera automaticamente matrículas no padrão `AAAA.S.NNNN` (ex.: `2026.2.1000`).

### Tabelas
1. **`usuarios`** — Armazena contas com controle de cargo e status:
   - `id` (`uuid`, PK, `gen_random_uuid()`)
   - `nome`, `matricula` (`unique`, default `gerar_proxima_matricula()`), `email` (`unique`), `senha`
   - `cargo` (default `'aluno'`), `status` (default `'ativo'`)
   - `curso` (default `'Análise e Desenvolvimento de Sistemas'`), `campus` (default `'Campus Grand Shopping'`)
   - `created_at`
2. **`alunos`** — Registro específico de discentes ativos:
   - `id` (`uuid`, PK, `gen_random_uuid()`)
   - `nome`, `matricula` (`unique`, default `gerar_proxima_matricula()`), `curso`, `campus`, `email` (`unique`), `senha`, `created_at`
3. **`disciplinas`** — Matérias, notas e frequências:
   - `id` (`bigint`, identity PK)
   - `aluno_matricula` (default `'2026.2.0491'`)
   - `nome`, `professor`, `nota1` (`numeric(3,1)`), `nota2` (`numeric(3,1)`), `frequencia` (`integer`), `created_at`
4. **`avisos`** — Comunicados institucionais do mural:
   - `id` (`bigint`, identity PK)
   - `titulo`, `texto`, `tag`, `tipo` (default `'padrao'`), `data`, `created_at`

### Segurança e Realtime
- **Row Level Security (RLS):** Habilitado nas quatro tabelas com políticas configuradas no `supabase_schema.sql`.
- **Supabase Realtime:** Publicação `supabase_realtime` configurada para `disciplinas`, `avisos`, `alunos` e `usuarios`.
- **Dados Iniciais (Seed):** Inclui 4 disciplinas iniciais (IHM, Estruturas de Dados e Algoritmos, Programação Web e Dispositivos Móveis, Engenharia de Requisitos e Software) e 3 avisos acadêmicos padrão.

---

## Instalação e Execução Local

### Pré-requisitos
- **Node.js** (v18 ou superior recomendado, devido ao uso de `fetch` nativo em `test-backend.js`) e **npm**.
- Conta no **Supabase** (opcional para rodar localmente, pois há fallback offline, mas necessária para persistência em nuvem).

### Passo a passo

1. **Clonar o repositório:**
   ```bash
   git clone https://github.com/Matheusvs1998/gereciamento-academico.git
   cd Sistema-de-gereciamento-academico
   ```

2. **Instalar as dependências de desenvolvimento:**
   ```bash
   npm install
   ```

3. **Configurar as variáveis de ambiente:**
   Crie um arquivo `.env` na raiz do projeto com base no `.env.example`:
   ```env
   SUPABASE_URL=https://SEU_PROJETO.supabase.co
   SUPABASE_ANON_KEY=SUA_CHAVE_ANON_AQUI
   ```

4. **Preparar o banco no Supabase:**
   - Acesse o **SQL Editor** do seu projeto no Supabase.
   - Copie e execute todo o conteúdo do arquivo `supabase_schema.sql`.

5. **Gerar a configuração do frontend e iniciar o servidor de desenvolvimento:**
   ```bash
   npm run dev
   ```
   A aplicação estará disponível em `http://127.0.0.1:3000`.

---

## Scripts Disponíveis

Definidos em `package.json`:

| Comando | Ação executada | Descrição |
| :--- | :--- | :--- |
| `npm run dev` | `node sync-env.js && live-server --port=3000 --entry-file=index.html` | Sincroniza o `.env` e inicia o servidor com live reload na porta `3000`. |
| `npm start` | `node sync-env.js && serve .` | Sincroniza o `.env` e serve os arquivos estáticos via `serve`. |
| `npm run build` | `node sync-env.js` | Gera/atualiza o arquivo `supabase-config.js`. |
| `npm run vercel-build` | `node sync-env.js` | Script de build utilizado no deploy da Vercel. |
| `npm run sync-env` | `node sync-env.js` | Alias direto para sincronização das variáveis de ambiente. |
| `npm test` | `node test-backend.js` | Executa as 8 verificações de configuração e conectividade com o Supabase. |

---

## Credenciais e Fluxo de Acesso

- **Coordenação / Admin (acesso de demonstração):**
  - **Identificador:** `admin@ads.com` (ou `admin` / `coordenacao`)
  - **Senha:** `123456`
- **Aluno (novo usuário):**
  - Na tela inicial (`index.html`), clique em **Novo usuário? Criar conta no portal**, preencha nome, e-mail, campus e senha. A matrícula é gerada automaticamente e o usuário já pode autenticar-se imediatamente como `aluno`.
- **Docentes e novos administradores:**
  - Podem ser cadastrados diretamente pelo painel da Coordenação (`#adminSecao` -> **+ Cadastrar Usuário**).

---

## Testes e Diagnóstico do Backend

Para validar arquivos locais, políticas/tabelas e conectividade real com o Supabase PostgreSQL, execute:

```bash
npm test
```

O script `test-backend.js` verifica:
1. Presença e leitura de `.env` / variáveis `SUPABASE_URL` e `SUPABASE_ANON_KEY`.
2. Existência de `supabase-config.js` sincronizado.
3. Integridade do script `supabase_schema.sql` (`usuarios`, `alunos`, `disciplinas`, `avisos`).
4. Presença das funções de autenticação RBAC e CRUD em `supabase.js`.
5. Conectividade REST e consulta na tabela `alunos`.
6. Acesso à tabela `disciplinas`.
7. Acesso à tabela `avisos`.
8. Presença da tabela `usuarios` para o sistema RBAC.

Também é possível abrir `teste-backend.html` no navegador para diagnóstico visual.

---

## Deploy na Vercel

O projeto está configurado em `vercel.json` para deploy direto da raiz (`.`):
- **`outputDirectory: "."`** e **`buildCommand: "node sync-env.js"`**.
- **`cleanUrls: true`** e **`trailingSlash: false`**.
- **Rewrites configurados:**
  - `/` -> `/index.html`
  - `/painel` -> `/painel.html`
  - `/manutencao` -> `/index.html`

Para publicar em outra conta Vercel, basta importar o repositório e configurar as variáveis `SUPABASE_URL` e `SUPABASE_ANON_KEY` nas configurações do projeto na Vercel.

---

## SEO, Acessibilidade e Navegação Agêntica

- **SEO:** Meta tags (`description`, `keywords`, `author`, `robots`), `<link rel="canonical">`, OpenGraph, Twitter Cards, dados estruturados JSON-LD (`EducationalOrganization` e `WebPage`), além de `robots.txt` e `sitemap.xml`.
- **Acessibilidade:** Uso de landmark semântico `<main>`, atributos `aria-label` e `role="dialog"`, elementos nativos `<button>` para ações em vez de âncoras vazias, áreas de toque ampliadas para dispositivos móveis e paletas de cores ajustadas para conformidade de contraste **WCAG AA**.
- **Navegação Agêntica (WebMCP):** Disponibilização de `/llms.txt`, `/.well-known/ai-catalog.json` (e `/ai-catalog.json`), além de registro da ferramenta `consultar_status_academico` via `navigator.modelContext.registerTool` em `script.js`.

---

## Créditos

- **Desenvolvido por:** Matheus Vasconcelos
- **Testado por:** Matheus Vasconcelos, Pherdinnan, Alessandro e Guilherme.

