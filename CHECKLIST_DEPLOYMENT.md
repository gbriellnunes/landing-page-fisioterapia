# ✅ Checklist de Deployment - VitalCare Fisioterapia

## 🎯 Antes de Publicar no GitHub Pages

### 1. Conteúdo e Personalização ✓
- [ ] Nome da clínica atualizado
- [ ] Logo substituído ou texto atualizado
- [ ] Telefone e email corretos
- [ ] Endereço correto
- [ ] Horário de funcionamento correto
- [ ] Links de redes sociais atualizados
- [ ] Especialidades personalizadas
- [ ] Depoimentos personalizados
- [ ] Benefícios personalizados
- [ ] Textos em português-BR corretos

### 2. Meta Tags e SEO ✓
- [ ] `<title>` personalizando
- [ ] `<meta name="description">` atualizado
- [ ] `<meta property="og:title">` atualizado
- [ ] `<meta property="og:description">` atualizado
- [ ] `<meta property="og:image">` configurado
- [ ] `<link rel="canonical">` atualizado
- [ ] sitemap.xml com URLs corretas
- [ ] robots.txt configurado

### 3. Links e URLs ✓
- [ ] Todos os links internos funcionando
- [ ] Links de email corretos (mailto:)
- [ ] Links de telefone corretos (tel:)
- [ ] Links de redes sociais corretos
- [ ] Sem links quebrados (404)

### 4. Imagens ✓
- [ ] SVGs funcionando corretamente
- [ ] Alt text em todas as imagens
- [ ] Imagens com tamanho adequado
- [ ] Imagens otimizadas para web
- [ ] Sem imagens faltando

### 5. Formulário ✓
- [ ] Validação funcionando
- [ ] Mensagem de sucesso aparecendo
- [ ] Mensagens de erro corretas
- [ ] Campo de consentimento presente
- [ ] Labels associadas corretamente

### 6. Funcionalidades JavaScript ✓
- [ ] Menu mobile funcionando
- [ ] Scroll suave funcionando
- [ ] Animações ao scroll
- [ ] Header hide/show ao scroll
- [ ] Sem erros no console (F12)
- [ ] No console não aparecer "undefined"

### 7. Responsividade ✓
- [ ] Testar em mobile (375px)
- [ ] Testar em tablet (768px)
- [ ] Testar em desktop (1024px+)
- [ ] Testar em landscape
- [ ] Sem scroll horizontal
- [ ] Menu mobile ativo em <= 768px
- [ ] Imagens redimensionando corretamente

### 8. Navegadores ✓
- [ ] Testar no Chrome
- [ ] Testar no Firefox
- [ ] Testar no Safari
- [ ] Testar no Edge
- [ ] Testar em iPhone (Safari)
- [ ] Testar em Android (Chrome)

### 9. Performance ✓
- [ ] Page load < 3 segundos
- [ ] Lighthouse score > 90
- [ ] Sem assets não utilizados
- [ ] CSS e JS minificados (opcional)
- [ ] Imagens otimizadas

### 10. Acessibilidade ✓
- [ ] Contraste de cores adequado
- [ ] Navegação com teclado funcional
- [ ] Focus indicator visível
- [ ] Teste com screen reader
- [ ] Teste WAVE ou Axe DevTools

### 11. Segurança ✓
- [ ] Sem dados sensíveis no código
- [ ] Validação no cliente presente
- [ ] Sem console.log() de dados sensíveis
- [ ] Links externos com rel="noopener noreferrer"
- [ ] Sem token ou chaves expostas

### 12. Analytics ✓
- [ ] Google Analytics configurado (opcional)
- [ ] Pixel de tracking removido/configurado
- [ ] Sem erros de tracking

### 13. Configurações GitHub ✓
- [ ] Repositório criado
- [ ] Arquivo .gitignore adicionado
- [ ] README.md completo
- [ ] LICENSE adicionado
- [ ] _config.yml configurado
- [ ] Branch main ou master pronta

### 14. Deploy Checklist ✓
- [ ] Fazer commit de todas as mudanças
- [ ] Mensagem de commit descritiva
- [ ] Push para main/master
- [ ] Verificar GitHub Pages Settings
- [ ] Source definido para main
- [ ] HTTPS habilitado
- [ ] Aguardar 5-10 minutos

