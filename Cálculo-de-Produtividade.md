# 📊 Cálculo de Produtividade Operacional

## 📌 Visão geral

Este projeto foi desenvolvido em **Python** com o objetivo de automatizar o cálculo de produtividade operacional a partir de informações fornecidas pelo usuário.

A aplicação faz parte do repositório **Mini Projetos Indústria 2026** e representa um dos primeiros projetos desenvolvidos com foco na aplicação prática de programação em problemas encontrados em operações industriais e logísticas.

---

## 🎯 Objetivo

O objetivo principal é transformar um cálculo operacional que poderia ser realizado manualmente em uma pequena aplicação capaz de:

* Receber os dados da operação;
* Processar automaticamente as informações;
* Calcular a produtividade;
* Apresentar o resultado ao usuário;
* Reduzir a possibilidade de erros de cálculo.

---

## 🚚 Contexto operacional

Na área de operações, a produtividade é um dos indicadores utilizados para avaliar o desempenho de uma atividade.

Dependendo da operação, podem ser analisadas informações como:

* Quantidade produzida;
* Quantidade movimentada;
* Horas trabalhadas;
* Quantidade de colaboradores;
* Produtividade por hora;
* Produtividade por colaborador.

A automação desses cálculos permite reduzir atividades manuais e agilizar a obtenção dos indicadores.

---

# 🧮 Lógica do cálculo

A lógica básica utilizada para calcular a produtividade é:

```text
Produtividade = Quantidade produzida ÷ Horas trabalhadas
```

### Exemplo

Considerando:

```text
Quantidade produzida = 1.200 unidades
Horas trabalhadas = 6 horas
```

Temos:

```text
1.200 ÷ 6 = 200 unidades/hora
```

Resultado:

```text
Produtividade = 200 unidades/hora
```

---

# 📥 Entradas

O programa recebe informações fornecidas pelo usuário através do terminal.

Exemplo:

```text
Quantidade produzida:
Horas trabalhadas:
Quantidade de colaboradores:
```

Essas informações são utilizadas para realizar os cálculos necessários.

---

# ⚙️ Processamento

O fluxo básico da aplicação é:

```text
┌─────────────────────┐
│ Entrada dos dados   │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Validação           │
│ das informações     │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Cálculo             │
│ da produtividade    │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Resultado            │
│ apresentado          │
└─────────────────────┘
```

---

# 📤 Saída

Após o processamento, o programa apresenta ao usuário o resultado do cálculo.

Exemplo:

```text
Quantidade produzida: 1200
Horas trabalhadas: 6

Produtividade: 200 unidades/hora
```

---

# 🧠 Conceitos de Python utilizados

O projeto foi desenvolvido utilizando conceitos fundamentais da linguagem Python, incluindo:

* Variáveis;
* `input()`;
* `print()`;
* Conversão de tipos;
* Operações matemáticas;
* Estruturas condicionais;
* Validação de informações;
* Formatação de resultados.

---

# 💻 Exemplo de lógica

Uma implementação simplificada da lógica pode ser representada por:

```python
quantidade = float(input("Digite a quantidade produzida: "))
horas = float(input("Digite as horas trabalhadas: "))

produtividade = quantidade / horas

print(f"Produtividade: {produtividade:.2f} unidades/hora")
```

---

# 🔎 Exemplo prático

### Entrada

```text
Digite a quantidade produzida: 2400
Digite as horas trabalhadas: 8
```

### Processamento

```text
2400 ÷ 8
```

### Resultado

```text
Produtividade: 300.00 unidades/hora
```

---

# 🚀 Possibilidades de evolução

Embora o projeto tenha sido desenvolvido inicialmente como uma aplicação simples para aprendizado, sua lógica pode evoluir para uma ferramenta mais completa.

Possíveis melhorias:

* Interface gráfica;
* Aplicação web;
* Cadastro de operações;
* Banco de dados;
* Histórico dos indicadores;
* Comparação entre períodos;
* Metas de produtividade;
* Dashboard;
* Exportação para Excel;
* Integração com Power BI;
* Integração com sistemas corporativos.

---

# 📈 Evolução futura

Uma possível evolução da aplicação seria transformar o cálculo simples em um sistema de acompanhamento de produtividade:

```text
Dados operacionais
        ↓
Python
        ↓
Banco de dados
        ↓
Processamento
        ↓
Indicadores
        ↓
Dashboard
        ↓
Tomada de decisão
```

Dessa forma, o projeto poderia deixar de ser apenas uma calculadora e passar a funcionar como uma ferramenta de **controle e análise operacional**.

---

# 🎓 Aprendizado

Este projeto representa uma etapa prática do meu aprendizado em Python.

Mais do que desenvolver um cálculo matemático, o objetivo foi praticar o processo de transformar uma necessidade operacional em uma solução programável.

**Problema → Lógica → Código → Resultado**

---

## 🔗 Projeto

Repositório:

`UlyssonFN/Mini_Projetos_Industria_2026`

---

## 👨‍💻 Autor

**Ulysson Fontenele**

Projeto desenvolvido em 2026 como parte da evolução prática em **Python, Engenharia de Software, Dados e Logística**.
