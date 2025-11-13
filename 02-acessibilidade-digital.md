# 💻 Acessibilidade Digital

[← Voltar ao Índice](./README.md)

---

## 🌐 O que é Acessibilidade Digital?

Acessibilidade digital é a prática de tornar websites, aplicativos, documentos e outras tecnologias utilizáveis por todas as pessoas, incluindo aquelas com deficiência. Isso significa que qualquer pessoa, independentemente de suas habilidades ou tecnologias assistivas que utilize, deve conseguir:

- **Perceber** o conteúdo
- **Navegar** pela interface
- **Interagir** com os elementos
- **Compreender** a informação
- **Contribuir** com conteúdo

---

## ⚖️ WCAG - Diretrizes de Acessibilidade

As **Web Content Accessibility Guidelines (WCAG)** são as diretrizes internacionais mais reconhecidas para acessibilidade na web, desenvolvidas pelo W3C.

### Os 4 Princípios POUR:

#### 1. 👁️ Perceptível (Perceivable)
A informação e os componentes da interface devem ser apresentados de forma que os usuários possam percebê-los.

**Exemplos**:
- Fornecer alternativas de texto para imagens
- Oferecer legendas para vídeos
- Usar cores com contraste adequado
- Garantir que o conteúdo seja responsivo

#### 2. ⚙️ Operável (Operable)
Os componentes da interface e navegação devem ser operáveis.

**Exemplos**:
- Tornar funcionalidades acessíveis via teclado
- Dar tempo suficiente para leitura
- Não usar elementos que piscam excessivamente
- Facilitar a navegação

#### 3. 🧠 Compreensível (Understandable)
A informação e operação da interface devem ser compreensíveis.

**Exemplos**:
- Usar linguagem clara e simples
- Tornar páginas previsíveis
- Ajudar usuários a evitar e corrigir erros
- Fornecer instruções claras

#### 4. 🛠️ Robusto (Robust)
O conteúdo deve ser robusto o suficiente para ser interpretado por diversas tecnologias assistivas.

**Exemplos**:
- Usar HTML semântico correto
- Garantir compatibilidade com leitores de tela
- Seguir padrões web
- Validar código

### Níveis de Conformidade:

- **A** (mínimo): Remove as barreiras mais críticas
- **AA** (recomendado): Remove a maioria das barreiras - *padrão legal no Brasil*
- **AAA** (ideal): Remove todas as barreiras possíveis

---

## 🎨 Acessibilidade Visual

### 1. Contraste de Cores

**Por quê?** Pessoas com baixa visão ou daltonismo precisam de contraste adequado para ler.

**Requisitos WCAG AA**:
- Texto normal: **4.5:1** (texto vs. fundo)
- Texto grande (18pt+ ou 14pt negrito+): **3:1**

