# ✈️ Travelgram | Perfil de viagens

Página de perfil de uma viajante, com foto, bio, informações de viagem e uma galeria de fotos.
O projeto foi feito com **HTML e CSS puros**, a partir de um layout no Figma. O layout é **responsivo** e foi construído com a abordagem **Mobile First**.

## 📸 Preview

| Mobile | Desktop |
|:---:|:---:|
| <img src="screenshots/mobile.jpg" alt="Versão mobile do Travelgram" width="260"> | <img src="screenshots/desktop.jpg" alt="Versão desktop do Travelgram" width="560"> |

## 🚀 Tecnologias

- **HTML5**: estrutura semântica (`nav`, `header`, `main`, `footer`)
- **CSS3**: Flexbox, CSS Grid, variáveis CSS (custom properties) e media queries
- **Google Fonts**: fonte Poppins
- **Figma**: layout de referência

## 📱 Responsividade (Mobile First)

O CSS base, escrito sem media query, é o da versão **mobile**. As telas maiores sobrescrevem esses estilos com `@media (min-width: ...)`.

| Tela | Breakpoint | Galeria | Layout |
|---|---|---|---|
| Mobile | até 767px | 1 coluna (2 a partir de 640px) | Perfil em coluna, menu só com a busca e a foto, rodapé centralizado |
| Tablet | 768px+ | 3 colunas | Foto ao lado da bio, menu completo, rodapé em uma linha |
| Desktop | 1024px+ | 4 colunas | Perfil à esquerda e informações à direita |

A galeria usa **CSS Grid** com `aspect-ratio: 1 / 1` e `object-fit: cover`. Assim as fotos ficam sempre quadradas, sem distorcer, e se ajustam à largura da tela.

## ♿ Acessibilidade

- Todas as fotos da galeria têm `alt` descrevendo o que aparece na imagem.
- Imagens dentro de links descrevem a ação do link (`Buscar`, `Meu perfil`).
- Ícones decorativos usam `alt=""` para que o leitor de tela não os leia.

## 📁 Estrutura

```
projeto-travelgram/
├── index.html
├── assets/
│   ├── icons/          # ícones SVG
│   └── images/         # fotos da galeria
├── screenshots/        # prints usadas neste README
└── styles/
    ├── index.css       # importa todos os arquivos abaixo
    ├── global.css      # reset, variáveis (cores e fontes) e .container
    ├── nav.css         # menu
    ├── header.css      # perfil e informações
    ├── main.css        # galeria de fotos
    └── footer.css      # rodapé
```

Cada arquivo CSS segue a mesma ordem: estilos **mobile** (base), depois `@media (min-width: 768px)` para **tablet** e `@media (min-width: 1024px)` para **desktop**.

## ▶️ Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/GuilhermeGuimaraes1/projeto-travelgram.git
   ```
2. Abra o arquivo `index.html` no navegador, ou use a extensão **Live Server** do VS Code.

Não é preciso instalar nenhuma dependência.

## 🎨 Layout

O design foi baseado no arquivo [Perfil de viagens (Figma Community)](https://www.figma.com/design/00kgLctscf2GxzDeOsQvK5/Perfil-de-viagens--Community-?node-id=3-376).

---

Feito por **Guilherme Guimarães** 💙