### 15. Após Deploy ✓
- [ ] Acessar URL do GitHub Pages
- [ ] Testar todas as funcionalidades
- [ ] Verificar console no navegador
- [ ] Testar formulário
- [ ] Validar com PageSpeed Insights
- [ ] Testar em dispositivos reais

---

## 🔧 Comandos Úteis

### Git
```bash
# Inicializar repositório
git init

# Adicionar todos os arquivos
git add .

# Commit
git commit -m "Inicial commit - landing page fisioterapia"

# Criar branch main (se não existir)
git branch -M main

# Adicionar remote
git remote add origin https://github.com/seu-usuario/seu-repo.git

# Push
git push -u origin main

# Ver status
git status

# Ver log
git log --oneline
```

### Validação
```bash
# Validar HTML
curl -H "Content-Type: text/html; charset=utf-8" \
     --data-binary @index.html \
     https://validator.w3.org/check

# Testar Performance
# Abra em: https://pagespeed.web.dev/

# Testar Acessibilidade
# Abra em: https://www.webaim.org/tools/wave/
```

---

## 📋 URLs para Bookmark

### Ferramentas
- [GitHub Pages](https://pages.github.com/)
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)
- [WAVE](https://wave.webaim.org/)
- [W3C HTML Validator](https://validator.w3.org/)
- [Web.dev](https://web.dev/)

### Referência
- [MDN Docs](https://developer.mozilla.org/)
- [CSS-Tricks](https://css-tricks.com/)
- [GitHub Docs](https://docs.github.com/)

---

## 🚀 Pós-Deployment

### Próximos Passos
- [ ] Adicionar domínio personalizado (CNAME)
- [ ] Configurar email para formulário
- [ ] Integrar com WhatsApp API (opcional)
- [ ] Adicionar Google Analytics
- [ ] Adicionar Google Search Console
- [ ] Registrar no Google My Business
- [ ] Criar sitemap.xml final
- [ ] Submeter robots.txt

### Melhorias Futuras
- [ ] Blog/Artigos
- [ ] Agendamento online
- [ ] Área do paciente
- [ ] Chat ao vivo
- [ ] PWA (Progressive Web App)
- [ ] Multi-idioma
- [ ] Dark mode
- [ ] API de integração

---

## ❌ Problemas Comuns

### Menu não fecha no mobile
**Solução**: Verificar se o JavaScript está carregando corretamente
```bash
# No console (F12), digite:
console.log(document.getElementById('menuToggle'));
# Deve retornar o elemento, não null
```

### Estilos não carregam
**Solução**: Verificar path do CSS
```html
<!-- Errado: -->
<link rel="stylesheet" href="./css/style.css">

<!-- Certo: -->
<link rel="stylesheet" href="css/style.css">
```

### Formulário não valida
**Solução**: Verificar console e nomes dos campos
```bash
# Abrir console (F12)
# Verificar se há erros
# Verificar se os campos têm name="" corretos
```

### Animações lentas em mobile
**Solução**: Reduzir transições ou desabilitar
```css
@media (max-width: 768px) {
    * {
        animation-duration: 200ms !important;
        transition-duration: 100ms !important;
    }
}
```

---

## 📞 Suporte

Se encontrar problemas:
1. Verificar console do navegador (F12 > Console)
2. Testar em outro navegador
3. Limpar cache (Ctrl+Shift+Del)
4. Verificar arquivo `.gitignore`
5. Abrir issue no GitHub

---

## ✨ Dicas Importantes

✅ **FAZER**:
- Fazer backups regulares
- Testar em múltiplos dispositivos
- Atualizar SEO periodicamente
- Monitorar performance
- Coletar feedback de usuários

❌ **NÃO FAZER**:
- Não publicar com dados fictícios da clínica
- Não deixar console.log() em produção
- Não usar imagens de muito baixa qualidade
- Não esquecer de HTTPS
- Não deixar links quebrados

---

## 📊 Métricas Desejadas

- **Lighthouse Score**: ⭐⭐⭐⭐⭐ 95+
- **Core Web Vitals**: Bom
- **Mobile Friendly**: Sim
- **Acessibilidade**: WCAG AA
- **Performance**: > 85
- **SEO**: 100

---

**Data de Última Atualização**: Maio 2024

✅ **Projeto pronto para deploy!**
