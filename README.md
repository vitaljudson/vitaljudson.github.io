# Portfólio Profissional — Judson Vital

Código-fonte completo do portfólio pessoal focado em **Infraestrutura de TI, Administração de Sistemas e Desenvolvimento Web**, construído em HTML5, CSS3 e JavaScript puro para publicação imediata no **GitHub Pages**.

## Estrutura dos Arquivos

- `index.html` — Estrutura semântica, conteúdo completo, projetos e links de verificação
- `styles.css` — Tema Dark Tech Minimalista com destaque Azul Ciano (`#38BDF8`) e suporte a modo claro
- `script.js` — Filtro de projetos, alternância de tema, menu mobile, cópia de e-mail e animações de scroll

## Como Publicar no GitHub Pages (`vitaljudson.github.io`)

1. Extraia os arquivos (`index.html`, `styles.css`, `script.js`) na raiz do seu repositório `vitaljudson.github.io`.
2. Copie o seu currículo atualizado em PDF para a raiz do repositório e renomeie para **`curriculo-judson-vital.pdf`** (para o botão de download funcionar).
3. Envie os arquivos para o GitHub:
   ```bash
   git add .
   git commit -m "feat: novo portfolio profissional"
   git push origin main
   ```
4. No GitHub, acesse **Settings → Pages** e confirme que a branch `main` (pasta `/root`) está selecionada. Em poucos minutos o site estará no ar em `https://vitaljudson.github.io`.

## Como Configurar Domínio Próprio (Opcional)

1. No painel DNS do seu provedor de domínio (Registro.br, Cloudflare, etc.), crie os registros:
   - **4 registros A** apontando o domínio raiz (`@`) para os IPs do GitHub Pages:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - **1 registro CNAME** de `www` apontando para `vitaljudson.github.io`.
2. No GitHub, vá em **Settings → Pages → Custom domain**, digite seu domínio, salve e marque **Enforce HTTPS**.
