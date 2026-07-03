# Portal E-Waste

![Preview do Portal E-Waste](.github/preview.png)

Portal E-Waste é um site informativo sobre lixo eletrônico. O projeto apresenta o que é lixo eletrônico, suas causas, seus impactos ambientais e sociais, formas de prevenção e uma página para consultar pontos de coleta por estado e cidade. Este projeto foi elaborado em 2024 como a Atividade Prática Supervisionada (APS) do 1º semestre do curso de Ciência da Computação na UNIP. 

O relatório final pode ser lido [clicando aqui](.github/relatorio.pdf) e o site pode ser visualizado [clicando aqui](https://lucassouza801.github.io/e-waste/)

## Funcionalidades

- Página inicial com introdução ao tema lixo eletrônico.
- Páginas informativas sobre causas, impactos e prevenção.
- Página de busca de pontos de coleta por estado e cidade.
- Base local com 848 pontos de coleta obtidos da Green Eletron.
- Carregamento dinâmico de municípios pela API pública de Localidades do IBGE.
- Resultados com nome, endereço e botão `Como chegar`.
- Link de rota para o Google Maps usando latitude e longitude do ponto encontrado.
- Interface visual usando CSS e ícones animados da Lordicon.

## Páginas

| Arquivo | Conteúdo |
| --- | --- |
| `index.html` | Explica o que é lixo eletrônico e apresenta os principais tópicos do portal. |
| `causas.html` | Mostra fatores que aumentam a geração de lixo eletrônico. |
| `impactos.html` | Apresenta consequências ambientais e sociais do descarte incorreto. |
| `prevencao.html` | Sugere atitudes de consumo consciente, reutilização, reparo e descarte correto. |
| `coleta.html` | Permite pesquisar pontos de coleta a partir de estado e cidade. |

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- API de Localidades do IBGE
- Google Fonts
- Lordicon
- Google Maps Directions

## Como executar localmente

O projeto é um site estático Para executar, basta baixar o projeto e abrir o arquivo `index.html` no navegador.

> A busca de cidades, as fontes, os ícones animados e o botão de rota dependem de acesso à internet, pois usam serviços externos. Os dados dos pontos de coleta podem estar desatualizados pois eles foram coletados do site da Green Eletron em 2024.

## Como usar a busca de pontos de coleta

1. Acesse `coleta.html`.
2. Selecione um estado.
3. Aguarde o carregamento das cidades pela API do IBGE.
4. Selecione uma cidade.
5. Clique em `Pesquisar`.
6. Use `Como chegar` para abrir a rota no Google Maps.

## Estrutura do projeto

```text
.
├── .github
│   ├── preview.png
│   └── relatorio.pdf
├── assets
│   ├── images
│   │   ├── favicon.ico
│   │   └── logo.png
│   ├── scripts
│   │   └── script.js
│   └── style
│       └── estilo.css
├── causas.html
├── coleta.html
├── impactos.html
├── index.html
├── prevencao.html
└── README.md
```

## Créditos

- Dados de pontos de coleta: [Green Eletron](https://greeneletron.org.br/localizador)
- Municípios: [API de Localidades do IBGE](https://servicodados.ibge.gov.br/api/docs/localidades)
- Ícones animados: [Lordicon](https://lordicon.com/)
