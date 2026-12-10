# Mídias BCC

Acervo de geradores de artes no padrão visual do BCC IFG Anápolis. Site estático: não precisa de servidor, build nem banco de dados.

- `index.html`: página inicial com a lista de geradores
- `galeria-tccs/`: post de feed da Galeria de TCCs (1080×1350)
- `story-tcc/`: story de TCC1/TCC2 (1080×1920), com cartões que se arrastam
- `assets/`: fontes, logos, foto de exemplo e miniaturas da página inicial

## Atualizar o repositório
No codespace: apague os arquivos antigos (`galeria-tccs/`, `index.html`), copie o conteúdo desta pasta para a raiz do repositório e rode:

    git add -A
    git commit -m "Site Mídias BCC com gerador de story"
    git push

## Novo gerador
Copie a pasta de um gerador existente, troque o nome e o desenho no `<script>`, e adicione um cartão em `index.html`. As fontes e logos ficam em `assets/`.

## Foto de exemplo
`assets/img/exemplo.jpg` aparece ao abrir os geradores. Troque por outra foto ou apague o arquivo para abrir vazio.

## Fontes
Intro Rust (Fontfabric, FFF EULA 2.0: uso web com @font-face permitido). Anka Coder e Montserrat: SIL Open Font License.
