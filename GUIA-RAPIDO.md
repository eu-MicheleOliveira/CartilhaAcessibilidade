# ⚡ Guia Rápido de Acessibilidade

[← Voltar ao Índice](./README.md)

---

## 🎯 Para Começar AGORA

### ✅ 5 Ações Imediatas

1. **Adicione texto alternativo em TODAS as imagens**
   ```html
   <img src="foto.jpg" alt="Descrição clara da imagem">
   ```

2. **Verifique contraste de cores** (mínimo 4.5:1)
   - Ferramenta: [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

3. **Teste navegação por teclado**
   - Consegue usar tudo apenas com Tab, Enter e Setas?

4. **Use HTML semântico**
   ```html
   ✅ <button>Enviar</button>
   ❌ <div onclick="...">Enviar</div>
   ```

5. **Adicione labels em formulários**
   ```html
   <label for="email">E-mail</label>
   <input type="email" id="email">
   ```

---

## 🚫 5 Erros Mais Comuns

| ❌ Não Faça | ✅ Faça Isso |
|------------|-------------|
| Imagens sem alt text | Sempre adicione descrição |
| Usar apenas cores para informação | Use cores + ícones + texto |
| Remover outline de foco | Mantenha ou personalize |
| Usar "clique aqui" como link | Use texto descritivo |
| PDFs escaneados | PDFs com texto ou HTML |

---

## 📋 Checklist Rápido

```
□ Alt text em imagens?
□ Contraste adequado?
□ Funciona com teclado?
□ Labels nos formulários?
□ Títulos (H1, H2, H3) organizados?
□ Vídeos têm legendas?
□ Links descritivos?
□ Foco visível?
□ Testado com leitor de tela?
□ Responsivo (zoom 200%)?
```

---

## 💬 Comunicação: Faça e Não Faça

### ✅ Termos Adequados
- Pessoa com deficiência
- Pessoa cega / Pessoa surda
- Pessoa cadeirante
- Pessoa com deficiência intelectual

### ❌ Termos Inadequados
- Portador, deficiente, especial
- Ceguinho, mudinho, aleijado
- Preso à cadeira
- Retardado

### 🗣️ Como Interagir
1. **Pergunte antes de ajudar**
2. **Fale diretamente com a pessoa**, não com acompanhante
3. **Seja natural** - use palavras como "ver", "ouvir" normalmente
4. **Não toque** em equipamentos sem permissão
5. **Seja paciente** e respeitoso

---

## 🌐 Web: Regras de Ouro

### Princípios POUR

**1. Perceptível** 👁️
- Forneça alternativas (alt text, legendas)
- Use contraste adequado
- Conteúdo adaptável

**2. Operável** ⌨️
- Acessível por teclado
- Tempo suficiente
- Navegação clara

**3. Compreensível** 🧠
- Linguagem clara
- Previsível
- Ajuda a corrigir erros

**4. Robusto** 🛠️
- Compatível com tecnologias assistivas
- HTML válido

### HTML Essencial

```html
<!-- Estrutura semântica -->
<header>Cabeçalho</header>
<nav>Navegação</nav>
<main>
  <article>
    <h1>Título Principal</h1>
    <h2>Subtítulo</h2>
    <p>Conteúdo...</p>
  </article>
</main>
<footer>Rodapé</footer>

<!-- Formulário acessível -->
<form>
  <label for="nome">Nome</label>
  <input type="text" id="nome" required>
  
  <button type="submit">Enviar</button>
</form>

<!-- Link descritivo -->
<a href="/docs">Baixe a documentação completa</a>

<!-- Imagem com alt -->
<img src="grafico.png" alt="Gráfico mostrando crescimento de 20%">
```

---

## 🎨 Design: Regras Básicas

### Contraste
- Texto normal: **4.5:1** mínimo
- Texto grande: **3:1** mínimo
- Componentes: **3:1** mínimo

### Tamanho
- Texto web: **16px** mínimo
- Alvos de toque: **44x44px**
- Line-height: **1.5** mínimo

### Cores
```
✅ Bom contraste:
   #000000 (preto) em #FFFFFF (branco) = 21:1
   #333333 em #FFFFFF = 12.6:1
   
❌ Contraste insuficiente:
   #999999 em #FFFFFF = 2.8:1
   #777777 em #FFFFFF = 4.5:1 (limite)
```

### Não Use Apenas Cores
```
❌ Vermelho = erro, Verde = sucesso
✅ ⚠️ Vermelho + ícone = erro
    ✓ Verde + ícone = sucesso
```

---

## ⌨️ Teclado: Atalhos Essenciais

| Tecla | Função |
|-------|--------|
| Tab | Próximo elemento |
| Shift + Tab | Elemento anterior |
| Enter | Ativar link/botão |
| Espaço | Ativar botão/checkbox |
| Setas | Navegar em componentes |
| Esc | Fechar modal |

**Teste**: Consegue fazer tudo sem o mouse?

---

## 🛠️ Ferramentas Essenciais

### Teste Rápido (Extensões)
1. **WAVE** - [wave.webaim.org](https://wave.webaim.org/)
2. **axe DevTools** - No DevTools do navegador
3. **Lighthouse** - No Chrome DevTools (F12)

### Teste de Contraste
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Contrast Ratio](https://contrast-ratio.com/)

### Leitores de Tela (Teste Real!)
- **NVDA** (Windows, gratuito)
- **VoiceOver** (Mac: Cmd+F5)
- **TalkBack** (Android)

---

## 📱 Mobile: Pontos-Chave

```
□ Alvos de toque: 44x44px mínimo
□ Funciona em orientação retrato E paisagem
□ Zoom funciona (pinch-to-zoom)
□ Texto redimensionável
□ Gestos têm alternativas
```

---

## 📄 Documentos Acessíveis

### Word/PowerPoint
1. Use **estilos de título** (H1, H2, H3)
2. Adicione **alt text** em imagens
3. Use **listas** (não apenas hifens)
4. Verifique **contraste**
5. Use a ferramenta: **Verificar Acessibilidade**

### PDF
⚠️ **Evite PDFs sempre que possível!**

Se necessário:
- Exporte do Word com tags
- Use Adobe Acrobat Pro para verificar
- Melhor ainda: use HTML

---

## 🎥 Vídeos e Áudio

### Vídeos Precisam:
1. **Legendas** (closed captions)
   - Diálogos
   - Sons importantes
   - Identificação de falantes

2. **Audiodescrição**
   - Narração de elementos visuais
   - Entre diálogos

3. **Transcrição textual**

### Onde Adicionar
- YouTube: Editor de legendas
- Vimeo: Upload de arquivo .srt
- Facebook: Opção de legendas
- Instagram: Legendas automáticas

---

## 🚀 Prioridades

### 🔴 CRÍTICO (Faça Primeiro)
- Navegação por teclado
- Alt text em imagens
- Contraste adequado
- Labels em formulários
- Estrutura de headings

### 🟡 IMPORTANTE (Faça Logo)
- Indicador de foco visível
- Ordem de tabulação lógica
- Mensagens de erro claras
- Skip links
- HTML semântico

### 🟢 DESEJÁVEL (Faça Quando Puder)
- Atalhos de teclado personalizados
- Modo escuro
- Preferências de usuário
- Transcrições completas
- Múltiplos idiomas

---

## 📊 Números Importantes

### WCAG Níveis
- **A**: Mínimo aceitável
- **AA**: Padrão legal (Brasil) ⭐
- **AAA**: Ideal

### Estatísticas
- **23,9%** dos brasileiros têm alguma deficiência
- **1 bilhão+** de pessoas no mundo
- **98%** dos sites têm problemas de acessibilidade

### Multas (Brasil)
- LBI: R$ 2.000 a R$ 100.000
- Recusa escolar: 3 a 20 salários mínimos

---

## 💡 Dicas Rápidas

### Para Desenvolvedores
```javascript
// ❌ Não faça
<div onclick="submit()">Enviar</div>

// ✅ Faça
<button type="submit">Enviar</button>

// ❌ Não faça
*:focus { outline: none; }

// ✅ Faça
button:focus {
  outline: 3px solid #0066cc;
  outline-offset: 2px;
}
```

### Para Designers
- Teste designs em escala de cinza
- Use ferramentas de simulação de daltonismo
- Prototipe navegação por teclado
- Considere acessibilidade desde o início

### Para Criadores de Conteúdo
- Escreva de forma clara e objetiva
- Use parágrafos curtos
- Adicione subtítulos
- Descreva imagens importantes
- Forneça múltiplos formatos

---

## 🎯 Teste de 5 Minutos

Faça agora no seu site/app:

1. **[1 min]** Navegue apenas com Tab - Funciona?
2. **[1 min]** Use o WAVE - Quantos erros?
3. **[1 min]** Aumente zoom para 200% - Quebrou?
4. **[1 min]** Tente com leitor de tela - Faz sentido?
5. **[1 min]** Verifique 3 contrastes aleatórios - Passam?

**Resultado**:
- ✅ Tudo OK: Parabéns! Continue testando
- ⚠️ Alguns problemas: Priorize os críticos
- ❌ Muitos erros: Use esta cartilha e comece a corrigir

---

## 📚 Próximos Passos

1. **Leia** os módulos completos desta cartilha
2. **Teste** suas aplicações com ferramentas
3. **Aprenda** com cursos online
4. **Pratique** em projetos reais
5. **Compartilhe** conhecimento com sua equipe

---

## 🔗 Links Essenciais

### Aprender
- [WCAG em Português](https://www.w3.org/Translations/WCAG21-pt-BR/)
- [A11y Project](https://www.a11yproject.com/)
- [WebAIM](https://webaim.org/)

### Testar
- [WAVE](https://wave.webaim.org/)
- [Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Lighthouse](chrome://inspect)

### Legislação
- [LBI - Lei 13.146/2015](http://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13146.htm)
- [eMAG](https://www.gov.br/governodigital/pt-br/acessibilidade-digital)

---

## ❓ FAQ Relâmpago

**P: Por onde começo?**
R: Alt text, contraste e teclado. Nessa ordem.

**P: Quanto tempo leva?**
R: Depende, mas comece pequeno. 5 minutos/dia já ajuda.

**P: É caro?**
R: A maioria das melhorias é grátis. Ferramentas básicas são gratuitas.

**P: Preciso ser expert?**
R: Não! Comece com o básico e evolua.

**P: Vai prejudicar o design?**
R: Não! Boa acessibilidade É bom design.

**P: É obrigatório?**
R: Sim, especialmente para sites governamentais e serviços públicos.

---

## 🎓 Mensagem Final

> **Acessibilidade não é um extra, é fundamental.**

**Lembre-se**:
- 🌍 Beneficia a todos, não só pessoas com deficiência
- ⚖️ É direito garantido por lei
- 💡 Estimula inovação e criatividade
- ❤️ É a coisa certa a fazer

**Comece hoje. Comece pequeno. Mas comece!**

---

[← Voltar ao Índice](./README.md)

**Use este guia para referência rápida. Para detalhes, consulte os módulos completos.**