**Ferramentas para testar**:
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Contrast Ratio](https://contrast-ratio.com/)

**❌ Ruim**: Texto cinza claro (#999) em fundo branco
**✅ Bom**: Texto cinza escuro (#333) em fundo branco

### 2. Texto Alternativo para Imagens

Todo conteúdo não-textual deve ter alternativa textual.

```html
<!-- ❌ Ruim -->
<img src="grafico.png">

<!-- ✅ Bom -->
<img src="grafico.png" alt="Gráfico de barras mostrando aumento de 30% nas vendas em 2024">

<!-- Para imagens decorativas -->
<img src="decoracao.png" alt="">
```

**Dicas para bom alt text**:
- Seja descritivo mas conciso
- Não comece com "imagem de..." ou "foto de..."
- Para gráficos, descreva os dados principais
- Para imagens decorativas, use `alt=""` (vazio, não ausente)

### 3. Não Dependa Apenas de Cores

```html
<!-- ❌ Ruim: apenas cor para indicar erro -->
<input type="text" style="border: 2px solid red;">

<!-- ✅ Bom: cor + ícone + texto -->
<input type="text" style="border: 2px solid red;" aria-invalid="true">
<span class="error-icon">⚠️</span>
<span class="error-text">CPF inválido</span>
```

### 4. Tamanho e Espaçamento

- Texto deve ser redimensionável até 200% sem perda de funcionalidade
- Espaçamento entre linhas (line-height) de pelo menos 1.5
- Espaçamento entre parágrafos de pelo menos 2x o tamanho da fonte
- Botões e áreas clicáveis com no mínimo 44x44 pixels

---

## ⌨️ Acessibilidade de Teclado

**Por quê?** Muitas pessoas não podem usar mouse (deficiência motora, cegueira, etc.)

### Navegação por Teclado

Todas as funcionalidades devem estar disponíveis via teclado:

- **Tab**: Navegar para próximo elemento
- **Shift + Tab**: Voltar para elemento anterior
- **Enter**: Ativar links e botões
- **Espaço**: Ativar checkboxes e botões
- **Setas**: Navegar dentro de componentes (sliders, menus)
- **Esc**: Fechar modais e menus

### Foco Visível

```css
/* ❌ Nunca faça isso! */
*:focus {
  outline: none;
}

/* ✅ Sempre mantenha indicador de foco */
button:focus {
  outline: 3px solid #0066cc;
  outline-offset: 2px;
}
```

### Ordem Lógica de Tab

A ordem de tabulação deve seguir a ordem visual e lógica do conteúdo.

```html
<!-- ❌ Ruim: usar tabindex positivo -->
<input tabindex="3">
<button tabindex="1">

<!-- ✅ Bom: ordem natural do HTML -->
<input>
<button>

<!-- Para elementos não focáveis que precisam ser focáveis -->
<div tabindex="0" role="button">
```

### Skip Links

Permitem pular navegação repetitiva:

```html
<a href="#main-content" class="skip-link">
  Pular para conteúdo principal
</a>

<nav>
  <!-- Menu de navegação -->
</nav>

<main id="main-content">
  <!-- Conteúdo principal -->
</main>
```

---

## 🗣️ Tecnologias Assistivas e ARIA

### Leitores de Tela

Softwares que leem o conteúdo da tela em voz alta:

- **NVDA** (Windows, gratuito)
- **JAWS** (Windows, pago)
- **VoiceOver** (Mac/iOS, nativo)
- **TalkBack** (Android, nativo)
- **Orca** (Linux, gratuito)

### HTML Semântico

Use elementos HTML apropriados:

```html
<!-- ❌ Ruim -->
<div onclick="submit()">Enviar</div>

<!-- ✅ Bom -->
<button type="submit">Enviar</button>

<!-- ❌ Ruim -->
<div class="heading">Título</div>

<!-- ✅ Bom -->
<h2>Título</h2>
```

### ARIA (Accessible Rich Internet Applications)

ARIA adiciona semântica a elementos quando HTML não é suficiente.

#### ARIA Roles

```html
<div role="navigation">Menu</div>
<div role="search">Busca</div>
<div role="alert">Erro!</div>
```

#### ARIA States e Properties

```html
<!-- Expandido/Colapsado -->
<button aria-expanded="false" aria-controls="menu">
  Menu
</button>

<!-- Descrição -->
<input 
  type="email" 
  aria-describedby="email-help"
  required
>
<span id="email-help">Informe um e-mail válido</span>

<!-- Obrigatório -->
<input aria-required="true">

<!-- Label quando não há <label> -->
<button aria-label="Fechar janela">
  <span class="icon-x"></span>
</button>
```

#### ARIA Labels

```html
<!-- aria-label: texto alternativo -->
<button aria-label="Buscar no site">
  🔍
</button>

<!-- aria-labelledby: referencia outro elemento -->
<section aria-labelledby="section-title">
  <h2 id="section-title">Sobre Nós</h2>
  ...
</section>

<!-- aria-describedby: descrição adicional -->
<input 
  id="password" 
  type="password"
  aria-describedby="password-requirements"
>
<div id="password-requirements">
  Mínimo 8 caracteres, com letras e números
</div>
```

#### ⚠️ Regras Importantes do ARIA

1. **Primeira regra do ARIA**: Se você pode usar HTML nativo, use!
2. **Não altere semântica nativa**: `<button role="heading">` ❌
3. **Elementos interativos devem ser acessíveis por teclado**
4. **Não esconda conteúdo interativo**: `aria-hidden="true"` em botões ❌

---

## 📱 Acessibilidade Mobile

### Gestos Alternativos

Ofereça alternativas para gestos complexos:
- Swipe pode ter botões alternativos
- Pinch-to-zoom deve funcionar
- Evite gestos que requerem múltiplos dedos

### Tamanho de Toque

- Mínimo de **44x44 pixels** (ou 48x48dp no Android)
- Espaçamento entre elementos tocáveis
- Evite elementos muito próximos

### Orientação

Não force orientação específica (retrato/paisagem) a menos que essencial.

```css
/* ✅ Suportar ambas orientações */
@media (orientation: portrait) { }
@media (orientation: landscape) { }
```

---

## 📄 Documentos Acessíveis

### PDFs

**Problemas comuns**:
- PDFs escaneados (imagens sem texto)
- Falta de estrutura (títulos, listas)
- Ordem de leitura incorreta
- Formulários inacessíveis

**Solução**:
1. Use ferramentas de criação com acessibilidade (Word, InDesign)
2. Exporte com tags de estrutura
3. Use Adobe Acrobat Pro para verificar e corrigir
4. Considere HTML como alternativa

### Microsoft Word/PowerPoint

**Boas práticas**:
- Use estilos de título (H1, H2, H3)
- Adicione texto alternativo em imagens
- Use cores com contraste adequado
- Evite tabelas complexas
- Use a verificação de acessibilidade integrada

**Atalho**: `Arquivo > Verificar Problemas > Verificar Acessibilidade`

### Apresentações

- Use fontes grandes (mínimo 24pt)
- Alto contraste
- Evite animações excessivas
- Descreva conteúdo visual verbalmente
- Forneça handouts em formato acessível

---

## 🎥 Multimídia Acessível

### Vídeos

**Elementos necessários**:

1. **Legendas (Closed Captions)**
   - Transcrição de diálogos
   - Descrição de sons importantes
   - Identificação de falantes

2. **Audiodescrição**
   - Narração de elementos visuais importantes
   - Inserida entre diálogos
   - Essencial para pessoas cegas

3. **Transcrição Textual**
   - Texto completo do conteúdo
   - Alternativa às legendas
   - Facilita busca e tradução

**Ferramentas**:
- YouTube (legendas automáticas)
- Rev.com
- Otter.ai
- Subtitle Edit

### Áudios/Podcasts

- Sempre forneça transcrição
- Identifique claramente os falantes
- Evite música de fundo muito alta
- Fale claramente e em bom ritmo

---

## 🔧 Ferramentas de Teste

### Extensões de Navegador

1. **WAVE** (WebAIM)
   - Avaliação visual de acessibilidade
   - Identifica erros e avisos
   - [wave.webaim.org](https://wave.webaim.org/)

2. **axe DevTools**
   - Integrado ao DevTools do navegador
   - Testes automatizados
   - Explicações detalhadas

3. **Lighthouse**
   - Integrado ao Chrome DevTools
   - Auditoria de acessibilidade
   - Também testa performance e SEO

4. **Screen Reader**
   - NVDA (Windows)
   - VoiceOver (Mac: Cmd+F5)
   - Teste real com leitor de tela!

### Checklist Rápido

```markdown
□ Todas as imagens têm alt text apropriado?
□ Contraste de cores adequado (4.5:1)?
□ Navegável por teclado?
□ Indicador de foco visível?
□ Títulos (headings) em ordem lógica?
□ Formulários têm labels associados?
□ Vídeos têm legendas?
□ Código HTML válido e semântico?
□ Testado com leitor de tela?
□ Funciona com zoom de 200%?
```

---

## 💻 Exemplos Práticos

### Formulário Acessível

```html
<form>
  <!-- Label associado ao input -->
  <label for="nome">
    Nome Completo <span aria-label="obrigatório">*</span>
  </label>
  <input 
    type="text" 
    id="nome" 
    name="nome"
    required
    aria-required="true"
    aria-describedby="nome-hint"
  >
  <div id="nome-hint" class="hint">
    Digite seu nome como aparece no documento
  </div>

  <!-- Campo com erro -->
  <label for="email">E-mail</label>
  <input 
    type="email" 
    id="email"
    aria-invalid="true"
    aria-describedby="email-error"
  >
  <div id="email-error" role="alert" class="error">
    ⚠️ Por favor, digite um e-mail válido
  </div>

  <!-- Select acessível -->
  <label for="curso">Curso</label>
  <select id="curso" name="curso">
    <option value="">Selecione um curso</option>
    <option value="cc">Ciência da Computação</option>
    <option value="si">Sistemas de Informação</option>
    <option value="ads">Análise e Desenvolvimento de Sistemas</option>
  </select>

  <!-- Checkboxes -->
  <fieldset>
    <legend>Interesses</legend>
    <label>
      <input type="checkbox" name="interesse" value="web">
      Desenvolvimento Web
    </label>
    <label>
      <input type="checkbox" name="interesse" value="mobile">
      Desenvolvimento Mobile
    </label>
  </fieldset>

  <button type="submit">Enviar Formulário</button>
</form>
```

### Modal Acessível

```html
<button 
  id="open-modal-btn"
  aria-haspopup="dialog"
>
  Abrir Modal
</button>

<div 
  id="modal"
  role="dialog"
  aria-labelledby="modal-title"
  aria-describedby="modal-description"
  aria-modal="true"
  hidden
>
  <div class="modal-content">
    <h2 id="modal-title">Título do Modal</h2>
    <p id="modal-description">
      Conteúdo do modal aqui...
    </p>
    <button 
      id="close-modal-btn"
      aria-label="Fechar modal"
    >
      ✕
    </button>
  </div>
  <div class="modal-overlay" aria-hidden="true"></div>
</div>

<script>
// Ao abrir modal:
// 1. Adicionar focus trap (tab só dentro do modal)
// 2. Salvar elemento com foco anterior
// 3. Focar primeiro elemento focável do modal
// 4. Prevenir scroll da página de fundo

// Ao fechar modal (ESC ou botão):
// 1. Restaurar foco ao elemento anterior
// 2. Permitir scroll novamente
</script>
```

### Tabela Acessível

```html
<table>
  <caption>Notas dos Alunos - 1º Semestre 2024</caption>
  <thead>
    <tr>
      <th scope="col">Nome</th>
      <th scope="col">Matrícula</th>
      <th scope="col">Nota</th>
      <th scope="col">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Maria Silva</td>
      <td>2024001</td>
      <td>8.5</td>
      <td>Aprovada</td>
    </tr>
    <tr>
      <td>João Santos</td>
      <td>2024002</td>
      <td>7.0</td>
      <td>Aprovado</td>
    </tr>
  </tbody>
</table>
```

---

## 🎓 Acessibilidade em Projetos Acadêmicos

### Trabalhos e Apresentações

✅ **Faça**:
- Use estilos de título (H1, H2, H3)
- Adicione alt text em todas as imagens
- Use fontes legíveis (mínimo 12pt em documentos)
- Garanta contraste adequado
- Inclua sumário com links

❌ **Evite**:
- Usar cor como única forma de distinção
- Fontes decorativas difíceis de ler
- Parágrafos muito longos
- Jargão excessivo sem explicação

### Projetos de Desenvolvimento

**Para Desenvolvedores**:

1. **Planeje acessibilidade desde o início**
   - Não é "extra", é fundamental
   - Considere nos requisitos
   - Teste durante o desenvolvimento

2. **Use Frameworks com Acessibilidade**
   - React Aria
   - Chakra UI
   - Material-UI
   - Bootstrap (com uso correto)

3. **Documente decisões de acessibilidade**
   - Explique como testou
   - Liste recursos implementados
   - Documente níveis de conformidade

4. **Teste com usuários reais**
   - Convide pessoas com deficiência
   - Use leitores de tela você mesmo
   - Teste com teclado apenas

---

## 🌟 Casos de Sucesso

### Exemplos de Sites Acessíveis

- **Gov.br**: Portal do governo brasileiro com WCAG AA
- **BBC**: Líder em acessibilidade de mídia
- **Microsoft**: Documentação técnica acessível
- **Apple**: Produto e site com forte foco em acessibilidade

### Benefícios Além da Inclusão

1. **SEO**: Sites acessíveis ranqueiam melhor
2. **Performance**: Código limpo geralmente é mais rápido
3. **Manutenibilidade**: Código semântico é mais fácil de manter
4. **Usabilidade**: Bom para todos os usuários
5. **Alcance**: Mais pessoas podem usar seu produto

---

## 🚀 Próximos Passos

1. **Aprenda uma Tecnologia Assistiva**
   - Instale um leitor de tela
   - Pratique navegação por teclado
   - Experimente amplificadores de tela

2. **Faça um Teste**
   - Escolha um site que você usa
   - Teste com WAVE ou axe
   - Tente usar só com teclado

3. **Implemente em Seus Projetos**
   - Adicione alt text
   - Verifique contraste
   - Use HTML semântico
   - Teste com ferramentas

---

## 🔗 Continue Aprendendo

➡️ [Próximo: Legislação e Direitos](./03-legislacao-direitos.md)

[← Voltar: Conceitos Fundamentais](./01-conceitos-fundamentais.md)

[← Voltar ao Índice](./README.md)

---

## 📚 Recursos Adicionais

### Documentação
- [WCAG 2.1 (Português)](https://www.w3.org/Translations/WCAG21-pt-BR/)
- [MDN Web Accessibility](https://developer.mozilla.org/pt-BR/docs/Web/Accessibility)
- [eMAG - Modelo de Acessibilidade em Governo Eletrônico](https://www.gov.br/governodigital/pt-br/acessibilidade-digital/emag-modelo-de-acessibilidade-em-governo-eletronico)

### Cursos Online
- [Web Accessibility by Google (Udacity)](https://www.udacity.com/course/web-accessibility--ud891)
- [Digital Accessibility (W3C)](https://www.edx.org/course/web-accessibility-introduction)
- [Acessibilidade Web (IFRS)](https://moodle.ifrs.edu.br/)

### Comunidades
- [A11Y Project](https://www.a11yproject.com/)
- [WebAIM](https://webaim.org/)
- [Inclusive Design Principles](https://inclusivedesignprinciples.org/)

