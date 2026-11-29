# ⚽ Brasileirão XI

<p align="center">
  <strong>Monte sua seleção do Campeonato Brasileiro.</strong>
  <br />
  Escolha os jogadores, defina a formação tática e crie escalações com os melhores, piores, surpresas e decepções da temporada.
</p>

<p align="center">
  <a href="https://brasileiraoxi.netlify.app/"><strong>🌐 Acessar aplicação</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/PedroHQCoelho/brasileirao-xi"><strong>Ver código-fonte</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white" alt="TypeScript 7" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
</p>

<p align="center">
  <img src="docs/images/01-capa-readme-1280x640.png" alt="Capa do Brasileirão XI com identidade visual do projeto e uma formação tática de futebol" width="100%" />
</p>

---

## ✨ Sobre o projeto

**Brasileirão XI** é uma aplicação web interativa desenvolvida para que torcedores montem suas próprias seleções do Campeonato Brasileiro Série A. A proposta é transformar as avaliações da temporada em escalações personalizadas: o usuário escolhe os jogadores, organiza o time em uma formação tática e define quem merece destaque — ou críticas — no campeonato.

A aplicação oferece quatro categorias de seleção: **Os Melhores**, **Os Piores**, **Decepções** e **Surpresas**. Cada escalação pode receber um nome, uma formação, um treinador, jogadores para menções honrosas e reservas que podem ser reposicionados conforme a formação escolhida.

O projeto foi desenvolvido com React e TypeScript, priorizando uma interface responsiva, componentes reutilizáveis e uma experiência simples tanto em computadores quanto em dispositivos móveis.

## 🖥️ Prévia da aplicação

### 1. Página inicial — Tema escuro

Apresentação do projeto, acesso à criação de escalações e seleção entre as quatro categorias disponíveis.

<p align="center">
  <img src="docs/images/02-pagina-inicial-escuro-2880x2728.png" alt="Página inicial do Brasileirão XI no tema escuro" width="100%" />
</p>

### 2. Página inicial — Tema claro

A mesma experiência de entrada com o tema claro, mantendo a identidade visual e a navegação da aplicação.

<p align="center">
  <img src="docs/images/03-pagina-inicial-claro-2880x1582.png" alt="Página inicial do Brasileirão XI no tema claro" width="100%" />
</p>

### 3. Montagem da escalação

Seleção da formação tática e preenchimento das posições no campo. O painel lateral reúne o resumo da equipe, os jogadores a reposicionar, a escolha do treinador e as menções honrosas.

<p align="center">
  <img src="docs/images/04-montagem-do-campo-3208x3019.png" alt="Tela de montagem da escalação com formação, campo, jogadores, treinador e menções honrosas" width="100%" />
</p>

### 4. Categorias de seleção

Quatro maneiras de avaliar a temporada: Os Melhores, Os Piores, Decepções e Surpresas.

<p align="center">
  <img src="docs/images/05-categorias-2880x960.png" alt="Cartões das quatro categorias de seleção do Brasileirão XI" width="100%" />
</p>

### 5. Experiência em dispositivos móveis

Interface adaptada para smartphones, incluindo a página inicial, a escolha de categorias e a montagem do time.

<p align="center">
  <img src="docs/images/06-celulares-2880x1620(2).png" alt="Demonstração do Brasileirão XI em telas de smartphones" width="100%" />
</p>

### 6. Cartão personalizado para compartilhamento

Ao concluir uma seleção, o usuário pode gerar um cartão em PNG com os jogadores posicionados no campo, escudos dos clubes, formação, treinador e informações da escalação.

<p align="center">
  <img src="docs/images/brasileirao-xi-goats(1).png" alt="Cartão de escalação personalizado do Brasileirão XI com onze jogadores em campo" width="100%" />
</p>

---

## 🚀 Funcionalidades

- **Quatro categorias de avaliação:** crie seleções de melhores, piores, surpresas e decepções do campeonato.
- **Formações táticas:** escolha entre diferentes esquemas, como 4-3-3, 4-4-2, 4-2-3-1, 3-5-2, 4-1-4-1 e 3-4-3.
- **Seleção por posição:** encontre jogadores compatíveis com cada posição da formação.
- **Jogadores com múltiplas posições:** o modelo de dados permite associar mais de uma posição ao mesmo atleta.
- **Reservas e reposicionamento:** preserve jogadores selecionados ao trocar a formação e reorganize os atletas nas vagas compatíveis.
- **Treinadores:** escolha um treinador para acompanhar a escalação.
- **Menções honrosas e desonrosas:** adicione jogadores e treinadores que mereçam destaque ou críticas.
- **Minhas seleções:** salve, visualize e exclua escalações criadas.
- **Cartão em PNG:** gere uma imagem em 1080 × 1350 pixels (proporção 4:5) para compartilhar.
- **Compartilhamento nativo:** utilize o menu de compartilhamento do dispositivo quando o navegador oferecer suporte a arquivos.
- **Download da imagem:** salve o cartão em PNG para publicar ou compartilhar manualmente.
- **Legenda pronta:** copie o texto da publicação com o nome da seleção, categoria, formação e link da aplicação.
- **Tema claro e escuro:** alterne a aparência e mantenha a preferência salva no navegador.
- **Interface responsiva:** utilize a aplicação em computadores, tablets e smartphones.

