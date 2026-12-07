# Análise de dados educacionais: fatores associados ao desempenho dos estudantes

Projeto desenvolvido para o Desafio 2 da trilha de Ciência de Dados do Trilhas Inova.

## Autora

- Lanay Costa

Projeto realizado individualmente. As etapas de seleção da base, preparação, análise exploratória, visualização, teste de hipótese, interpretação e documentação foram organizadas em um único trabalho individual.

## Objetivo e contexto

Investigar associações com o desempenho escolar para subsidiar o acompanhamento pedagógico e ações de incentivo aos hábitos de estudo.

## Base de dados

**Desempenho estudantil** (*Student Performance*, título original) — repositório de dados da Universidade da Califórnia em Irvine (UCI). Foi utilizado `dados/student-por.csv`, com 649 registros e 33 colunas referentes à disciplina de Português em duas escolas portuguesas. O arquivo original foi mantido sem alterações.

Fonte: https://archive.ics.uci.edu/dataset/320/student-performance  
DOI: https://doi.org/10.24432/C5TG7T  
Licença dos dados: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Perguntas investigadas

1. Existe diferença nas médias das notas finais entre estudantes com menor e maior tempo de estudo?
2. Quais fatores apresentam maior associação com o desempenho final?
3. Como estão distribuídas as notas finais dos estudantes?

## Metodologia

Análise exploratória em Python (Pandas, NumPy, Matplotlib, Seaborn e SciPy), com tabelas, gráficos e explicações em português, com verificação de qualidade dos dados, estatística descritiva, gráficos, correlação de Spearman e teste t de Welch bilateral (α = 0,05).

## Principais resultados

- A base contém 649 registros, sem valores ausentes ou linhas duplicadas.
- A maior média por categoria de estudo foi 13,23 pontos (5 a 10 horas semanais); a menor foi 10,84 (menos de 2 horas).
- Os grupos de menor e maior tempo de estudo tiveram médias de 11,58 e 13,18, respectivamente. O teste t de Welch (t = -5,8930; p ≈ 1,247 × 10⁻⁸) indicou diferença estatisticamente significativa de 1,60 ponto (IC 95%: 1,07 a 2,14).
- As notas do segundo e do primeiro período apresentaram as associações mais fortes com a nota final (Spearman: 0,944 e 0,883). As reprovações anteriores apresentaram associação negativa (-0,448).
- A nota final média foi 11,91. Pelas faixas analíticas adotadas, 54,70% dos estudantes apresentaram desempenho regular e 15,41%, insuficiente.

Um resultado inesperado foi a média de 13,06 no grupo de mais de dez horas, inferior à de 13,23 no grupo de cinco a dez horas. Essa diferença específica não foi testada separadamente.

Os resultados sugerem a importância do acompanhamento pedagógico, mas não demonstram causalidade nem podem ser generalizados automaticamente a outras escolas. As faixas de desempenho são critérios deste projeto, não classificações oficiais.

## Estrutura do repositório

```text
analise-desempenho-estudantes/
├── dados/
│   └── student-por.csv
├── analise_de_desempenho_estudantil.ipynb
└── README.md
```

## Como executar

1. Baixe o repositório completo ou faça uma cópia pelo Git.
2. Abra um terminal no diretório do projeto e instale as dependências, se necessário: `pip install pandas numpy matplotlib seaborn scipy jupyter`.
3. Abra o notebook com `jupyter notebook` e execute todas as células, mantendo a pasta `dados/` ao lado do notebook.
4. No Google Colab, carregue o notebook e crie a pasta `dados` no ambiente de execução, colocando o CSV original dentro dela. Em seguida, reinicie o ambiente e execute todas as células (se o ambiente for excluído, envie o CSV novamente).

O arquivo de análise (notebook) usa `pd.read_csv('dados/student-por.csv', sep=';')` e não depende de downloads durante a análise.
