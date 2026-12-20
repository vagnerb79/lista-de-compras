# 🛒 Lista de compras do mercado

Aplicativo para montar a lista de compras, escanear o código de barras dos produtos no mercado e somar os preços no carrinho.

## ▶️ Abrir o aplicativo

**[▶️ Abrir o aplicativo](https://vagnerb79.github.io/lista-de-compras/)**

## Como funciona

1. **Monte a lista** antes de sair de casa, com os itens que você precisa comprar.
2. **No mercado, escaneie o código de barras** do produto com a câmera do celular para identificar o item.
3. **Digite o preço da etiqueta** da prateleira. O código de barras identifica o produto, mas não traz o preço — por isso o preço é digitado manualmente.
4. **Some no carrinho:** conforme você pega os produtos, o aplicativo soma os preços e mostra o total da compra.
5. **Orçamento opcional:** se quiser, defina um valor máximo para acompanhar quanto ainda pode gastar.

## Recursos

- Lista de compras para montar antes de ir ao mercado
- Scanner de código de barras usando a câmera do celular
- Identificação do produto pelo código de barras
- Registro do preço da etiqueta de cada produto
- Soma dos preços no carrinho, com total da compra
- Orçamento opcional para controlar os gastos
- Funciona direto no navegador, sem instalar nada

## Tecnologia

- **HTML, CSS e JavaScript em um único arquivo** (`index.html`)
- Publicado com **GitHub Pages**
- Consulta de produtos pelo código de barras na base **Open Food Facts**
- Os dados ficam **salvos no navegador do aparelho** (`localStorage`): cada celular tem a sua própria lista, sem conta e sem servidor

## Rodar localmente

Baixe ou clone este repositório e abra o arquivo `index.html` no navegador.

> Para usar a câmera no scanner, abra o aplicativo por um endereço seguro (HTTPS), como o link do GitHub Pages acima, ou em `localhost`.
