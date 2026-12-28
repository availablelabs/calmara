# Calmara: página para testadores

Página de convite para o teste fechado do **Calmara**, um quebra-cabeça relaxante de girar peças para Android. Ela leva a pessoa pelos três passos do teste: entrar no grupo, aceitar o convite e instalar o jogo.

**Acesse:** https://SEU-USUARIO.github.io/calmara/

## Quero testar

Você precisa de um celular Android e da conta Google usada na Play Store.

1. Entre no Grupo do Google.
2. Abra o link de participação e toque em **Tornar-se testador**.
3. Instale o jogo e jogue um pouco ao longo de 14 dias, sem desinstalar nem sair do teste.

Use a mesma conta Google nos três passos. Os links estão na página.

## O que a página tem

- Minijogo de girar peças, com fases aleatórias
- Vídeo de apresentação com narração e legendas
- Botões para os três passos do teste
- Aviso para abrir no Chrome, para quem chega pelo navegador do TikTok, Instagram ou Facebook
- Aviso para quem acessa pelo iPhone, já que o teste é só para Android
- Dúvidas rápidas
- Layout para celular e computador

## Configurar os links

No começo do `index.html`, edite o bloco `LINKS`:

```js
const LINKS = {
  grupo: "https://groups.google.com/g/nome-do-grupo",
  teste: "https://play.google.com/apps/testing/com.seunome.calmara",
  loja: "https://play.google.com/store/apps/details?id=com.seunome.calmara"
};
```

Os endereços acima são exemplos. Cada link precisa começar com `https://`. Se um deles estiver vazio, o botão mostra "Link em breve".

## Rodar no computador

Baixe o repositório inteiro e abra o `index.html` no navegador. Não há nada para instalar.

## Publicar no GitHub Pages

1. Envie `index.html`, `calmara.mp4`, `calmara-capa.jpg`, `favicon.svg` e `favicon.png` para a raiz do repositório.
2. Abra **Settings > Pages**.
3. Em **Source**, escolha **Deploy from a branch**.
4. Selecione `main` e `/ (root)` e salve.

## Tecnologias

HTML, CSS e JavaScript em um único arquivo, mais o vídeo e a capa, sem dependências para instalar. As fontes Comfortaa e Nunito são carregadas do Google Fonts.

## Privacidade

A página não tem formulário nem ferramenta de análise própria. Ao entrar no Grupo do Google, o e-mail da pessoa fica visível para o administrador do grupo e é usado só para este teste.
