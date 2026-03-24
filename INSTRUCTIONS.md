# Sabato & Associados — Instruções para Assistentes de IA

> Este arquivo contém as diretrizes que **qualquer assistente de IA** (Claude, Gemini, ChatGPT, Copilot ou outro) deve seguir ao fazer alterações neste repositório. Trate este documento como a **fonte de verdade** sobre padrões do projeto.

---

## 1. Visão Geral do Projeto

| Item | Detalhe |
|---|---|
| **Nome** | Oswaldo Sabato — Engenharia e Código ASME |
| **Tipo** | Site estático (HTML + CSS + JS vanilla) |
| **Domínio** | `www.sabato.com.br` |
| **Idioma principal** | Português brasileiro (`lang="pt-BR"`) |
| **Público-alvo** | Fabricantes industriais, operadores de caldeiras/vasos de pressão, compradores de certificação ASME e NR-13 |
| **Repositório** | `https://github.com/oswaldosabato/sabato` |

---

## 2. Estrutura de Arquivos

```
sabato/
├── index.html          # Página principal (home)
├── servicos.html       # Página de serviços detalhados
├── sobre.html          # Página sobre Oswaldo Sabato
├── contato.html        # Página de contato
├── style.css           # Folha de estilos global (única)
├── logo.png            # Logotipo da empresa
├── INSTRUCTIONS.md     # Este arquivo
└── .git/               # Controle de versão
```

### Regras de estrutura
- **Não criar subpastas** para HTML, CSS ou JS sem autorização explícita do proprietário.
- **Não adicionar frameworks** (React, Vue, Tailwind, Bootstrap, etc.) — o site é HTML/CSS/JS puro por decisão de projeto.
- **Arquivo CSS único** (`style.css`) — manter toda a estilização centralizada.
- **JavaScript inline** — cada página contém seu próprio `<script>` no final do `<body>`. Não criar arquivos JS separados sem aprovação.
- Novas páginas devem seguir a mesma estrutura de template (nav → mobile-menu → page-header → conteúdo → cta-band → footer → script).

---

## 3. Design e Identidade Visual

### Estilo
O design segue uma estética **Apple-inspired**: limpa, minimalista, com bastante espaço em branco, tipografia precisa e micro-animações sutis. **Não transformar o site em algo excessivamente colorido ou carregado.**

### Design Tokens (CSS Custom Properties)
Todas as cores, sombras, bordas e tipografia são definidas através de variáveis CSS no `:root` do `style.css`. **Sempre usar as variáveis existentes** — nunca hardcodar cores ou tamanhos diretamente.

```css
/* Cores principais */
--bg:             #ffffff;
--bg-alt:         #f5f5f7;
--bg-dark:        #1d1d1f;
--text-primary:   #1d1d1f;
--text-secondary: #6e6e73;
--accent:         #214b75;
--accent-hover:   #183a5c;

/* Sombras e bordas */
--shadow-sm / --shadow-md / --shadow-lg
--border / --border-light
--radius: 12px;
--radius-sm: 8px;

/* Tipografia */
--font: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;
```

### Regras de design
1. **Sem fontes externas via CDN** — usar a stack de fontes do sistema.
2. **Manter a hierarquia tipográfica** existente (h1 → h2 → h3 → h4 → p) sem introduzir novos tamanhos arbitrários.
3. **Botões** seguem três variantes: `.btn-primary`, `.btn-secondary`, `.btn-ghost`. Não criar novas variantes sem necessidade.
4. **Animações de reveal** (`class="reveal"`) — todo conteúdo importante deve entrar com esta animação.
5. **Cards, bordas e sombras** devem usar as variáveis CSS, nunca valores hardcodados.

---

## 4. SEO — Regras Obrigatórias

Cada página HTML **deve** conter:

