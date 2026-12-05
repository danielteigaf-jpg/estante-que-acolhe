# Estante que Acolhe

Biblioteca Digital Comunitária — Projeto GERAÇÃO QUE ACOLHE | SENAC Votuporanga.

Site estático, responsivo e sem backend. Pode ser publicado gratuitamente com GitHub Pages e acessado por QR Code.

## Estrutura

```
estante-que-acolhe/
├── index.html
├── README.md
├── pdfs/
│   └── .gitkeep
└── capas/
    └── .gitkeep
```

## Como adicionar um livro

1. Confirme que a obra está em domínio público no Brasil ou possui licença que permita redistribuição. A regra geral da Lei nº 9.610/98 para direitos patrimoniais é de 70 anos contados de 1º de janeiro do ano seguinte ao falecimento do autor. Traduções, introduções, notas, ilustrações e edições podem ter direitos próprios.
2. Obtenha o arquivo em repositório confiável (Portal Domínio Público, Wikisource ou Project Gutenberg) e confira a situação jurídica da edição.
3. Envie o PDF para `pdfs/`, com nome simples, minúsculo e sem espaços ou acentos. Exemplo: `dom-casmurro.pdf`.
4. Se houver capa autorizada, envie-a para `capas/`, por exemplo `dom-casmurro.jpg`. Se não houver, o site gera uma capa automaticamente.
5. Abra `index.html`, localize `const acervo = [ ... ]` e copie um objeto existente, colando-o no array separado por vírgula:

```js
{
  titulo: "Título do livro",
  autor: "Nome do autor",
  categoria: "Romance",
  pdf: "pdfs/nome-do-arquivo.pdf",
  capa: "capas/nome-da-capa.jpg",
  cores: ["#315b4b", "#8aa18a"]
}
```

Use exatamente uma categoria: `Literatura Brasileira`, `Literatura Estrangeira`, `Romance`, `Contos e Crônicas`, `Poesia`, `Filosofia`, `História`, `Literatura Juvenil` ou `Literatura Infantil`.

Sem imagem de capa, use `capa: ""`. Se o caminho de uma capa informada não existir, o fallback também será exibido. O catálogo inicial tem dez cadastros de exemplo; os PDFs e capas precisam ser enviados para que leitura e download funcionem.

## Publicar com GitHub Pages

1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/(root)`.
4. Clique em **Save** e aguarde a publicação.
5. O endereço esperado é `https://SEU-USUARIO.github.io/estante-que-acolhe/`. Gere o QR Code com esse endereço e teste em um celular.

## Direitos autorais

Não presuma que toda tradução ou digitalização encontrada na internet esteja liberada. Antes de enviar cada PDF, confirme que a obra e a edição específica podem ser disponibilizadas publicamente no Brasil.
