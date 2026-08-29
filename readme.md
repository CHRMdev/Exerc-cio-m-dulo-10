### Exercício Módulo 10 - Plugins jQuery

## Dicas

- O carousel slick utiliza a ID do campo para atribuir funções. 

- A semântica de escrita do HTML e jQuery utilizam o idioma inglês.

- O jQuery plugin só executa depois que o jQuery carregar na página.

---

## Piso TECAN — backlog de baixa e desembarque (MAO → VCP)

`piso-tecan.html` é uma página única, sem build e sem servidor: você joga o
relatório de backlog da Azul nela (`.xlsx`, `.csv` ou as células coladas da
planilha) e ela mostra, por criticidade, quais AWBs dos clientes do TECAN
ainda faltam baixar e quais nem desembarcaram. O arquivo é lido no próprio
navegador — nada é enviado para servidor nenhum.

### Deploy na Vercel

O `vercel.json` já deixa tudo no lugar:

| Caminho       | O que abre                                   |
|---------------|----------------------------------------------|
| `/`           | o painel (redireciona para `/piso-tecan`)    |
| `/piso-tecan` | o painel                                     |
| `/exercicio`  | o exercício de plugins jQuery deste módulo   |

Não há build: é site estático. Na Vercel, importe o repositório com o preset
**Other**, sem build command e com o output na raiz.
