# 📚 Explicação Detalhada do Código - Landing Page de Turismo

## 🎯 Visão Geral do Projeto

Este projeto é uma **Landing Page de turismo** desenvolvida exclusivamente com **HTML5 semântico** e **CSS3 puro** (sem JavaScript, sem frameworks). O objetivo é demonstrar boas práticas de desenvolvimento front-end para iniciantes, focando em:

- **Estrutura semântica**: Uso correto de tags HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
- **Responsividade Mobile First**: Design que funciona primeiro em mobile e depois se adapta a telas maiores
- **Acessibilidade**: Navegação por teclado, contraste adequado, textos alternativos
- **Organização de código**: CSS bem estruturado com variáveis, comentários e seções claras

---

## 📄 Estrutura do HTML (Seção por Seção)

### 1. `<head>` - Metadados e Configurações

```html
<meta charset="UTF-8">
```
**Por quê?** Define a codificação de caracteres como UTF-8, permitindo acentos e caracteres especiais sem problemas.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
**Por quê?** Essencial para responsividade! Sem isso, o navegador mobile renderiza a página como se fosse desktop (zoom out). `width=device-width` faz a largura seguir o dispositivo, e `initial-scale=1.0` evita zoom automático.

```html
<meta name="description" content="...">
```
**Por quê?** Melhora SEO (aparece nos resultados de busca) e acessibilidade (leitores de tela podem ler).

### 2. `<header>` - Cabeçalho com Navegação

```html
<header>
    <div class="container">
        <div class="logo">
            <h1>🌴 Descubra o Brasil</h1>
        </div>
        <nav>
            <ul>
                <li><a href="#hero">Início</a></li>
                ...
            </ul>
        </nav>
    </div>
</header>
```

**Por quê essa estrutura?**
- `<header>`: Tag semântica que indica "cabeçalho da página"
- `.container`: Classe reutilizável que centraliza conteúdo e limita largura máxima
- `<nav>`: Tag semântica específica para navegação (melhor para acessibilidade e SEO)
- `<ul>` + `<li>`: Lista não ordenada é a forma correta de estruturar menus (não divs!)

**Navegação com âncoras (`#hero`, `#destinos`)**: Links que rolam suavemente até a seção correspondente. Funciona sem JavaScript!

### 3. `<main>` - Conteúdo Principal

```html
<main>
    <section id="hero">...</section>
    <section id="destinos">...</section>
    ...
</main>
```

**Por quê `<main>`?** Indica o conteúdo principal da página. Ajuda leitores de tela e SEO a identificar o que é realmente importante.

**Por quê `<section>` com IDs?** 
- `<section>`: Agrupa conteúdo relacionado semanticamente
- `id="hero"`: Permite navegação por âncoras (`#hero`) e estilização específica (`#hero` no CSS)

### 4. Seção Hero

```html
<section id="hero">
    <div class="hero-content">
        <h1>Explore as Maravilhas do Brasil</h1>
        <p>...</p>
        <a href="#destinos" class="btn-hero">Conheça nossos destinos</a>
    </div>
</section>
```

**Por quê só um `<h1>`?** Boa prática de SEO e acessibilidade: deve haver apenas um `<h1>` por página (o título principal). Os outros títulos usam `<h2>`, `<h3>`, etc.

**Por quê `.btn-hero`?** Classe específica permite estilizar este botão diferente dos outros (maior, mais destacado).

### 5. Seção Destinos (Cards)

```html
<section id="destinos">
    <div class="container">
        <h2>Destinos em Destaque</h2>
        <div class="destinos-grid">
            <article class="destino-card">
                <img src="..." alt="...">
                <div class="card-content">
                    <h3>Fernando de Noronha</h3>
                    <p>...</p>
                    <a href="#contato" class="btn-card">Saiba mais</a>
                </div>
            </article>
        </div>
    </div>
</section>
```

**Por quê `<article>`?** Tag semântica para conteúdo independente e reutilizável. Perfeito para cards que poderiam ser usados em outras páginas.

**Por quê `alt` descritivo nas imagens?** 
- Acessibilidade: leitores de tela leem o `alt` para usuários cegos
- SEO: Google indexa o texto alternativo
- UX: Se a imagem não carregar, o texto aparece

