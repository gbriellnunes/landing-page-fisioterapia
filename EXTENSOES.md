# 🎯 Extensões e Melhorias Recomendadas

## 1. Integração com WhatsApp

### Botão Flutuante de WhatsApp
```html
<!-- Adicionar antes de </body> em index.html -->
<a href="https://wa.me/551199999999?text=Olá,%20gostaria%20de%20agendar%20uma%20sessão!" 
   class="whatsapp-button" 
   target="_blank" 
   rel="noopener noreferrer"
   aria-label="Enviar mensagem no WhatsApp">
   <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" fill="white">
      <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.67-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.076 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421-7.403h-.004a6.963 6.963 0 00-6.941 6.947 6.96 6.96 0 001.027 3.436l-1.091 3.98 4.077-1.069a6.95 6.95 0 003.327.891h.005c3.834 0 6.946-3.111 6.946-6.945 0-1.858-.719-3.603-2.027-4.913-1.308-1.31-3.054-2.032-4.913-2.032z"/>
   </svg>
   <span>WhatsApp</span>
</a>
```

### CSS para o Botão
```css
.whatsapp-button {
   position: fixed;
   bottom: 20px;
   right: 20px;
   background: #25D366;
   color: white;
   padding: 15px 20px;
   border-radius: 50px;
   text-decoration: none;
   display: flex;
   align-items: center;
   gap: 10px;
   z-index: 999;
   transition: all 0.3s ease;
   box-shadow: 0 4px 12px rgba(37, 211, 102, 0.3);
}

.whatsapp-button:hover {
   background: #20ba5a;
   transform: scale(1.1);
   box-shadow: 0 6px 20px rgba(37, 211, 102, 0.4);
}

.whatsapp-button svg {
   width: 24px;
   height: 24px;
}

@media (max-width: 480px) {
   .whatsapp-button span {
      display: none;
   }
   
   .whatsapp-button {
      width: 50px;
      height: 50px;
      padding: 0;
      justify-content: center;
   }
}
```

---

## 2. Agendamento com Calendário Simples

### Exemplo com Calendly
```html
<!-- Adicionar iframe em seção de agendamento -->
<iframe src="https://calendly.com/seu-email" width="100%" height="600"></iframe>
```

### Ou com Typeform
```html
<script src="https://embed.typeform.com/next/embed.js"></script>
<div data-tf-widget="seu-form-id" style="width:100%;height:500px;"></div>
```

---

## 3. Blog/Artigos

### Estrutura de Pasta
```
blog/
├── index.html
├── css/blog.css
├── artigos/
│   ├── artigo-1.html
│   ├── artigo-2.html
│   └── artigo-3.html
└── categorias/
    ├── dicas.html
    └── ciencia.html
```

### Card de Artigo
```html
<article class="blog-card">
   <img src="assets/img/artigo-thumb.jpg" alt="Título do artigo">
   <div class="blog-content">
      <span class="category">Dicas</span>
      <h3><a href="blog/artigos/artigo-1.html">Título do Artigo</a></h3>
      <p>Resumo breve do conteúdo...</p>
      <div class="blog-meta">
         <span class="author">Por Dra. Fernanda</span>
         <span class="date">12 de Maio de 2024</span>
      </div>
   </div>
</article>
```

---

## 4. Live Chat

### Exemplo com Drift
```html
<!-- Adicionar antes de </body> -->
<script>
   "use_strict";

   var drift = drift || [];
   !function() {
     var t = window.driftt = window.drift = window.drift || [], e = {}, o = Math.random;
     function n(e){t.push(e)}
     n.identify=function(t){e.identify=t},n.config=function(t){e.config=t},
     function(){
       var t = document.createElement("script");
       t.setAttribute("src","https://js.driftt.com/include/YOUR_ORG_ID/ORGANIZATION_ID.js");
       document.body.appendChild(t);
     }()
   }();
   drift.SNIPPET_VERSION = '0.3.1';
   drift.config({
      locale: 'pt-BR'
   });
</script>
```

### Ou com Zendesk
```html
<!-- Zendesk Chat -->
<script id="ze-snippet" src="https://static.zdassets.com/ekr/snippet.js?key=YOUR_KEY"> </script>
```

---

## 5. Cookies e GDPR