## 🧰 Tecnologias

| Tecnologia | Utilização |
|---|---|
| React 19 | Construção da interface baseada em componentes |
| TypeScript | Tipagem estática e organização dos dados |
| Vite 8 | Servidor de desenvolvimento e build de produção |
| Tailwind CSS 4 | Estilização e construção de layouts responsivos |
| React Router 7 | Navegação entre as páginas |
| Lucide React | Ícones da interface |
| React Icons e Simple Icons | Conjunto complementar de ícones |
| html-to-image | Geração dos cartões de escalação em PNG |
| LocalStorage | Persistência do tema e das seleções no navegador |
| RapidAPI — Brasileirão Série A | Fonte utilizada pelo script de importação dos dados de partidas, jogadores e participações |

## 🗂️ Organização do projeto

```text
brasileirao-xi/
├── public/
│   ├── _redirects
│   ├── favicon.svg
│   ├── icons.svg
│   └── images/
├── scripts/
│   ├── import-players.js
│   └── player-position-overrides.js
├── src/
│   ├── components/
│   ├── data/
│   ├── pages/
│   ├── services/
│   ├── types/
│   ├── App.tsx
│   ├── App.css
│   └── index.css
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

- **components:** componentes reutilizáveis, como campo, seletores, navegação e cartão de compartilhamento.
- **data:** categorias, formações, posições, treinadores e dados importados dos jogadores.
- **pages:** páginas inicial, criação de escalação e seleções salvas.
- **services:** persistência local das escalações.
- **types:** interfaces e tipos utilizados pela aplicação.
- **scripts:** importação dos dados da temporada e correções manuais de posições dos jogadores.

## ⚙️ Como executar localmente

### Pré-requisitos

- [Node.js](https://nodejs.org/) (versão 24 ou compatível com as dependências do projeto)
- npm

### Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/PedroHQCoelho/brasileirao-xi.git
   ```

2. Acesse a pasta:

   ```bash
   cd brasileirao-xi
   ```

3. Instale as dependências:

   ```bash
   npm install
   ```

4. Inicie o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

5. Abra no navegador o endereço local informado pelo Vite.

### Build de produção

Para verificar os tipos e gerar os arquivos otimizados:

```bash
npm run build
```

Para executar a versão de produção localmente:

```bash
npm run preview
```

### Verificação de código

O projeto também disponibiliza o Oxlint:

```bash
npm run lint
```

## 📊 Dados dos jogadores e importação

A aplicação utiliza uma base local de jogadores em `src/data/players.full-import.json`. Os dados são gerados pelo script `scripts/import-players.js`, que consulta a API Brasileirão Série A na RapidAPI e reúne participações dos atletas nas partidas da temporada configurada no script.

O arquivo `scripts/player-position-overrides.js` mantém correções manuais para jogadores que atuam em mais de uma posição. Essas correções são aplicadas durante a importação e complementam as posições identificadas nos dados das partidas.

**Atenção:** executar a importação novamente exige uma chave válida da RapidAPI e cota disponível no plano contratado. Para isso, crie um arquivo `.env` na raiz do projeto:

```env
RAPIDAPI_KEY=sua_chave_aqui
```

Não compartilhe nem versione esse arquivo. A chave é necessária para executar o script de importação, não para iniciar a aplicação com a base local já gerada.

Para importar ou retomar a importação:

```bash
node --env-file=.env scripts/import-players.js
```

O script mantém um arquivo de progresso em `src/data/players.import-progress.json` para permitir a retomada de partidas já processadas quando uma execução é interrompida. Não apague esse arquivo caso precise continuar uma importação parcial.

## 💾 Armazenamento

As escalações criadas e a preferência de tema são armazenadas no `LocalStorage` do navegador.

Isso significa que os dados permanecem no navegador e no dispositivo utilizados. Não há, atualmente, sincronização de seleções entre dispositivos ou conta de usuário.

## 🌐 Aplicação publicada

A versão publicada está disponível em:

**[https://brasileiraoxi.netlify.app](https://brasileiraoxi.netlify.app)**

O projeto utiliza configuração de proxy/rewrite para encaminhar as imagens de futebol por uma rota da própria aplicação (`/football-images`). Essa configuração ajuda a manter as imagens acessíveis durante a geração dos cartões em PNG.

## 👨‍💻 Autor

**Pedro Coelho** · Engenheiro de Computação e Front-End Developer.

- **Portfólio:** [pedrohqcoelho.netlify.app](https://pedrohqcoelho.netlify.app/)
- **GitHub:** [PedroHQCoelho](https://github.com/PedroHQCoelho)
- **Aplicação:** [brasileiraoxi.netlify.app](https://brasileiraoxi.netlify.app)

---

<p align="center">
  Desenvolvido com ⚽ por Pedro Coelho.
</p>
