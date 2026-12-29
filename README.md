# Desapegos

Página simples com os itens à venda, publicada pelo GitHub Pages em https://ewerside.github.io/desapegos/.

- `itens.json`: os itens na ordem em que aparecem (o que deve vender primeiro vem antes), com nome, preço de grupo, descrição e fotos.
- `modelo.html`: o layout da página.
- `gerar.py`: reduz as fotos para `fotos/` e escreve `index.html` a partir dos dois arquivos acima. Foto sem o original na pasta é reaproveitada de `fotos/` (já reduzida); para trocar ou reordenar as fotos de um item, tenha os originais dele na pasta.
- `itens_fora.json` e `fotos_fora/`: itens fora do ar por um tempo e as fotos já reduzidas deles. Para voltar: leve o item de `itens_fora.json` para `itens.json` e as fotos dele de `fotos_fora/` para `fotos/`, antes de gerar.
- `situacao.json`: leitura do banco Produtos feita logo antes de gerar; item vendido, cancelado ou descartado sai da página.

O que entra na página é decidido pela caixa "No site" do banco Produtos, no Notion do Motor de Preços. Para atualizar: mudar `itens.json`, rodar `python gerar.py <pasta Produtos>` e publicar.