| Elemento | Obrigatório | Exemplo |
|---|---|---|
| `<html lang="pt-BR">` | ✅ | Idioma do documento |
| `<meta charset="UTF-8">` | ✅ | Codificação |
| `<meta name="viewport">` | ✅ | Responsividade |
| `<title>` único por página | ✅ | Máx. 60 caracteres, com `— Oswaldo Sabato` ou similar |
| `<meta name="description">` | ✅ | Máx. 155 caracteres, descritivo e com palavras-chave |
| `<link rel="canonical">` | ✅ | URL canônica apontando para `www.sabato.com.br` |
| Um único `<h1>` por página | ✅ | Hierarquia correta de headings |
| Dados estruturados (JSON-LD) | ✅ na home | Schema.org `ProfessionalService` |

### Regras adicionais de SEO
- **Imagens** devem ter `alt` descritivo. Nunca deixar `alt` vazio (exceto imagens decorativas que devem ter `alt=""`).
- **Links internos** devem apontar para caminhos com `/` na raiz (ex.: `/servicos.html`, nunca `servicos.html` relativo).
- **Conteúdo duplicado** — evitar blocos de texto idênticos entre páginas.
- **Performance** — não adicionar bibliotecas JS pesadas, imagens sem compressão, ou fontes externas sem justificativa.

---

## 5. Acessibilidade (A11y)

- **Aria labels** — todos os botões interativos devem ter `aria-label`.
- **`aria-expanded`** e **`aria-hidden`** devem ser gerenciados corretamente no menu hambúrguer.
- **Contraste** — manter contraste mínimo de 4.5:1 para texto normal e 3:1 para texto grande.
- **Foco visível** — elementos interativos devem ter um estilo de foco visível (`:focus-visible`).
- **Semântica HTML5** — usar `<nav>`, `<section>`, `<footer>`, `<main>`, `<article>` corretamente.

---

## 6. Responsividade

O site tem **dois breakpoints** definidos no `style.css`:

| Breakpoint | Propósito |
|---|---|
| `max-width: 900px` | Tablet — grid colapsa, about vira single-column |
| `max-width: 768px` | Mobile — nav exibe hambúrguer, padding reduzido |

### Regras
- **Mobile first não é obrigatório** (o CSS atual é desktop-first), mas qualquer novo componente **deve funcionar em mobile**.
- **Testar sempre** as alterações em ambas as larguras antes de considerar pronto.
- **Não adicionar novos breakpoints** sem razão clara.
- Menu mobile (`.mobile-menu`) deve bloquear o scroll do body quando aberto.

---

## 7. Segurança

### Links externos
- Links para WhatsApp e redes sociais **devem ter** `target="_blank"` e, idealmente, `rel="noopener noreferrer"`.
- **Nunca incluir** credenciais, API keys, tokens ou senhas em nenhum arquivo do repositório.

### Formulários
- Se adicionar formulários, **nunca** processar dados sensíveis no frontend.
- Validar inputs tanto no frontend (HTML5 validation) quanto exigir validação no backend.
- Proteger formulários com honeypot ou CAPTCHA se exposto publicamente.

### Geral
- **Não incluir** código de rastreamento (analytics, pixels) sem autorização do proprietário.
- **Não incluir** scripts de terceiros (chat widgets, popups, etc.) sem autorização.
- **CSP (Content Security Policy)** — se o site passar a ter headers HTTP configuráveis, implementar CSP restritiva.

---

## 8. Git — Fluxo de Trabalho

### Configuração
```
Repositório:  https://github.com/oswaldosabato/sabato
Branch principal: main
Proprietário: Oswaldo Sabato (oswaldo@sabato.com.br)
```

### Regras de commit
1. **Mensagens em português** — claras e descritivas.
2. **Formato:** `tipo: descrição breve`
   - `feat:` — nova funcionalidade ou seção
   - `fix:` — correção de bug ou erro visual
   - `style:` — alteração puramente estética (CSS, espaçamento)
   - `seo:` — melhorias de SEO (meta tags, structured data)
   - `docs:` — alteração em documentação (este arquivo, README)
   - `refactor:` — refatoração sem mudança de funcionalidade
3. **Exemplo:** `feat: adicionar seção de depoimentos na home`
4. **Um commit por alteração lógica** — não misturar mudanças não relacionadas.

