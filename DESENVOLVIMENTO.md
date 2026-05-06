# Guia de Desenvolvimento - VitalCare Fisioterapia

## 🚀 Quick Start

```bash
# Abrir em servidor local
python -m http.server 8000
# Ou
live-server
```

Acesse: `http://localhost:8000`

---

## 📝 Guia de Personalização

### 1. Informações da Clínica

**Arquivo**: `index.html`

```html
<!-- Atualizar em múltiplos locais: -->
<title>VitalCare Fisioterapia | Clínica Moderna em São Paulo</title>
<meta property="og:title" content="VitalCare Fisioterapia - Clínica Moderna">
<h1 class="hero-title">Sua Saúde é Nossa Prioridade</h1>
```

### 2. Cores Personalizadas

**Arquivo**: `css/style.css`

```css
:root {
    --color-primary: #1E4D8B;      /* Trocar para sua cor primária */
    --color-secondary: #3FA796;    /* Trocar para sua cor secundária */
    /* ... demais cores */
}
```

**Paletas Sugeridas**:
- **Azul + Verde**: Confiança + Saúde (atual)
- **Azul + Cinza**: Profissionalismo + Modernidade
- **Verde + Branco**: Natureza + Limpeza

### 3. Logo e Identidade Visual

Substituir texto do logo por imagem:

```html
<!-- Atual (texto): -->
<a href="#" class="logo-link">
    <span class="logo-text">VitalCare</span>
    <span class="logo-icon">+</span>
</a>

<!-- Novo (imagem): -->
<a href="#" class="logo-link">
    <img src="assets/img/logo.png" alt="VitalCare Logo" width="150" height="50">
</a>
```

### 4. Adicionar Imagens Reais

```html
<!-- SVG (atual) -->
<svg viewBox="0 0 400 400" xmlns="http://www.w3.org/2000/svg">
    <!-- ... svg content ... -->
</svg>

<!-- Imagem (novo) -->
<img 
    src="assets/img/hero-image.jpg" 
    alt="Fisioterapeuta atendendo paciente"
    loading="lazy"
    width="400"
    height="300"
>
```

### 5. Conteúdo das Especialidades

**Arquivo**: `index.html` (seção Specialities)

```html
<article class="specialty-card">
    <div class="specialty-icon"><!-- SVG icon --></div>
    <h3>Fisioterapia Ortopédica</h3>
    <p>Descrição do serviço...</p>
</article>
```

### 6. Atualizar Depoimentos

```html
<article class="testimonial-card">
    <div class="testimonial-header">
        <div class="testimonial-avatar"><!-- Gradiente --></div>
        <div class="testimonial-info">
            <h4>Marina Silva</h4>
            <p class="testimonial-role">Paciente</p>
        </div>
    </div>
    <p class="testimonial-text">"Texto do depoimento..."</p>
</article>
```

### 7. Informações de Contato

```html
<!-- Telefone -->
<a href="tel:+551133334444">(11) 3333-4444</a>

<!-- Email -->
<a href="mailto:contato@vitalcare.com.br">contato@vitalcare.com.br</a>

<!-- Endereço -->
<address>
    Avenida Paulista, 1000 - Salas 1500/1510<br>
    Bela Vista, São Paulo - SP
</address>
```

---

## 🔧 Funcionalidades JavaScript

### Menu Mobile

```javascript
// Automático - não requer configuração
// Controlado em: js/script.js (setupMobileMenu)
```

### Scroll Suave

```javascript
// Automático para:
// - Links com href="#section"
// - Botões com data-action="scroll" data-target="#section"
```

### Formulário de Contato

```javascript
// Validação automática em tempo real
// Campos validados:
// - Nome (mín. 3 caracteres)
// - Email (formato válido)
// - Telefone (formato brasileiro)
// - Especialidade (obrigatória)
// - Mensagem (mín. 10 caracteres)
// - Consentimento (obrigatório)
```

### Animações ao Scroll

```javascript
// Automático via Intersection Observer
// Classes aplicadas:
// - .fade-in
// - .scale-in
// - animation-delay aleatório
```

---

## 📊 SEO Checklist

- [ ] `<title>` único e descritivo
- [ ] `<meta name="description">` (150-160 caracteres)
- [ ] `<meta property="og:*">` tags
- [ ] `<meta name="twitter:*">` tags
- [ ] `<link rel="canonical">`
- [ ] H1 único por página
- [ ] H2, H3 em hierarquia correta
- [ ] `alt` em todas as imagens
- [ ] `robots.txt` configurado
- [ ] `sitemap.xml` atualizado
- [ ] Mobile-friendly design
- [ ] Page speed otimizado
- [ ] Schema.org markup (se aplicável)

---

## ♿ Acessibilidade Checklist

- [ ] Contraste de cores (WCAG AA)
- [ ] Links com texto descritivo
- [ ] Imagens com alt text
- [ ] Formulário com `<label>` associado
- [ ] ARIA attributes onde necessário
- [ ] Navegação com teclado funcional
- [ ] Focus indicator visível
- [ ] Sem conteúdo apenas visual
- [ ] Teste com screen reader

---

## 📱 Responsive Design

### Breakpoints

```css
/* Mobile First */
0px - 480px   /* Smartphones */
481px - 768px /* Tablets */
769px - 1024px /* Laptops */
1025px+       /* Desktops grandes */
```

### Testar em:

```bash
# Chrome DevTools
- iPhone SE (375px)
- iPhone 12 (390px)
- iPad (768px)
- iPad Pro (1024px)

# Ferramentas Online
- Responsively App
- BrowserStack
- LambdaTest
```

---

## 🚀 Performance Otimizações

### Antes de Deploy

1. **Minificar CSS e JS** (em produção)
   ```bash
   # CSS
   cssnano style.css -o style.min.css
   
   # JavaScript
   terser script.js -o script.min.js
   ```

2. **Otimizar Imagens**
   ```bash
   # WEBP
   cwebp image.jpg -o image.webp
   
   # Comprimir
   imagemin *.jpg --out-dir=dist
   ```

3. **Validar HTML**
   ```
   https://validator.w3.org/
   ```

4. **Testar Performance**
   ```
   https://web.dev/measure/
   https://pagespeed.web.dev/
   ```

---

## 🐛 Debug Mode

Ativar debug:
```javascript
// Em js/script.js
const DEBUG = true; // Trocar para false em produção
```

---

## 🔐 Segurança

### Antes de Deploy

- [ ] Remover dados sensíveis
- [ ] Atualizar URLs meta tags
- [ ] Validar HTTPS
- [ ] Testar formulário
- [ ] Verificar console errors
- [ ] Testar em múltiplos navegadores
- [ ] Verificar mobile experience

---

## 📈 Analytics

Adicionar Google Analytics:

```html
<!-- No final de index.html, antes de </body> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

---

## 🔗 Links Importantes

- [MDN Web Docs](https://developer.mozilla.org/)
- [Web.dev - Google](https://web.dev/)
- [CSS-Tricks](https://css-tricks.com/)
- [GitHub Pages Docs](https://pages.github.com/)
- [WCAG Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [Schema.org](https://schema.org/)

---

## 💬 Suporte

Para dúvidas ou problemas:
1. Verificar console (F12)
2. Testar em diferentes navegadores
3. Consultar documentação
4. Abrir issue no GitHub

---

**Última atualização**: Maio 2024