**Estrutura do card**: Imagem no topo, conteúdo embaixo. Isso facilita o layout responsivo.

### 6. Seção Benefícios

```html
<section id="beneficios">
    <div class="beneficios-grid">
        <div class="beneficio-item">
            <div class="beneficio-icon">💰</div>
            <h3>Melhor Preço</h3>
            <p>...</p>
        </div>
    </div>
</section>
```

**Por quê emojis como ícones?** Simples, não requer imagens externas, funciona em todos os navegadores. Em produção, você poderia usar SVG ou font icons, mas para iniciantes, emojis são perfeitos.

### 7. Seção Depoimentos

```html
<section id="depoimentos">
    <div class="depoimentos-grid">
        <div class="depoimento-card">
            <p class="depoimento-texto">"..."</p>
            <p class="depoimento-autor">— Maria Silva, São Paulo</p>
        </div>
    </div>
</section>
```

**Por quê aspas no texto?** Convenção visual para depoimentos. O `<p>` com `font-style: italic` no CSS reforça que é uma citação.

### 8. Seção Contato

```html
<section id="contato">
    <a href="mailto:contato@descubraobrasil.com.br" class="btn-contato">Entre em contato</a>
</section>
```

**Por quê `mailto:`?** Link especial que abre o cliente de email padrão do usuário com o destinatário preenchido. Funciona sem JavaScript!

### 9. `<footer>` - Rodapé

```html
<footer>
    <div class="footer-content">
        <div class="footer-section">...</div>
    </div>
    <div class="footer-creditos">...</div>
    <div class="footer-copyright">...</div>
</footer>
```

**Por quê essa estrutura?** Organiza o footer em seções lógicas: informações da empresa, navegação, contato, créditos, copyright.

**Por quê `target="_blank" rel="noopener noreferrer"` nos links externos?**
- `target="_blank"`: Abre em nova aba
- `rel="noopener"`: Segurança - previne que a nova página acesse `window.opener`
- `rel="noreferrer"`: Não envia referrer (privacidade)

---

## 🎨 Estrutura do CSS (Blocos e Responsabilidades)

### 1. Reset CSS

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

**Por quê resetar margin e padding?** Navegadores têm estilos padrão diferentes. Resetar garante consistência.

**Por quê `box-sizing: border-box`?** 
- **Problema sem isso**: Se você define `width: 300px` e `padding: 20px`, o elemento fica com 340px (300 + 20 + 20)
- **Com `border-box`**: O padding é incluído nos 300px, então o elemento tem exatamente 300px
- **Resultado**: Cálculos de largura muito mais previsíveis!

**Erro comum**: Esquecer `box-sizing: border-box` e depois ficar quebrando a cabeça com overflow e elementos maiores que o esperado.

### 2. Variáveis CSS (`:root`)

```css
:root {
    --cor-primaria: #2c5f8d;
    --cor-secundaria: #4a90a4;
    --espacamento-pequeno: 1rem;
    --fonte-base: -apple-system, BlinkMacSystemFont, ...;
}
```

**Por quê variáveis CSS?**
- **Manutenção**: Mude a cor primária em um lugar, atualiza em toda a página
- **Consistência**: Garante que espaçamentos e cores sejam uniformes
- **Facilidade**: `var(--cor-primaria)` é mais legível que `#2c5f8d` espalhado pelo código

**Por quê `:root`?** Escopo global - as variáveis ficam disponíveis em qualquer lugar do CSS.

**System Fonts Stack**: `-apple-system, BlinkMacSystemFont, 'Segoe UI'...` usa a fonte nativa do sistema operacional. Mais rápido (não precisa baixar) e familiar ao usuário.

### 3. Container

```css
.container {
    max-width: var(--largura-maxima);
    margin: 0 auto;
    padding: 0 var(--espacamento-pequeno);
}
```

**Por quê `max-width`?** Em telas grandes, o conteúdo não fica esticado até as bordas (difícil de ler). Limita a largura máxima.

**Por quê `margin: 0 auto`?** Centraliza o container horizontalmente. `0` nas verticais, `auto` nas horizontais.

**Por quê `padding` lateral?** Em mobile, evita que o conteúdo encoste nas bordas da tela.

### 4. Header Sticky

```css
header {
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}
```

