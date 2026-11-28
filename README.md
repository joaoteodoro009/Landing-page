# Portfólio – João Teodoro

Site pessoal de João Teodoro, estudante de Engenharia de Software e desenvolvedor front-end em formação.

Site no ar: **https://joaoteodoro009.github.io/Landing-page/**

Feito com HTML, CSS e JavaScript puros, num arquivo só (`index.html`). A animação 3D do topo usa a biblioteca [Three.js](https://threejs.org/), carregada direto da internet.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O site inteiro: textos, estilo (CSS) e animações (JavaScript). |
| `.nojekyll` | Avisa o GitHub Pages para publicar os arquivos como estão. Não apague. |
| `README.md` | Este guia. |

## Como o site é publicado

O site é publicado pelo **GitHub Pages** a partir da branch `main`, pasta raiz (`/`). A configuração fica em **Settings › Pages** deste repositório.

Toda mudança enviada para a branch `main` aparece no site em 1 a 3 minutos.

## Como fazer alterações

### Pelo site do GitHub (mais simples)

1. Abra o repositório e clique em `index.html`.
2. Clique no ícone de lápis (**Edit this file**).
3. Faça a mudança e clique em **Commit changes**.
4. Em 1 a 3 minutos o site atualiza sozinho.

### No seu computador (recomendado para mudanças maiores)

1. Instale o [VS Code](https://code.visualstudio.com/) e a extensão **Live Server**.
2. Abra a pasta do projeto, clique com o botão direito em `index.html` e escolha **Open with Live Server** para ver as mudanças na hora.
3. Para enviar ao GitHub, use o [GitHub Desktop](https://desktop.github.com/) ou estes comandos:

```bash
git add .
git commit -m "Descreva o que mudou"
git push
```

## Onde mudar cada coisa no `index.html`

Use **Ctrl + F** para achar os trechos.

| O que mudar | Procure por | O que fazer |
|---|---|---|
| Sua foto | `<span>JT</span>` | Coloque a foto na pasta (ex.: `foto.jpg`) e troque por `<img src="foto.jpg" alt="Foto de João Teodoro">`. |
| Texto "Sobre mim" | `Sou João Teodoro` | Edite o parágrafo. |
| Tecnologias | `class="techs"` | Copie um `<li class="glass tile">…</li>` e troque o ícone e o nome. |
| Projetos | `id="projetos"` | Troque o terminal por cartões com nome, descrição, tecnologias e link. |
| Experiência | `Auxiliar Administrativo` | Edite o cargo e as etiquetas (`<span>`). |
| E-mail | `joaoteodoro.dev15@gmail.com` | Troque em todos os lugares (inclusive na linha `var EMAIL=`). |
| Redes sociais | `instagram.com`, `github.com`, `linkedin.com` | Troque os links. |
| Cores | `--purple`, `--soft`, `--blue` | Ficam no começo do CSS, dentro de `:root`. |

## Exemplo de cartão de projeto

Cole dentro da seção `id="projetos"`, no lugar do terminal:

```html
<article class="glass about-card">
  <span class="tag">HTML, CSS e JavaScript</span>
  <h3>Nome do projeto</h3>
  <p>O que o projeto faz e o que você aprendeu com ele.</p>
  <p><a class="btn ghost" href="https://github.com/joaoteodoro009/NOME-DO-REPO" target="_blank" rel="noopener">Ver no GitHub</a></p>
</article>
```

Para colocar vários lado a lado, envolva os cartões com `<div class="about-grid">…</div>`.