### Banner de Cookies Simples
```html
<div id="cookieBanner" class="cookie-banner">
   <div class="cookie-content">
      <p>Usamos cookies para melhorar sua experiência. Ao continuar navegando, você concorda com nossa <a href="#">Política de Cookies</a>.</p>
      <div class="cookie-buttons">
         <button id="acceptCookies" class="btn btn-primary">Aceitar</button>
         <button id="rejectCookies" class="btn btn-secondary">Rejeitar</button>
      </div>
   </div>
</div>
```

### JavaScript para Cookies
```javascript
const cookieBanner = document.getElementById('cookieBanner');
const acceptBtn = document.getElementById('acceptCookies');
const rejectBtn = document.getElementById('rejectCookies');

// Verificar se já aceitou
if (!localStorage.getItem('cookiesAccepted')) {
   cookieBanner.style.display = 'block';
}

acceptBtn.addEventListener('click', () => {
   localStorage.setItem('cookiesAccepted', 'true');
   // Ativar Google Analytics aqui
   cookieBanner.style.display = 'none';
});

rejectBtn.addEventListener('click', () => {
   localStorage.setItem('cookiesAccepted', 'false');
   cookieBanner.style.display = 'none';
});
```

### CSS para Banner
```css
.cookie-banner {
   position: fixed;
   bottom: 0;
   left: 0;
   right: 0;
   background: rgba(0, 0, 0, 0.95);
   color: white;
   padding: 20px;
   z-index: 9999;
   animation: slideUp 0.3s ease;
}

@keyframes slideUp {
   from { transform: translateY(100%); }
   to { transform: translateY(0); }
}

.cookie-content {
   max-width: 1200px;
   margin: 0 auto;
   display: flex;
   justify-content: space-between;
   align-items: center;
   gap: 20px;
}

@media (max-width: 768px) {
   .cookie-content {
      flex-direction: column;
      align-items: flex-start;
   }
}
```

---

## 6. Dark Mode

### Toggle de Dark Mode
```html
<button id="darkModeToggle" aria-label="Alternar modo escuro">
   <svg class="sun-icon" viewBox="0 0 24 24"><!-- Sun icon SVG --></svg>
   <svg class="moon-icon" viewBox="0 0 24 24"><!-- Moon icon SVG --></svg>
</button>
```

### JavaScript
```javascript
const darkModeToggle = document.getElementById('darkModeToggle');
const htmlElement = document.documentElement;

// Verificar preferência
const isDarkMode = localStorage.getItem('darkMode') === 'true' ||
                   window.matchMedia('(prefers-color-scheme: dark)').matches;

if (isDarkMode) {
   htmlElement.classList.add('dark-mode');
}

darkModeToggle.addEventListener('click', () => {
   htmlElement.classList.toggle('dark-mode');
   const isDark = htmlElement.classList.contains('dark-mode');
   localStorage.setItem('darkMode', isDark);
});
```

### CSS Dark Mode
```css
html.dark-mode {
   --color-bg: #1a1a1a;
   --color-text: #ffffff;
   --color-primary: #4a9eff;
}

html.dark-mode body {
   background-color: var(--color-bg);
   color: var(--color-text);
}
```

---

## 7. Formulário de Agendamento Avançado

### HTML
```html
<form id="appointmentForm" class="appointment-form">
   <div class="form-group">
      <label for="appointmentDate">Data</label>
      <input type="date" id="appointmentDate" name="date" required>
   </div>
   
   <div class="form-group">
      <label for="appointmentTime">Horário</label>
      <select id="appointmentTime" name="time" required>
         <option value="">Selecione um horário</option>
         <option value="08:00">08:00</option>
         <option value="09:00">09:00</option>
         <option value="10:00">10:00</option>
      </select>
   </div>
   
   <div class="form-group">
      <label for="specialty">Especialidade</label>
      <select id="specialty" name="specialty" required>
         <option value="">Selecione</option>
         <option value="ortopedica">Fisioterapia Ortopédica</option>
         <option value="esportiva">Fisioterapia Esportiva</option>
      </select>
   </div>
   
   <button type="submit" class="btn btn-primary">Agendar</button>
</form>
```

---

## 8. Sistema de Avaliações (Reviews)