**Por quê `position: sticky`?** Header fica fixo no topo quando você rola a página. Melhor UX que `position: fixed` (não ocupa espaço no fluxo).

**Por quê `z-index: 100`?** Garante que o header fique acima de outros elementos quando rolar. Números altos = "mais na frente".

**Por quê `box-shadow`?** Sombra sutil separa visualmente o header do conteúdo (profundidade).

### 5. Navegação Flex

```css
nav ul {
    display: flex;
    gap: 1.5rem;
    flex-wrap: wrap;
}
```

**Por quê Flexbox?** Alinha itens horizontalmente de forma simples. `gap` adiciona espaço entre itens (melhor que margin em cada item).

**Por quê `flex-wrap: wrap`?** Em telas pequenas, os itens quebram para a linha de baixo ao invés de sair da tela.

### 6. Hero com Background Image

```css
#hero {
    background-image: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)),
                      url('...');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    min-height: 500px;
    display: flex;
    align-items: center;
    justify-content: center;
}
```

**Por quê `linear-gradient` sobre a imagem?** Overlay escuro aumenta contraste do texto branco sobre a imagem. `rgba(0, 0, 0, 0.4)` = preto com 40% de opacidade.

**Por quê `background-size: cover`?** Imagem cobre toda a área, mantendo proporção. Pode cortar partes, mas nunca deixa espaço vazio.

**Por quê `background-position: center`?** Centraliza a imagem (importante quando `cover` corta).

**Por quê `background-attachment: fixed`?** Efeito parallax - imagem fica fixa enquanto você rola. **CUIDADO**: Pode causar problemas de performance em mobile. Em produção, considere remover.

**Por quê `min-height: 500px`?** Garante altura mínima mesmo se o conteúdo for pequeno. Evita hero muito baixo.

**Por quê `display: flex` no hero?** Centraliza o conteúdo vertical e horizontalmente de forma simples.

### 7. Grid Mobile First

```css
.destinos-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: var(--espacamento-medio);
}
```

**Por quê `1fr` (1 coluna) primeiro?** Mobile First! Em telas pequenas, cards empilhados são mais legíveis.

**Por quê `gap`?** Espaçamento uniforme entre cards. Melhor que margin porque não precisa calcular margens negativas.

**O que é `1fr`?** "1 fração" - divide o espaço disponível igualmente. `repeat(3, 1fr)` = 3 colunas iguais.

### 8. Cards com Hover

```css
.destino-card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.destino-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 12px rgba(0, 0, 0, 0.15);
}
```

**Por quê `transition`?** Anima a mudança suavemente. Sem isso, o hover seria instantâneo (feio).

**Por quê `transform: translateY(-5px)`?** Move o card 5px para cima. `transform` é melhor que `margin` porque não afeta o layout (não empurra outros elementos).

**Por quê sombra maior no hover?** Dá sensação de elevação (profundidade). Feedback visual claro.

### 9. Botões Responsivos

```css
.btn-hero {
    display: inline-block;
    padding: 1rem 2rem;
    transition: background-color 0.3s ease, transform 0.2s ease;
}
```

**Por quê `display: inline-block`?** 
- `inline`: Não aceita width/height/padding vertical
- `block`: Ocupa toda a largura (não queremos isso)
- `inline-block`: Melhor dos dois mundos - aceita dimensões mas não ocupa toda a largura

**Por quê `padding` em vez de `width/height` fixos?** Botão se adapta ao conteúdo e fica responsivo automaticamente.

**Por quê `transition` em múltiplas propriedades?** Anima cor de fundo E movimento suavemente.

### 10. Hover e Focus (Acessibilidade)

```css
.btn-hero:hover,
.btn-hero:focus {
    background-color: #e67e22;
    outline: 3px solid rgba(255, 255, 255, 0.5);
    outline-offset: 2px;
}
```

**Por quê `:hover` E `:focus`?**
- `:hover`: Mouse sobre o elemento
- `:focus`: Elemento focado por teclado (Tab)
- **Acessibilidade**: Usuários de teclado precisam ver onde estão!

**Por quê `outline`?** Indica visualmente qual elemento está focado. **NUNCA remova outline sem substituir por algo equivalente!**

**Por quê `outline-offset`?** Espaça o outline do elemento (melhor visualmente).

### 11. Imagens Responsivas

