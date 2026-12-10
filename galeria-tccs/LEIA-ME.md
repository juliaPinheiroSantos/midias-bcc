# Gerador · Galeria de TCCs

Site estático: `index.html` + `fonts/` + `img/`. Não precisa de servidor, build nem banco de dados.

## Publicar no GitHub Pages (grátis)
1. Crie um repositório no GitHub (ex.: `galeria-tccs`) e envie todos os arquivos desta pasta para a raiz dele.
2. Em **Settings › Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em 1–2 minutos o site fica em `https://SEU-USUARIO.github.io/galeria-tccs/`.

## Domínio próprio
1. Em **Settings › Pages › Custom domain**, digite o domínio (ex.: `tcc.seudominio.com.br`) e salve.
2. No painel do seu domínio (Registro.br, Hostinger etc.), crie um registro **CNAME** de `tcc` apontando para `SEU-USUARIO.github.io`.
3. Depois que o DNS propagar, marque **Enforce HTTPS**.

Alternativas iguais: Netlify ou Vercel (arraste a pasta no painel e conecte o domínio).

## Trocar a foto de exemplo
Substitua `img/exemplo.jpg` (ou apague o arquivo para abrir sem exemplo).

## Fontes
- Intro Rust (Fontfabric): licença FFF EULA 2.0 permite uso web com @font-face, sem redistribuir o arquivo da fonte separadamente.
- Anka Coder e Montserrat: SIL Open Font License.
