# Calculadora de IMC

Calculadora de Índice de Massa Corporal (IMC) feita com HTML, CSS e JavaScript puro.

O usuário informa a altura e o peso. A calculadora mostra o valor do IMC e a classificação, com uma cor para cada faixa, e exibe uma tabela de referência.

## Funcionalidades

- Cálculo do IMC a partir da altura (m) e do peso (kg)
- Aceita números com vírgula (ex: `1,75` e `70,5`)
- Bloqueia a digitação de letras e símbolos nos campos
- Mostra a classificação com uma cor para cada faixa:
  - 🟢 Normal
  - 🟡 Magreza e Sobrepeso
  - 🟠 Obesidade
  - 🔴 Obesidade grave
- Tabela de classificações gerada dinamicamente pelo JavaScript
- Botão para limpar os campos e botão para voltar ao formulário

## Tabela de classificação

| IMC               | Classificação   | Obesidade (grau) |
| ----------------- | --------------- | ---------------- |
| Menor que 18,5    | Magreza         | 0                |
| Entre 18,5 e 24,9 | Normal          | 0                |
| Entre 25,0 e 29,9 | Sobrepeso       | I                |
| Entre 30,0 e 39,9 | Obesidade       | II               |
| Maior que 40,0    | Obesidade grave | III              |

## Tecnologias

- HTML5
- CSS3 (Flexbox)
- JavaScript (manipulação do DOM e eventos)
- Fonte [Lato](https://fonts.google.com/specimen/Lato) do Google Fonts

## Estrutura do projeto

```
CALCULADORA_IMC/
├── index.html
├── css/
│   └── styles.css
└── js/
    └── scripts.js
```

## Como executar

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   ```
2. Abra o arquivo `index.html` no navegador.

Também dá para abrir com a extensão **Live Server** do VS Code.

## O que aprendi

- Criar elementos HTML pelo JavaScript (`createElement` e `appendChild`)
- Usar `addEventListener` e `preventDefault()` em formulários
- Validar a entrada com expressões regulares (`replace` com regex)
- Mostrar e esconder seções com `classList.toggle`
- Organizar os dados em um array de objetos e reaproveitar esse array na tabela e no cálculo