```css
.destino-card img {
    width: 100%;
    height: 250px;
    object-fit: cover;
    display: block;
}
```

**Por quê `width: 100%`?** Imagem ocupa 100% da largura do card (responsivo).

**Por quê `height: 250px` fixa?** Garante altura uniforme em todos os cards (visual limpo).

**Por quê `object-fit: cover`?** Imagem cobre a área mantendo proporção. Pode cortar, mas nunca distorce.

**Por quê `display: block`?** Remove espaço embaixo da imagem (bug comum com `inline`).

---

## 📱 Responsividade: O que Muda em 768px e 1024px

### Mobile First (Padrão - até 767px)

- **Grids**: 1 coluna (cards empilhados)
- **Hero**: Título menor (2.5rem)
- **Footer**: 1 coluna
- **Navegação**: Pode quebrar linha (`flex-wrap: wrap`)

**Por quê começar mobile?**
- Maioria dos usuários acessa por mobile
- É mais fácil adicionar estilos para telas maiores do que remover
- Força você a priorizar conteúdo importante

### Breakpoint 768px (Tablets)

```css
@media (min-width: 768px) {
    .destinos-grid {
        grid-template-columns: repeat(3, 1fr);  /* 3 colunas */
    }
    .beneficios-grid {
        grid-template-columns: repeat(2, 1fr);  /* 2 colunas */
    }
    .depoimentos-grid {
        grid-template-columns: repeat(3, 1fr);   /* 3 colunas */
    }
    .footer-content {
        grid-template-columns: repeat(3, 1fr);  /* 3 colunas */
    }
    .hero-content h1 {
        font-size: 3.5rem;  /* Título maior */
    }
}
```

**Por quê 768px?** Tamanho comum de tablets em landscape. Ponto de virada onde 1 coluna fica muito espaçada.

**O que muda:**
- Cards de destinos: 1 coluna → 3 colunas
- Benefícios: 1 coluna → 2 colunas
- Depoimentos: 1 coluna → 3 colunas
- Footer: 1 coluna → 3 colunas
- Hero: Título aumenta

### Breakpoint 1024px (Desktop)

```css
@media (min-width: 1024px) {
    .hero-content h1 {
        font-size: 4rem;  /* Título ainda maior */
    }
    .beneficios-grid {
        grid-template-columns: repeat(3, 1fr);  /* 2 → 3 colunas */
    }
}
```

**Por quê 1024px?** Tamanho comum de laptops/desktops. Espaço suficiente para 3 colunas de benefícios.

**O que muda:**
- Benefícios: 2 colunas → 3 colunas (melhor aproveitamento do espaço)
- Hero: Título ainda maior (mais impacto visual)

---

## 🧩 Componentes Explicados

### Header (Sticky Navigation)

**Funcionalidade**: Fica fixo no topo ao rolar.

**Técnicas usadas**:
- `position: sticky` + `top: 0`
- `z-index` para ficar acima de outros elementos
- Flexbox para alinhar logo e navegação

**Por quê sticky em vez de fixed?** `sticky` só fica fixo quando necessário (quando rola). `fixed` sempre ocupa espaço.

### Hero (Banner Principal)

**Funcionalidade**: Primeira impressão impactante.

**Técnicas usadas**:
- Background image com overlay (gradient)
- Flexbox para centralizar conteúdo
- `text-shadow` para legibilidade
- `min-height` para garantir altura mínima

**Problema comum**: Hero muito baixo em mobile. `min-height` resolve.

### Cards de Destinos

**Funcionalidade**: Mostrar destinos de forma visual e organizada.

**Técnicas usadas**:
- CSS Grid para layout responsivo
- `object-fit: cover` para imagens uniformes
- `transform` no hover (performance melhor que margin)
- `box-shadow` para profundidade

**Por quê `overflow: hidden` no card?** Garante que `border-radius` funcione corretamente (imagem não vaza).

### Grids Responsivos

**Funcionalidade**: Organizar conteúdo em colunas que se adaptam.

**Técnicas usadas**:
- CSS Grid com `grid-template-columns`
- `gap` para espaçamento uniforme
- Media queries para mudar número de colunas

**Por quê Grid em vez de Flexbox?** Grid é melhor para layouts 2D (linhas E colunas). Flexbox é melhor para 1D (linha OU coluna).

### Botões

