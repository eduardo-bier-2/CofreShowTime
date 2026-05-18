# Sistema de Estoque no GitHub Pages

## O que este projeto faz
Você consegue atualizar:
- Golds disponíveis
- Coins disponíveis
- Itens disponíveis
- Imagens dos itens

Todas as pessoas poderão visualizar as alterações automaticamente usando o GitHub Pages.

---

## Como atualizar os valores

Abra o arquivo:
`data.json`

Exemplo:

```json
{
  "golds": 30000000,
  "coins": 10000,
  "itens": [
    {
      "nome": "Arco Mitológico",
      "imagem": "assets/item-exemplo.png"
    }
  ]
}
```

---

## Como trocar a imagem

1. Coloque a nova imagem dentro da pasta `assets`
2. Atualize o nome no `data.json`

Exemplo:

```json
"imagem": "assets/nova-imagem.png"
```

---

## Como publicar no GitHub Pages

1. Crie uma conta no GitHub
2. Crie um novo repositório
3. Envie todos os arquivos
4. Vá em:
   Settings > Pages
5. Em "Branch", selecione:
   `main`
6. Clique em Save

Seu site ficará online.

Exemplo:
https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/
