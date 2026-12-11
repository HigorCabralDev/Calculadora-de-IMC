# Calculadora de IMC

🔗 **Acesse o site:** https://higorcabraldev.github.io/Calculadora-de-IMC/

Aplicação web que calcula o Índice de Massa Corporal (IMC) a partir da altura e do peso. O resultado é exibido com uma casa decimal, uma classificação destacada por cor e uma tabela de referência.

## Como executar

1. Na pasta do projeto, abra o arquivo `index.html` no navegador.
2. Informe a altura em metros e o peso em quilogramas. Use vírgula nos valores decimais.
3. Clique em **Calcular** para ver o resultado. Use **Limpar** para apagar os campos ou **Voltar** para fazer outro cálculo.

Por exemplo, com **1,75 m** e **70,5 kg**, a calculadora exibe **23.0** e a classificação **Normal**.

## Como funciona

O JavaScript filtra os campos para manter apenas dígitos e vírgulas. Depois, calcula o IMC dividindo o peso pela altura ao quadrado. O mesmo conjunto de dados é usado para classificar o resultado arredondado e gerar a tabela na página.

| IMC calculado | Classificação | Cor do resultado |
| --- | --- | --- |
| Até 18,4 | Magreza | 🟡 Amarelo |
| 18,5 a 24,9 | Normal | 🟢 Verde |
| 25,0 a 29,9 | Sobrepeso | 🟡 Amarelo |
| 30,0 a 39,9 | Obesidade | 🟠 Laranja |
| 40,0 a 99,0 | Obesidade grave | 🔴 Vermelho |

Na versão atual, valores de IMC acima de 99,0 ficam fora das faixas do código e a tela de resultado não é exibida.

## Tecnologias e arquivos

- `index.html` — estrutura do formulário e da área de resultados.
- `css/styles.css` — layout com Flexbox, fonte Lato e cores das classificações.
- `js/scripts.js` — cálculo, eventos dos botões e geração da tabela.

## O que aprendi

- Tratar eventos de formulário com `addEventListener` e `preventDefault()`.
- Filtrar entradas com expressões regulares.
- Criar elementos HTML com `createElement` e `appendChild`.
- Alternar entre formulário e resultado com `classList.toggle`.