**Funcionalidade**: Chamadas para ação (CTAs).

**Técnicas usadas**:
- `display: inline-block` para tamanho flexível
- `padding` para área clicável adequada
- `transition` para animação suave
- `:hover` e `:focus` para feedback

**Por quê `padding` grande?** Área clicável maior = melhor UX (especialmente em mobile).

### Footer

**Funcionalidade**: Informações complementares e navegação.

**Técnicas usadas**:
- Grid para organizar seções
- `rgba()` para cores semi-transparentes
- `border-top` para separação visual

**Por quê cores semi-transparentes?** `rgba(255, 255, 255, 0.8)` = branco com 80% de opacidade. Mais suave visualmente.

---

## ✅ Boas Práticas Aplicadas

### 1. Semântica HTML
- ✅ Uso correto de `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`
- ✅ Hierarquia de títulos (`<h1>`, `<h2>`, `<h3>`)
- ✅ `<article>` para conteúdo independente
- ✅ Listas (`<ul>`, `<li>`) para navegação

### 2. Acessibilidade
- ✅ `alt` descritivo em todas as imagens
- ✅ `:focus` styles em todos os elementos interativos
- ✅ `outline` visível (não removido)
- ✅ `lang="pt-BR"` no HTML
- ✅ Contraste adequado (texto escuro sobre fundo claro)

### 3. Responsividade
- ✅ Mobile First approach
- ✅ Breakpoints bem definidos (768px, 1024px)
- ✅ Imagens responsivas (`width: 100%`)
- ✅ `flex-wrap` para evitar overflow
- ✅ `max-width` no container

### 4. Performance
- ✅ System fonts (não carrega fontes externas)
- ✅ Variáveis CSS (reutilização)
- ✅ `transform` em vez de `margin` (melhor performance)
- ⚠️ `background-attachment: fixed` pode ser pesado em mobile

### 5. Manutenibilidade
- ✅ Variáveis CSS para cores e espaçamentos
- ✅ Comentários organizados
- ✅ Código bem estruturado em seções
- ✅ Classes reutilizáveis (`.container`, `.btn-card`)

---

## 🚀 O que Melhorar no Futuro

### 1. Performance
- [ ] Remover `background-attachment: fixed` em mobile (usar media query)
- [ ] Adicionar `loading="lazy"` nas imagens
- [ ] Otimizar imagens (WebP, compressão)

### 2. Acessibilidade
- [ ] Adicionar `aria-label` em botões sem texto
- [ ] Adicionar `skip to main content` link
- [ ] Testar com leitor de tela (NVDA, JAWS)

### 3. Funcionalidades
- [ ] Adicionar menu hamburger para mobile
- [ ] Adicionar animação de scroll suave (`scroll-behavior: smooth`)
- [ ] Adicionar formulário de contato funcional

### 4. CSS Avançado
- [ ] Usar CSS Grid mais avançado (`grid-template-areas`)
- [ ] Adicionar animações com `@keyframes`
- [ ] Usar `clamp()` para tipografia fluida

### 5. Organização
- [ ] Separar CSS em módulos (header.css, hero.css, etc.)
- [ ] Usar metodologia BEM para nomes de classes
- [ ] Adicionar pré-processador (SASS/LESS)

---

## 📝 Propriedades CSS Explicadas (Modo Professor)

### `box-sizing: border-box`
**O que faz**: Inclui padding e border no cálculo da largura/altura total.

**Quando usar**: Sempre! Adicione no reset CSS.

**Erro comum**: Esquecer e depois ter elementos maiores que o esperado.

**Exemplo**:
```css
/* SEM box-sizing: border-box */
.caixa {
    width: 300px;
    padding: 20px;
    /* Largura total: 340px (300 + 20 + 20) */
}

/* COM box-sizing: border-box */
.caixa {
    width: 300px;
    padding: 20px;
    /* Largura total: 300px (padding incluído) */
}
```

### `object-fit: cover`
**O que faz**: A imagem cobre toda a área mantendo proporção (pode cortar).

**Quando usar**: Quando você quer que imagens tenham tamanho uniforme sem distorção.

**Erro comum**: Usar `width: 100%` e `height: 250px` sem `object-fit` → imagem distorce.

