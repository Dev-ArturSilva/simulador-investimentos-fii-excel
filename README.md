# Simulador de Investimentos em Fundos Imobiliários

## Sobre o projeto

Este projeto foi desenvolvido como parte da formação **Análise de Dados com Excel e IA**, da **DIO**, em um desafio voltado à criação de uma ferramenta de simulação de investimentos em fundos imobiliários utilizando o Microsoft Excel.

O objetivo foi construir uma ferramenta prática para simular investimentos em **Fundos de Investimento Imobiliário (FIIs)**. A planilha permite informar valores de entrada, aportes mensais, prazo e taxa de rendimento para estimar o patrimônio acumulado e os dividendos mensais ao longo do tempo.

Além da simulação financeira, a ferramenta apresenta uma sugestão de distribuição do investimento de acordo com o perfil selecionado pelo usuário.

> **Aviso:** este projeto possui finalidade exclusivamente educacional e não representa recomendação de investimento.

---

## Objetivos do desafio

- Criar uma ferramenta de simulação de investimentos no Excel;
- Aplicar cálculos financeiros de rendimento mensal;
- Calcular patrimônio acumulado e dividendos;
- Automatizar cenários de investimento;
- Utilizar funções, referências e recursos de validação de dados;
- Documentar o processo de desenvolvimento de forma clara e estruturada.

---

## Funcionalidades

### Configuração inicial

O usuário pode informar:

- Salário mensal;
- Taxa de rendimento estimada da carteira;
- Valor inicial do investimento;
- Valor do aporte mensal;
- Prazo do investimento em anos.

A planilha também calcula uma sugestão de investimento equivalente a **30% do salário informado**.

### Simulação do investimento

Com base nos dados preenchidos, a ferramenta calcula automaticamente:

- Patrimônio acumulado ao final do período;
- Estimativa de dividendos mensais;
- Crescimento do patrimônio com aportes recorrentes;
- Efeito dos juros compostos ao longo do tempo.

### Cenários de prazo

A ferramenta apresenta projeções para diferentes horizontes de investimento:

- 2 anos;
- 5 anos;
- 10 anos;
- 20 anos;
- 30 anos.

Para cada cenário são exibidos o patrimônio projetado e a estimativa de dividendos mensais.

### Perfil de investidor

O usuário pode selecionar um dos seguintes perfis por meio de uma lista suspensa:

- Conservador;
- Moderado;
- Agressivo.

Após a seleção, a planilha utiliza uma tabela auxiliar para sugerir a distribuição do aporte mensal entre diferentes categorias de FIIs:

- Fundos de Papel;
- Fundos de Tijolo;
- Fundos Híbridos;
- Fundos de Fundos — FOFs;
- Fundos de Desenvolvimento;
- Fundos de Hotelaria.

### Visualização da carteira

Um gráfico apresenta visualmente a distribuição sugerida entre as categorias de fundos imobiliários, facilitando a compreensão da composição da carteira simulada.

---

## Estrutura da planilha

### Simulador

Área principal utilizada pelo usuário. As células com **fundo branco** são editáveis e destinadas ao preenchimento das informações. As células com **fundo cinza** não devem ser alteradas, pois contêm fórmulas, resultados automáticos ou dados de apoio.

A planilha contém:

- Configurações financeiras;
- Campos de entrada;
- Resultado da simulação;
- Cenários de investimento;
- Seleção do perfil;
- Distribuição sugerida da carteira;
- Gráfico de composição.

### Base de apoio

Contém:

- Percentuais de distribuição por perfil;
- Chaves auxiliares para consulta;
- Projeções anuais de patrimônio;
- Projeções anuais de dividendos;
- Base utilizada nos cálculos automáticos.

---

## Fórmulas e recursos utilizados

Durante o desenvolvimento foram utilizados os seguintes recursos do Excel:

- **FV — Valor Futuro:** cálculo do patrimônio acumulado considerando taxa, prazo e aportes mensais;
- **VLOOKUP/PROCV:** busca dos percentuais sugeridos para cada perfil de investidor;
- **SUM/SOMA:** conferência do valor total distribuído;
- Referências absolutas e relativas;
- Intervalos nomeados;
- Validação de dados com lista suspensa;
- Formatação condicional;
- Formatação monetária e percentual;
- Gráfico de pizza;
- Cálculos com juros compostos.

### Exemplo conceitual do cálculo

```excel
=FV(taxa_mensal; quantidade_de_meses; -aporte_mensal) + valor_inicial
```

A estimativa dos dividendos mensais é calculada a partir do patrimônio acumulado:

```excel
=patrimonio_acumulado * taxa_de_rendimento_mensal
```

---

## Como utilizar

1. Abra o arquivo `Fundos de Investimento Imobiliário (FIIs) - EVOLUX INVEST.xlsx` no Microsoft Excel.
2. Preencha somente as células com **fundo branco**, que são as áreas editáveis da planilha.
3. Não altere as células com **fundo cinza**, pois elas possuem fórmulas, resultados automáticos ou informações de apoio.
4. Informe o salário e a taxa de rendimento da carteira.
5. Preencha o valor de entrada.
6. Informe quanto deseja investir mensalmente.
7. Defina o prazo do investimento em anos.
8. Consulte o patrimônio acumulado e os dividendos estimados.
9. Compare os cenários de curto, médio e longo prazo.
10. Selecione o perfil de investidor.
11. Analise a distribuição sugerida entre os tipos de FIIs.
12. Observe o gráfico para visualizar a composição da carteira.

---

## Tecnologias utilizadas

- Microsoft Excel;
- Fórmulas financeiras;
- Validação de dados;
- Formatação condicional;
- Gráficos;
- Automação de cálculos em planilhas.

---

## Aprendizados

Com o desenvolvimento deste projeto, foi possível praticar:

- Construção de simuladores financeiros;
- Organização de dados em planilhas;
- Aplicação de juros compostos;
- Utilização da função de valor futuro;
- Criação de cenários financeiros;
- Uso de tabelas auxiliares;
- Automatização de consultas;
- Criação de listas suspensas;
- Representação visual de resultados;
- Documentação técnica de projetos.

---

## Possíveis melhorias

Como evolução do projeto, podem ser implementados:

- Comparação entre diferentes taxas de rendimento;
- Consideração da inflação;
- Reinvestimento automático dos dividendos;
- Simulação de aportes crescentes;
- Inclusão de indicadores de risco;
- Dashboard com mais gráficos e indicadores;
- Histórico mensal da evolução patrimonial;
- Proteção das células que contêm fórmulas;
- Personalização automática de acordo com os objetivos do investidor.

---

## Autor

**Artur Silva**

Projeto desenvolvido para fins educacionais durante a formação **Análise de Dados com Excel e IA**, da **DIO**.
