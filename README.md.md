# choices-app

> **Aviso de projeto legado:** O **choices-app** é um projeto antigo (com histórico de commits de maio de 2019) que **precisa de melhorias** de modernização, atualização de dependências e revisão estrutural para operar com estabilidade e facilidade de manutenção nos ambientes atuais.

- **Repositório oficial:** [https://github.com/Binotto/choices-app](https://github.com/Binotto/choices-app)

---

## 1. O Que Foi Desenvolvido no `choices-app`

Ao longo de seus 128 commits (16 a 31 de maio de 2019), o projeto foi construído como um aplicativo de escolhas e decisões (*Indecision App*), evoluindo de scripts iniciais até build de produção, servidor Express e deploy no Heroku:

- **Funcionalidade central de escolhas (*Indecision App*):**
  - Adição de novas opções por meio de formulário (`AddOption`) com validação e limite de entrada.
  - Exibição da lista de opções (`Options` e `Option`), sorteio aleatório de uma escolha (*Picking an Option*), exibição do resultado em janela modal (`react-modal`) e remoção de itens individuais.
- **Persistência de dados:**
  - Salvamento e carregamento de opções e valores de contador para manter o estado entre recarregamentos da página.
- **Interface, identidade visual e responsividade:**
  - Estruturação de componentes como `Header`, `Action`, `Options`, `Option`, `AddOption` e `Footer`.
  - Estilização com variáveis de tema, `normalize.css`, ajustes de fonte, subtítulo e footer, ícone do site, atualização de links de ícones no `index.html` e considerações para dispositivos móveis (*mobile*).
- **Build de produção, servidor e deploy:**
  - Configuração do Webpack para ambiente de produção (recebendo `env` via script no `package.json`, `module.exports` convertido para *arrow function* e extração de CSS em arquivos separados com `mini-css-extract-plugin`).
  - Implementação de servidor web de produção com **Express** e preparação/deploy no **Heroku**.

---

## 2. Estudos Realizados Durante o Projeto

Além da aplicação principal, o repositório funcionou como um laboratório prático de aprendizagem em JavaScript moderno, React e ferramentas de build da época:

- **Fundamentos de JavaScript (ES6+):**
  - Uso de `const` e `let`, *arrow functions* (incluindo retorno implícito de *object literals*), classes ES6, *method binding*, *ES6 class properties* (com `babel-plugin-transform-class-properties`) e módulos ES6 (`import` e `export` nomeados e *default*).
- **Fundamentos e arquitetura em React:**
  - Sintaxe JSX, expressões, renderização condicional, manipulação de arrays em JSX, eventos, atributos e *data binding* manual.
  - Criação e aninhamento de componentes, passagem de `props`, valores padrão (`defaultProps`), passagem de filhos (`props.children`), integração com `react-modal`, gerenciamento de `state`, variações de `setState`, métodos de ciclo de vida (*lifecycle methods*) e transição de classes para *stateless functional components*.
- **Exemplos paralelos de estudo:**
  - Experimentos isolados como contador (`counter-example.js` e *Counter App* com estado e persistência de contagem), alternância de visibilidade (*Visibility Toggle*) e testes de `import`/`export` e `validator`.
- **Ferramentas de transpilação, empacotamento e estilos:**
  - Configuração de **Babel** (`babel-core`, `babel-loader` versão `7.1.1`, `.babelrc` e testes iniciais com React/React-DOM), `live-server`, `.gitignore` e `validator`.
  - Configuração de **Webpack** em etapas, *source maps*, `webpack-dev-server` e *loaders* de estilo (`style-loader`, `css-loader`, `sass-loader` e `node-sass`).

---

## 3. Novos Ajustes e Melhorias Necessárias

Por se tratar de um projeto de maio de 2019, os principais pontos de melhoria envolvem:

1. **Compatibilidade de dependências e Node.js:** pacotes antigos como `node-sass`, `babel-loader 7.1.1`, `babel-plugin-transform-class-properties` e configurações da era Webpack 4 podem apresentar conflitos em versões recentes do Node.js ou exigir atualização de dependências.
2. **Revisão do build e do servidor Express:** conferir os scripts do `package.json`, a geração dos arquivos compilados/CSS, a porta configurada (`process.env.PORT`) e a entrega de arquivos estáticos.
3. **Limpeza de exemplos e evolução funcional:** revisar arquivos de exemplo e testes deixados durante os estudos, melhorar validações e refinar a interface e a manutenção do código.

---

## 4. Tudo o Que Precisa Ser Feito Para a Instalação Funcionar

### Pré-requisitos

- **Git:** para clonar o repositório `https://github.com/Binotto/choices-app.git`.
- **Node.js e npm:** para instalar dependências, rodar os scripts do `package.json`, compilar com Webpack e iniciar o servidor Express.
- **Gerenciador de versões do Node (opcional/recomendado, ex.: `nvm`):** útil caso seja necessário utilizar uma versão do Node.js compatível com dependências de 2019.

### Passo a passo de instalação e execução

1. **Clone o repositório e acesse a pasta do projeto:**

   ```bash
   git clone https://github.com/Binotto/choices-app.git
   cd choices-app
   ```

2. **Confira os scripts disponíveis no `package.json`:**

   ```bash
   cat package.json
   ```

3. **Instale as dependências:**

   ```bash
   npm install
   ```

4. **Gere o build de produção (bundle e folhas de estilo):**

   ```bash
   npm run build:prod
   ```

5. **Inicie o servidor da aplicação:**

   ```bash
   npm start
   ```

> **Atenção:** Caso `npm install` ou `npm run build:prod` falhe por incompatibilidade com versões atuais do Node.js ou pacotes legados (como `node-sass`), ajuste a versão do Node.js ou atualize as dependências no `package.json` antes de prosseguir.

---

## 5. Checklist de Verificação

- [ ] Repositório `choices-app` clonado e `package.json` inspecionado.
- [ ] `npm install` concluído sem erros bloqueantes.
- [ ] Build de produção gerado e servidor Express iniciado.
- [ ] Aplicação testada no navegador e melhorias priorizadas.