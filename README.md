# SatsPop

**Simuladores de educação financeira feitos com Vue 3, Nuxt 4 e TypeScript.**

Quanto sobra depois dos impostos? E se o preço de uma moeda cair pela metade? Criei o [SatsPop](https://satspop.com) para que qualquer pessoa possa testar essas hipóteses, mudar uma variável de cada vez e entender o que alterou o resultado.

[Experimentar o SatsPop](https://satspop.com) · [Arquitetura](#arquitetura) · [Testes](#testes) · [Sobre o autor](https://github.com/Diegocds)

[![Apresentação da renda fixa com o painel de juros ao lado do convite para simular um empréstimo](galeria/renda-fixa.png)](https://satspop.com/fixed-income)

## Quatro maneiras de explorar

| Simulador | Experimente |
| --- | --- |
| [Renda fixa](https://satspop.com/fixed-income) | Escolha um valor e mude o prazo para comparar os resultados bruto e líquido. |
| [Fundos imobiliários](https://satspop.com/fiis) | Escolha um imóvel no mapa e acompanhe o caminho do aluguel até o cotista. |
| [Ações](https://satspop.com/stocks) | Busque uma empresa e selecione um pregão para consultar preços e volume. |
| [Cripto](https://satspop.com/cripto) | Mantenha o valor inicial e varie o preço hipotético da moeda. |

[<img src="galeria/bairro.png" width="49%" alt="Mapa interativo do Bairro dos FIIs com três tipos de imóvel">](https://satspop.com/fiis) [<img src="galeria/acoes.png" width="49%" alt="Busca de ações e gráfico de preços por pregão">](https://satspop.com/stocks)

## Arquitetura

O Nuxt renderiza a página inicial no servidor. No navegador, os componentes Vue cuidam das interações e consultam as rotas da própria aplicação. O Nitro centraliza as consultas a serviços externos. Separei as regras de cálculo em módulos TypeScript para poder testá-las sem montar a interface.

| Camada | Responsabilidade |
| --- | --- |
| Vue 3, Nuxt 4 e Mavis UI | Formulários, gráficos e navegação entre os simuladores |
| TypeScript | Cálculos, validação de entradas e comparação de cenários |
| Nitro e Node.js | Consulta e normalização dos dados do Banco Central, Tesouro Direto e provedores de mercado |
| Memória e SQLite | Reutilização de respostas e recuperação de dados após reinicializações |

### O que acontece se o Banco Central ficar indisponível?

Quando o servidor reinicia, ele perde os dados em memória. Para que o simulador de renda fixa consiga responder mesmo se a primeira consulta falhar, guardo a última resposta válida em SQLite.

1. O servidor tenta atualizar os dados. Requisições simultâneas compartilham a mesma consulta.
2. Se a atualização falhar e o cache em memória estiver vazio, o servidor procura uma cópia válida de até dez dias.
3. Quando usa essa cópia, a interface indica a data em que os dados foram salvos. Se a cópia estiver vencida ou for inválida, o servidor informa a indisponibilidade.

### Como buscar um título sem saber o nome exato?

A busca de renda fixa reúne títulos do Tesouro e termos como “marcação a mercado”. Ela aceita texto sem acentos e permite navegar pelas sugestões com as setas, selecionar com Enter e fechar com Esc. Mesmo quando os preços estão indisponíveis, a pessoa ainda pode consultar os conceitos.

## A mesma simulação em duas telas

No desktop, os controles e o resultado ficam lado a lado. No celular, os campos aparecem em sequência. As duas capturas mostram o momento em que a pessoa ganha uma figurinha ao testar uma hipótese.

<p align="center">
  <img src="galeria/desktop.png" width="77%" alt="Simulador de cripto no desktop, com o resultado à esquerda, controles à direita e uma figurinha do álbum">
  <img src="galeria/celular.png" width="20%" alt="Simulador no celular com os controles de valor e preço em uma coluna e a figurinha conquistada">
</p>

As capturas do simulador de cripto são de testes em 1440 e 375 pixels de largura. As demais imagens são prévias dos módulos. Os valores ilustram a interface e podem diferir das cotações atuais.

## Testes

- **Cálculos** · Verifico a contagem de dias úteis, as faixas de impostos e o preço calculado de um título prefixado em relação a um valor de referência publicado pelo Tesouro.
- **Busca** · Verifico a correspondência entre termos e títulos, inclusive quando a consulta não contém acentos.
- **Recuperação** · Uso um banco SQLite temporário para verificar a substituição de uma resposta antiga e a rejeição de cópias vencidas ou inválidas.

---

Desenvolvido por [Diego Carlos da Silva](https://github.com/Diegocds). Este repositório apresenta o produto e as decisões técnicas. O código-fonte fica em um repositório separado.

[Visitar o SatsPop](https://satspop.com)