### HTML
```html
<section class="reviews">
   <h2>Avaliações do Google</h2>
   <div id="googleReviews" class="reviews-container"></div>
</section>
```

### JavaScript para Google Reviews
```javascript
// Usar Google My Business API
// Requer autenticação OAuth
fetch('https://mybusiness.googleapis.com/v4/accounts/.../reviews')
   .then(response => response.json())
   .then(data => {
      const container = document.getElementById('googleReviews');
      data.reviews.forEach(review => {
         const reviewEl = document.createElement('div');
         reviewEl.className = 'review-item';
         reviewEl.innerHTML = `
            <div class="review-header">
               <h4>${review.reviewer.displayName}</h4>
               <span class="stars">${'⭐'.repeat(review.starRating)}</span>
            </div>
            <p>${review.comment}</p>
            <time>${new Date(review.createTime).toLocaleDateString('pt-BR')}</time>
         `;
         container.appendChild(reviewEl);
      });
   });
```

---

## 9. Newsletter Signup

### HTML
```html
<section class="newsletter">
   <h2>Receba Dicas de Saúde</h2>
   <form id="newsletterForm" class="newsletter-form">
      <input type="email" placeholder="Seu email" required>
      <button type="submit" class="btn btn-primary">Inscrever</button>
   </form>
</section>
```

### Integração com MailChimp
```javascript
document.getElementById('newsletterForm').addEventListener('submit', async (e) => {
   e.preventDefault();
   const email = e.target.querySelector('input[type="email"]').value;
   
   const response = await fetch('https://seu-url-mailchimp.us/subscribe', {
      method: 'POST',
      body: JSON.stringify({ email_address: email, status: 'pending' })
   });
   
   if (response.ok) {
      alert('Inscrição confirmada! Verifique seu email.');
   }
});
```

---

## 10. Video Background Hero

### HTML
```html
<section class="hero-video">
   <video autoplay muted loop playsinline>
      <source src="assets/video/hero.mp4" type="video/mp4">
      <source src="assets/video/hero.webm" type="video/webm">
      <img src="assets/img/hero-fallback.jpg" alt="Hero Background">
   </video>
   <div class="hero-overlay">
      <h1>Sua Saúde é Nossa Prioridade</h1>
   </div>
</section>
```

### CSS
```css
.hero-video {
   position: relative;
   height: 100vh;
   overflow: hidden;
}

.hero-video video {
   position: absolute;
   top: 0;
   left: 0;
   width: 100%;
   height: 100%;
   object-fit: cover;
}

.hero-overlay {
   position: relative;
   z-index: 1;
   display: flex;
   align-items: center;
   justify-content: center;
   height: 100%;
   background: rgba(0, 0, 0, 0.3);
}
```

---

## 11. Busca Local

### HTML
```html
<div class="search-form">
   <input type="text" id="searchInput" placeholder="Buscar na página...">
   <div id="searchResults" class="search-results"></div>
</div>
```

### JavaScript
```javascript
const searchInput = document.getElementById('searchInput');

searchInput.addEventListener('keyup', (e) => {
   const term = e.target.value.toLowerCase();
   const sections = document.querySelectorAll('section');
   
   sections.forEach(section => {
      const text = section.textContent.toLowerCase();
      section.style.display = text.includes(term) ? 'block' : 'none';
   });
});
```

---

## 12. Modo Offline

### Service Worker Básico
```javascript
// sw.js
self.addEventListener('install', (e) => {
   e.waitUntil(
      caches.open('v1').then((cache) => {
         return cache.addAll([
            '/',
            '/index.html',
            '/css/style.css',
            '/js/script.js',
            '/assets/img/'
         ]);
      })
   );
});

self.addEventListener('fetch', (e) => {
   e.respondWith(
      caches.match(e.request).then((response) => {
         return response || fetch(e.request);
      })
   );
});
```

---

## 📝 Checklist de Integração

- [ ] Escolher 3-5 extensões mais importantes
- [ ] Implementar em order de prioridade
- [ ] Testar cada integração
- [ ] Documentar mudanças
- [ ] Fazer backup antes de grandes mudanças
- [ ] Testar responsividade após adicionar

---

**Todas essas extensões são opcionais e podem ser adicionadas conforme necessário!**
