# IDL · Banca Final IDL Tech · Trilha 2026

Site estático (HTML + CSS + JS puro, sem build) do evento de 14/11/2026 no Sebrae.

## Estrutura
- `index.html` – página principal
- `styles.css` – estilos
- `config.js` – **único arquivo a configurar** (endereço e chave pública do Supabase, endereço do site)
- `data.js` – conteúdo do evento (programação, projetos, heróis, fotos)
- `app.js` – lógica do aplicativo
- `img/` – fotos, pôsteres e identidade visual

## Publicar no GitHub
```bash
git init
git add .
git commit -m "IDL - Banca Final"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/banca-idl-tech.git
git push -u origin main
```

## Publicar na Vercel
1. vercel.com → **Add New → Project** → importe o repositório.
2. Framework Preset: **Other**. Build Command: vazio. Output Directory: `.` (raiz).
3. Deploy. Cada `git push` na `main` publica de novo automaticamente.

## Banco de dados (votação compartilhada)
Sem `url`/`anonKey` em `config.js`, o site roda em **modo prévia** (votos e fotos ficam só no aparelho).
Para a votação real, rode `backend/supabase.sql` no SQL Editor do Supabase (cria tabelas e funções;
pode ser rodado de novo a cada atualização — votos, notas, senhas trocadas e palavra-chave são mantidos).
Use apenas a chave **anon/publishable** — nunca a `service_role`.

## Acesso (organização e banca)
Não há botão de login à vista: **4 toques na logo** ou o QR da tela `#/mesa/entrar` abrem a tela **Entrar**
(nome completo + senha). A senha decide o papel:
- senha da organização (começa como `trilhei2026`) → painel;
- senha da banca (começa como `banca2026`) → área da banca (nome e sobrenome obrigatórios).
As duas são trocadas no painel → aba **Banca** → *Senhas de acesso*. O voto do público é pelo CPF, sem login.

## Dois prêmios
- **Herói da Trilha** (voto do público, por CPF) → revelação no telão.
- **Projetos destaque** (banca: notas de 1 a 5 em 6 critérios + decisão final em que cada jurado escolhe 1º, 2º e 3º; 3, 2 e 1 pontos) → revelação do pódio no telão.
Os dois botões ficam no painel → aba **Ao vivo** → card *Telão*.

## Conteúdo editado no painel
Com o banco ligado, o que a organização salva no painel (evento, programação, projetos,
Heróis, textos) vai para a tabela `conteudo` e aparece para todo mundo em até 30 segundos.
Enquanto ninguém salvar nada, o site usa o `data.js`. Depois do primeiro salvamento, o banco
passa a valer — para voltar ao `data.js`, rode `delete from public.conteudo;` no SQL Editor.

## Telão
Abra `#/telao` no computador do projetor (ou pelo painel → Ao vivo → Abrir o telão).
Mostra o QR Code da votação e uma animação **ilustrativa** de votos (não usa os votos reais).
Para as revelações, esse computador precisa estar conectado como organização (tela Entrar).
Telas de QR para a mesa: `#/mesa` (banca), `#/mesa/decisao` (decisão final), `#/mesa/entrar` (login).
Para exibir a palavra-chave do palco: `#/telao/SUAPALAVRA`.

## Prévia do link (WhatsApp)
As tags do `index.html` já apontam para https://trilhei.institutodentedeleao.com.br (o endereço antigo https://idl-banca.vercel.app continua funcionando). Se o endereço mudar, troque-o ali e em `IDL_SITE_URL` no `config.js`.

## Créditos
`vendor/qrcode.js` — QR Code Generator, © Kazuhiko Arase, licença MIT.

## Internet fraca (sw.js)
O `sw.js` guarda no celular páginas, estilos, scripts e imagens depois do primeiro acesso.
Páginas e scripts vêm da internet primeiro (versão nova); se a rede demorar mais de 3 s, usa a cópia.
Votação, painel e tudo do banco sempre vêm da internet. Funciona só em https (na Vercel).
Depois de uma mudança grande, aumente `VERSAO` no topo do `sw.js` para limpar as cópias antigas.