### Regras de push
- **Sempre verificar** o que será enviado antes de fazer push (`git status`, `git diff`).
- **Nunca fazer force push** na branch main.
- **Nunca comitar** arquivos temporários, de sistema (`.DS_Store`, `Thumbs.db`, `desktop.ini`) ou logs.

### .gitignore recomendado
Se não existir, criar um `.gitignore` com:
```
.DS_Store
Thumbs.db
desktop.ini
*.log
node_modules/
.env
```

---

## 9. Navegação e Componentes Padrão

### Navegação (presente em todas as páginas)
```html
<nav id="mainNav">
  <div class="nav-inner">
    <a href="/" class="nav-logo"><img src="/logo.png" alt="Sabato & Associados" class="nav-logo-img"></a>
    <ul class="nav-links">
      <li><a href="/servicos.html">Serviços</a></li>
      <li><a href="/sobre.html">Sobre</a></li>
      <li><a href="/contato.html">Contato</a></li>
    </ul>
    <a href="/contato.html" class="nav-cta">Agendar diagnóstico</a>
    <button class="nav-burger" id="navBurger" aria-label="Abrir menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</nav>
```

### Regras de navegação
- **Marcar a página ativa** com `class="active"` no link correspondente da `<ul class="nav-links">`.
- **Menu mobile** deve funcionar com o mesmo script de hamburger já existente.
- **CTA do nav** sempre aponta para `/contato.html`.

### Footer (presente em todas as páginas)
- Manter a mesma estrutura de 3 colunas (marca, serviços, empresa).
- Atualizar o ano do copyright se necessário.

---

## 10. Conteúdo e Tom de Voz

### Tom
- **Técnico, sóbrio e autorizado** — o público é industrial e exigente.
- **Sem jargão desnecessário** — explicar termos quando necessário, mas não simplificar demais.
- **Sem exageros** — termos como "o melhor do mundo" ou "garantimos 100%" devem ser evitados.
- **Credenciais são fatos** — sempre apoiar afirmações com referências reais (ASME, HSB, BV, ABNT CB-04).

### Dados do proprietário (informações públicas)
| Dado | Valor |
|---|---|
| Nome completo | Oswaldo Sabato |
| Cargo | Engenheiro Consultor Sênior ASME |
| Email | oswaldo@sabato.com.br |
| WhatsApp | +55 11 96792-3009 |
| Empresa | Sabato & Associados |
| Representação atual | Bureau Veritas Inspection Co. (BV) |
| Representação anterior | HSB Global Standards (Hartford Steam Boiler) |
| Comitê | ABNT CB-04 (Máquinas e Equipamentos Mecânicos) |

> **⚠️ IMPORTANTE:** Nunca inventar credenciais, clientes ou projetos. Só adicionar informações que o proprietário confirmar explicitamente.

---

## 11. Checklist Antes de Qualquer Alteração

Antes de considerar qualquer alteração como pronta:

- [ ] HTML válido (sem tags abertas, sem IDs duplicados)
- [ ] CSS usa apenas variáveis do `:root` (sem cores hardcodadas)
- [ ] Funciona em mobile (768px) e tablet (900px)
- [ ] `<title>` e `<meta description>` presentes e únicos
- [ ] `<h1>` único por página
- [ ] Links internos com caminho absoluto (`/pagina.html`)
- [ ] Imagens com `alt` descritivo
- [ ] Aria labels nos botões interativos
- [ ] Links externos com `target="_blank"` e `rel="noopener noreferrer"`
- [ ] Nenhuma credencial ou dado sensível exposto
- [ ] Sem console.log ou código de debug
- [ ] Testado no navegador

---

## 12. O que NÃO fazer

❌ Adicionar frameworks CSS/JS sem autorização  
❌ Mudar a paleta de cores sem autorização  
❌ Remover ou alterar dados estruturados (JSON-LD) sem necessidade  
❌ Criar subpastas sem necessidade  
❌ Fazer commits com mensagens genéricas ("update", "fix", "changes")  
❌ Incluir scripts de terceiros sem autorização  
❌ Inventar conteúdo ou credenciais  
❌ Fazer force push  
❌ Incluir arquivos de sistema no repositório  
❌ Remover a responsividade existente  