**Alternativas**:
- `contain`: Mostra imagem inteira (pode deixar espaço vazio)
- `fill`: Estica imagem (distorce)

### `transform: translateY(-5px)`
**O que faz**: Move elemento no eixo Y (vertical) sem afetar layout.

**Quando usar**: Para animações e hovers (melhor que `margin` ou `top`).

**Por quê melhor que margin?** `transform` não causa reflow (não recalcula layout). Mais performático!

**Erro comum**: Usar `margin-top: -5px` no hover → empurra outros elementos.

### `outline` e `outline-offset`
**O que faz**: `outline` desenha linha ao redor do elemento (foco). `outline-offset` espaça essa linha.

**Quando usar**: Sempre em elementos interativos (`:focus`).

**Erro comum**: Remover `outline` sem substituir → inacessível para teclado.

**Por quê não `border`?** `outline` não ocupa espaço (não afeta layout). `border` sim.

### `gap` (Grid/Flexbox)
**O que faz**: Adiciona espaço uniforme entre itens do grid/flex.

**Quando usar**: Sempre que usar Grid ou Flexbox com múltiplos itens.

**Erro comum**: Usar `margin` em cada item → precisa calcular margens negativas no container.

**Vantagem**: `gap` é mais simples e não precisa de cálculos.

### `position: sticky`
**O que faz**: Elemento fica fixo quando rola até certa posição.

**Quando usar**: Headers, sidebars, tabelas com cabeçalho fixo.

**Erro comum**: Confundir com `fixed` (que sempre fica fixo).

**Diferença**:
- `sticky`: Fica fixo só quando necessário
- `fixed`: Sempre fixo (não ocupa espaço no fluxo)

### `z-index`
**O que faz**: Controla ordem de empilhamento (qual elemento fica na frente).

**Quando usar**: Quando elementos se sobrepõem.

**Erro comum**: Usar números muito altos desnecessariamente (ex: `z-index: 9999`).

**Regra**: Use o menor número possível. `z-index: 100` já é suficiente na maioria dos casos.

### `rgba()` vs `opacity`
**O que faz**: Ambos controlam transparência, mas de formas diferentes.

**Quando usar `rgba()`**: Quando quer transparência só na cor (não no elemento inteiro).

**Quando usar `opacity`**: Quando quer transparência no elemento inteiro (incluindo filhos).

**Erro comum**: Usar `opacity: 0.8` quando só quer cor transparente → filhos também ficam transparentes.

**Exemplo**:
```css
/* rgba - só a cor fica transparente */
.texto {
    color: rgba(255, 255, 255, 0.8);  /* Texto branco 80% opaco */
}

/* opacity - elemento inteiro fica transparente */
.caixa {
    opacity: 0.8;  /* Tudo dentro fica 80% opaco (texto, bordas, etc) */
}
```

### `min-height` vs `height`
**O que faz**: `min-height` define altura mínima (pode crescer). `height` define altura fixa.

**Quando usar `min-height`**: Quando conteúdo pode variar (ex: hero com texto dinâmico).

**Quando usar `height`**: Quando altura deve ser exata (ex: imagens uniformes).

**Erro comum**: Usar `height: 500px` no hero → se texto for maior, vaza.

### `text-shadow`
**O que faz**: Adiciona sombra ao texto (melhora legibilidade sobre imagens).

**Quando usar**: Texto sobre imagens ou fundos com pouco contraste.

**Erro comum**: Sombra muito forte → texto fica difícil de ler.

**Exemplo**:
```css
/* Sombra sutil (boa) */
text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);

/* Sombra muito forte (ruim) */
text-shadow: 5px 5px 10px rgba(0, 0, 0, 1);
```

---

## 🎓 Conclusão

Este projeto demonstra **fundamentos sólidos** de HTML/CSS:

1. **Estrutura semântica** facilita manutenção e SEO
2. **Mobile First** garante experiência em todos os dispositivos
3. **Variáveis CSS** tornam o código mais manutenível
4. **Acessibilidade** não é opcional - é essencial
5. **Comentários** ajudam você e outros desenvolvedores

**Próximos passos**:
- Pratique criando variações deste layout
- Experimente adicionar mais seções
- Teste em diferentes dispositivos
- Leia documentação oficial (MDN Web Docs)

**Lembre-se**: Código limpo e bem comentado é código profissional! 🚀
