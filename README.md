# VitalCare Fisioterapia - Landing Page Moderna

Uma landing page profissional, responsiva e moderna para uma clínica de fisioterapia, desenvolvida com **HTML5 semântico**, **CSS3 organizado** e **JavaScript puro** (sem frameworks).

## 📋 Índice

- [Características](#características)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Como Usar](#como-usar)
- [Deployment no GitHub Pages](#deployment-no-github-pages)
- [Boas Práticas Implementadas](#boas-práticas-implementadas)
- [Personalização](#personalização)
- [Suporte a Navegadores](#suporte-a-navegadores)
- [Performance](#performance)
- [Acessibilidade](#acessibilidade)

---

## ✨ Características

### Design
- ✅ Design moderno e profissional
- ✅ Paleta de cores transmitindo confiança e saúde
- ✅ Layout responsivo (mobile-first)
- ✅ Animações suaves e elegantes
- ✅ Tipografia profissional (Google Fonts)

### Funcionalidades
- ✅ Menu móvel responsivo com hamburger
- ✅ Scroll suave entre seções
- ✅ Animações ao scroll (Intersection Observer)
- ✅ Formulário de contato com validação
- ✅ Header com auto-hide ao scroll
- ✅ Links de redes sociais
- ✅ Otimização para SEO

### Seções Incluídas
1. **Hero Section** - Headline atrativo com CTA
2. **Sobre a Clínica** - Apresentação profissional
3. **Especialidades** - 6 cards com serviços
4. **Benefícios** - 6 items destacando diferenciais
5. **Depoimentos** - 3 testimoniais fictícios
6. **CTA Section** - Chamada para ação destacada
7. **Contato** - Informações + Formulário
8. **Footer** - Links rápidos e redes sociais

---

## 📁 Estrutura do Projeto

```
landing-page-fisioterapia/
│
├── index.html                 # Arquivo HTML principal
├── css/
│   └── style.css             # Estilos CSS organizados
├── js/
│   └── script.js             # JavaScript puro
├── assets/
│   └── img/                  # Pasta para imagens
├── .gitignore                # Arquivo Git ignore
├── README.md                 # Este arquivo
└── LICENSE                   # Licença do projeto
```

---

## 🚀 Como Usar

### 1. Pré-requisitos
- Um navegador moderno (Chrome, Firefox, Safari, Edge)
- (Opcional) Git para versionamento
- (Opcional) Node.js para desenvolvimento local

### 2. Instalação Local

```bash
# Clonar o repositório (se estiver no GitHub)
git clone https://github.com/seu-usuario/landing-page-fisioterapia.git

# Navegar para a pasta
cd landing-page-fisioterapia

# Abrir no navegador (Windows)
start index.html

# Ou no macOS
open index.html

# Ou no Linux
xdg-open index.html
```

### 3. Com Servidor Local (Recomendado)

**Python 3:**
```bash
python -m http.server 8000
# Abrir: http://localhost:8000
```

**Python 2:**
```bash
python -m SimpleHTTPServer 8000
```

**Node.js (Live Server):**
```bash
npm install -g live-server
live-server
```

---

## 🌐 Deployment no GitHub Pages

### Passo a Passo

1. **Criar repositório GitHub**
   - Ir para https://github.com/new
   - Nome: `landing-page-fisioterapia`
   - Marcar "Add a README file"
   - Criar repositório

2. **Fazer upload dos arquivos**
   ```bash
   git init
   git add .
   git commit -m "Inicial commit - landing page fisioterapia"
   git branch -M main
   git remote add origin https://github.com/seu-usuario/landing-page-fisioterapia.git
   git push -u origin main
   ```

3. **Ativar GitHub Pages**
   - Ir para Settings do repositório
   - Selecionar "Pages" no menu lateral
   - Source: Branch `main`
   - Clicar em "Save"

4. **Acessar a página**
   - URL: `https://seu-usuario.github.io/landing-page-fisioterapia/`
   - Pode levar 5-10 minutos para ativar

---

## 💡 Boas Práticas Implementadas

### HTML Semântico
- ✅ Estrutura semântica com `<header>`, `<main>`, `<section>`, `<footer>`
- ✅ Tags ARIA para acessibilidade
- ✅ Meta tags completas (SEO, Open Graph)
- ✅ Hierarquia correta de headings (H1, H2, H3)
- ✅ Alt em imagens SVG
- ✅ Links com `rel="noopener noreferrer"`

### CSS Organizado
- ✅ Variáveis CSS para manutenção
- ✅ Mobile-first approach
- ✅ Classes reutilizáveis
- ✅ Comentários organizados
- ✅ Transições suaves
- ✅ Sombras consistentes

### JavaScript Limpo
- ✅ Função modular e reutilizável
- ✅ Validação robusta de formulário
- ✅ Event listeners bem organizados
- ✅ Sem dependências externas
- ✅ Comments explicativos
- ✅ Performance otimizada

### Performance
- ✅ CSS inline para critical path
- ✅ Lazy loading com Intersection Observer
- ✅ Debounce e Throttle para scroll events
- ✅ Otimização de animações
- ✅ Prefetch de recursos

### Acessibilidade
- ✅ Textos alt em imagens
- ✅ Labels associadas em formulário
- ✅ Skip to main link
- ✅ Contrast de cores WCAG AA
- ✅ Navegação com teclado
- ✅ ARIA attributes quando necessário

### SEO
- ✅ Meta description
- ✅ Open Graph tags
- ✅ Twitter Card
- ✅ Structured data (Schema.org ready)
- ✅ Sitemap ready
- ✅ robots.txt ready

---

## 🎨 Personalização

### Cores
Editar as variáveis CSS em `css/style.css`:

```css
:root {
    --color-primary: #1E4D8B;      /* Azul principal */
    --color-secondary: #3FA796;    /* Verde secundário */
    --color-white: #FFFFFF;
    /* ... mais cores */
}
```

### Textos
Editar o conteúdo no `index.html`:
- Trocar "VitalCare" pelo nome da clínica
- Atualizar especialidades
- Personalizar depoimentos
- Editar informações de contato

### Imagens
1. Substituir SVGs por imagens reais (PNG, WEBP)
2. Adicionar imagens em `assets/img/`
3. Atualizar tags `<img>` com caminhos corretos
4. Sempre adicionar `alt` descritivos

### Domínio Personalizado
Para usar domínio personalizado no GitHub Pages:
1. Adquirir domínio (GoDaddy, Namecheap, etc)
2. Configurar DNS records apontando para GitHub
3. Adicionar `CNAME` file no repositório
4. Atualizar URL nos meta tags

---

## 🌍 Suporte a Navegadores

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile (iOS Safari 14+, Chrome Mobile)

---

## ⚡ Performance

### Métricas Esperadas
- **Lighthouse Score**: 95+
- **Performance**: 90+
- **Accessibility**: 95+
- **SEO**: 100
- **Best Practices**: 90+

### Otimizações
- CSS crítico inline
- Lazy loading de imagens
- Compressão de assets
- Cache busting
- Minificação (em produção)

---

## ♿ Acessibilidade

### Recursos
- Navegação com teclado (Tab, Enter, Escape)
- Screen reader friendly
- Alto contraste entre texto e fundo
- Botões e links com tamanho adequado
- Feedback visual em interações

### Teste de Acessibilidade
```bash
# Usar ferramentas:
# - Lighthouse (Chrome DevTools)
# - WAVE (Web Accessibility Evaluation Tool)
# - Axe DevTools
# - NVDA (screen reader)
```

---

## 📝 Conteúdo Fictício

Este projeto utiliza conteúdo fictício para demonstração:
- Nome: **VitalCare Fisioterapia**
- Telefone: **(11) 3333-4444**
- Email: **contato@vitalcare.com.br**
- Endereço: **Avenida Paulista, 1000 - São Paulo**

**Lembre-se de atualizar com dados reais antes de publicar!**

---

## 🔒 Segurança

- ✅ Validação de formulário no cliente
- ✅ Sanitização de inputs
- ✅ HTTPS recomendado
- ✅ CSRF protection ready
- ✅ CSP headers ready
- ✅ No inline scripts (tudo separado)

---

## 📊 Monitoramento

Recomenda-se adicionar:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>

<!-- Sentry para erro tracking -->
<script src="https://cdn.ravenjs.com/..."></script>
```

---

## 🐛 Solução de Problemas

### Menu mobile não fecha
```javascript
// Adicionar ao script.js
navLinks.forEach(link => {
    link.addEventListener('click', () => {
        menuToggle.classList.remove('active');
        navMenu.classList.remove('active');
    });
});
```

### Formulário não valida
- Verificar console do navegador (F12)
- Verificar nomes dos campos
- Testar em different browsers

### Animações lentas
- Reduzir `--transition-slow` em CSS
- Verificar `animation-duration`
- Desabilitar em devices com baixo desempenho

---

## 📚 Recursos Úteis

- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS-Tricks](https://css-tricks.com/)
- [Web.dev](https://web.dev/)
- [WCAG Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [GitHub Pages Docs](https://pages.github.com/)

---

## 📄 Licença

Este projeto é distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Para reportar bugs ou sugerir melhorias:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

## 👨‍💼 Autor

Desenvolvido com ❤️ para profissionais de saúde e clínicas.

---

## 📞 Suporte

Para dúvidas ou suporte:
- 📧 Email: suporte@vitalcare.com.br
- 📱 Whatsapp: (11) 9999-9999
- 🌐 Website: https://seu-dominio.com

---

## 🎯 Roadmap

- [ ] Integração com WhatsApp API
- [ ] Blog/Artigos
- [ ] Agendamento online integrado
- [ ] Área de pacientes
- [ ] Progressive Web App (PWA)
- [ ] Multi-idioma (EN, ES)
- [ ] Dark mode

---

**Versão**: 1.0.0  
**Última atualização**: Maio 2024  
**Status**: ✅ Pronto para produção
