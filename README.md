# Zick Labs

Site oficial da **Zick Labs** — estúdio independente de recompilação de jogos clássicos para PC.

## Estrutura

```
ZickLabs/
├── index.html          # Página inicial (estúdio + equipe)
├── projetos.html       # Página de projetos (Red Dead Revolver Recomp)
├── css/style.css       # Estilos do site
├── js/main.js          # Interações (menu, animações, ano)
└── assets/
    ├── logo.png               # Logo principal / Open Graph
    ├── favicon.png            # Ícone do site
    ├── apple-touch-icon.png   # Ícone para iOS
    └── rdr-cover.jpg          # Capa do Red Dead Revolver
```

## Como rodar localmente

Abra o `index.html` no navegador ou use um servidor local:

```bash
python -m http.server 8080
```

Depois acesse `http://localhost:8080`.

## Como editar

- **Textos:** direto no `index.html` e no `projetos.html`.
- **Cores e layout:** variáveis no topo do `css/style.css` (`:root`).
- **Novo projeto:** copie o bloco `<article class="project-card">` em `projetos.html` e troque capa, título, descrição e status.
- **Imagens:** coloque os arquivos em `assets/` e atualize os caminhos.

## Publicação

O site é publicado automaticamente pelo GitHub Pages a cada push na branch `main`.

```bash
git add .
git commit -m "Atualiza o site"
git push
```

O endereço fica no formato `https://<usuario>.github.io/<repositorio>/`.
