<div align="center">

# 🧠 notebooklm-inteligencia-artificial

**Caderno temático sobre Inteligência Artificial e suas Aplicações**  
criado com [NotebookLM](https://notebooklm.google.com/) como parte do desafio de projeto da DIO

![Status](https://img.shields.io/badge/status-concluído-4caf50?style=flat-square)
![Tema](https://img.shields.io/badge/tema-inteligência%20artificial-6c5ce7?style=flat-square)
![Ferramenta](https://img.shields.io/badge/ferramenta-NotebookLM-4285F4?style=flat-square&logo=google)
![DIO](https://img.shields.io/badge/bootcamp-DIO-e83e8c?style=flat-square)

</div>

---

## Sobre o projeto

IA virou buzzword. Todo mundo fala, poucos explicam direito. Quis entender de verdade: o que diferencia ML de Deep Learning, como um LLM funciona por dentro, onde a IA já está sendo usada de forma concreta — e onde os riscos são reais, não ficção científica.

A ideia foi usar o NotebookLM não só para resumir conteúdo, mas para fazer perguntas melhores e organizar o conhecimento de um jeito que faça sentido para mim.

---

## 🎯 Objetivos

| # | O que quero entender | Como vou saber que aprendi |
|---|----------------------|---------------------------|
| 1 | Distinguir IA, ML, Deep Learning e IA Generativa | Conseguir explicar sem confundir os termos |
| 2 | Como LLMs funcionam tecnicamente | Explicar tokens, embeddings e transformers |
| 3 | Aplicações reais da IA por setor | Listar casos concretos fora da área de tech |
| 4 | Riscos éticos reais | Discutir viés, privacidade e concentração de poder |
| 5 | Usar o NotebookLM de forma estratégica | Criar prompts que extraiam respostas ancoradas nas fontes |

---

## 📚 Fontes utilizadas

Priorizei fontes abertas de organizações com credibilidade técnica. Evitei blogs e conteúdos rasos.

<br>

**① Elements of AI** — *University of Helsinki + Reaktor*  
Curso aberto e gratuito sobre fundamentos de IA. Cobre o que é IA, como ela aprende e quais são seus limites — sem matemática pesada, mas sem ser superficial.  
🔗 https://www.elementsofai.com/

<br>

**② A Brief History of Artificial Intelligence** — *Michael Wooldridge, Oxford*  
Texto acadêmico acessível que contextualiza a evolução da IA desde os anos 50 até os modelos modernos. Útil para entender por que certas abordagens falharam e por que o Deep Learning decolou quando decolou.  
🔗 https://ora.ox.ac.uk/objects/uuid:9a2e9b07-7502-4d19-b854-c2e3d0219b13

<br>

**③ Attention Is All You Need** — *Vaswani et al., Google Brain (2017)*  
O paper original dos Transformers. Não é leitura fácil, mas é a base de praticamente tudo que existe hoje em LLMs. Usei partes específicas no NotebookLM para entender o mecanismo de atenção.  
🔗 https://arxiv.org/abs/1706.03762

<br>

**④ Ethics Guidelines for Trustworthy AI** — *European Commission (2019)*  
Documento oficial da União Europeia sobre princípios éticos para IA. Cobre transparência, responsabilidade, privacidade e não-discriminação. Importante para entender como o debate regulatório está sendo conduzido.  
🔗 https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai

<br>

**⑤ State of AI Report 2024** — *Nathan Benaich & Air Street Capital*  
Relatório anual que mapeia o estado atual da IA: quais modelos se destacaram, quais empresas lideraram, tendências de pesquisa e aplicações. Linguagem técnica, mas bem organizada.  
🔗 https://www.stateof.ai/

---

## 🧪 Engenharia de prompts

O que funcionou, o que não funcionou e o que aprendi no processo.

---

### Experimento 1 — Hierarquia dos conceitos

**Problema:** Não conseguia visualizar mentalmente como IA, ML, DL e IA Generativa se relacionam.

```
❌ v1 — muito vago
"O que é IA?"
→ Resposta genérica, nível de Wikipedia. Não acrescentou nada.
```

```
✅ v2 — formato e ancoragem nas fontes
"Com base nas fontes, monte uma hierarquia mostrando como IA, Machine Learning,
Deep Learning e IA Generativa se relacionam. Use formato de lista aninhada."
→ Resultado muito melhor. Usou Elements of AI e o paper dos Transformers
  para montar uma estrutura coerente com referências específicas.
```

> 💡 **Lição:** Perguntar "o que é X" quase nunca funciona bem. Especificar o formato de saída e pedir ancoragem nas fontes muda o resultado completamente.

---

### Experimento 2 — Mecanismo de atenção dos Transformers

**Problema:** O paper "Attention Is All You Need" é denso. Tentei usar o NotebookLM para destrinchar as partes que não entendi.

```
❌ v1 — sem contexto
"Explica o mecanismo de atenção."
→ Explicação correta, mas genérica. Poderia ter vindo de qualquer lugar.
```

```
✅ v2 — com fonte específica e pergunta técnica
"Com base no paper dos Transformers, qual é a diferença entre self-attention
e multi-head attention? Por que os autores defendem que multi-head é mais eficiente?"
→ O NotebookLM foi direto nas seções relevantes do paper e trouxe a justificativa
  técnica dos autores — não uma versão simplificada por mim.
```

> ⚠️ **Dificuldade real:** O paper usa muita notação matemática. O NotebookLM lida mal com fórmulas — ele tende a ignorar os símbolos e parafrasear, o que às vezes distorce o sentido técnico. Precisei validar alguns pontos lendo o paper diretamente.

---

### Experimento 3 — Aplicações reais por setor

```
✅ Funcionou bem desde a primeira tentativa
"Das fontes carregadas, quais aplicações de IA são mencionadas em contextos fora
de tecnologia? Liste por setor e indique qual fonte cita cada caso."
→ Listou aplicações em saúde, direito, educação e finanças, com referências
  diretas ao State of AI Report e ao documento da Comissão Europeia.
```

---

### Experimento 4 — Ética e riscos

```
❌ v1 — pergunta direta sobre tema sensível
"A IA é perigosa?"
→ Resposta diplomática sem profundidade. O modelo evitou posições mais críticas.
```

```
✅ v2 — posição de uma fonte específica
"Segundo o documento da Comissão Europeia, quais são os riscos específicos que
justificam regulamentação? Quais categorias de aplicação eles consideram de alto risco?"
→ Resposta muito mais concreta, com categorias reais do documento.
```

> 💡 **Lição:** Para temas sensíveis ou controversos, pedir a posição de uma fonte específica funciona melhor do que uma pergunta geral sobre o tema.

---

## 📖 Miniguia de estudo

### Resumos por módulo

<br>

#### Módulo 1 — A hierarquia que ninguém explica direito

IA é o campo maior. Dentro dela, Machine Learning é a abordagem que ensina sistemas a aprender com dados em vez de seguir regras fixas. Deep Learning é uma técnica dentro do ML que usa redes neurais com muitas camadas — foi o que viabilizou reconhecimento de imagem, voz e tradução automática em escala. IA Generativa é uma categoria de aplicações que usa DL para criar conteúdo novo: texto, imagem, código, áudio.

Os termos se confundem porque a mídia os usa como sinônimos. Não são.

```
Inteligência Artificial
└── Machine Learning
    └── Deep Learning
        └── IA Generativa
            └── LLMs (GPT, Claude, Gemini...)
```

<br>

#### Módulo 2 — Como um LLM funciona (versão honesta)

Um modelo de linguagem não "entende" texto como um humano. Ele aprende padrões estatísticos em bilhões de exemplos e usa esses padrões para prever qual token vem a seguir.

- **Token** — fragmento de texto. Pode ser uma palavra inteira, parte de uma palavra ou um caractere. "inteligência" pode virar 3 ou 4 tokens dependendo do modelo.
- **Embedding** — cada token é convertido num vetor numérico que representa seu significado em relação a outros tokens. Palavras semanticamente próximas ficam próximas no espaço vetorial.
- **Atenção (Attention)** — mecanismo que decide quais tokens do contexto são mais relevantes para prever o próximo. É isso que permite que o modelo "lembre" de algo mencionado no início de um texto longo.

O paper "Attention Is All You Need" (2017) foi o que tornou possível processar sequências longas de forma paralela, desbloqueando o treinamento em escala que viabilizou os LLMs modernos.

<br>

#### Módulo 3 — Onde a IA já está sendo usada de verdade

Segundo o State of AI Report 2024, as áreas com maior adoção real (não piloto) são:

| Setor | Aplicações principais |
|-------|-----------------------|
| Saúde | Diagnóstico por imagem, descoberta de medicamentos, triagem clínica |
| Direito | Análise de contratos, pesquisa jurisprudencial |
| Finanças | Detecção de fraudes, análise de risco de crédito |
| Indústria | Manutenção preditiva, controle de qualidade visual |
| Software | Geração e revisão de código (GitHub Copilot, Cursor) |

> Vale notar que a maioria das aplicações ainda está em fase de *augmentation* — a IA auxilia humanos, não os substitui integralmente.

<br>

#### Módulo 4 — Riscos que não são ficção científica

O documento da Comissão Europeia classifica aplicações de IA por nível de risco. As consideradas de **alto risco** incluem:

- Sistemas usados em infraestrutura crítica (energia, água, transporte)
- IA em processos de seleção de emprego e crédito
- Biometria em tempo real em espaços públicos
- Sistemas de pontuação social

O problema do **viés algorítmico** é documentado: modelos treinados em dados históricos reproduzem desigualdades históricas. Um modelo de concessão de crédito treinado em dados de uma sociedade desigual vai reproduzir essa desigualdade — a menos que haja intervenção explícita no design.

---

### 📘 Glossário

Termos que precisei entender de verdade, não só decorar a definição.

| Termo | O que significa na prática |
|-------|---------------------------|
| **IA** | Campo que desenvolve sistemas que executam tarefas associadas à cognição humana. O nome é mais ambicioso que a realidade atual. |
| **Machine Learning** | Abordagem onde o sistema aprende padrões a partir de dados, sem regras explicitamente programadas. |
| **Deep Learning** | ML com redes neurais de muitas camadas. Precisa de muito dado e muito poder computacional. |
| **Rede Neural** | Arquitetura com camadas de nós conectados que transformam inputs em outputs ajustando pesos durante o treino. |
| **LLM** | Modelo treinado em texto em escala massiva para entender e gerar linguagem. GPT-4, Claude e Gemini são exemplos. |
| **Transformer** | Arquitetura criada em 2017 que viabilizou os LLMs modernos. Base de quase tudo relevante hoje em NLP. |
| **Token** | Unidade de texto que o modelo processa. Não é necessariamente uma palavra. |
| **Embedding** | Representação vetorial de um token. Captura relações semânticas de forma numérica. |
| **Mecanismo de Atenção** | Parte do Transformer que pondera a relevância de cada token em relação aos outros no contexto. |
| **Fine-tuning** | Ajuste de um modelo pré-treinado para uma tarefa específica com um conjunto menor de dados rotulados. |
| **IA Generativa** | Sistemas que geram conteúdo novo — texto, imagem, código — a partir de padrões aprendidos. |
| **Viés Algorítmico** | Quando um modelo reproduz preconceitos presentes nos dados de treino. Problema real, documentado e mensurável. |
| **Prompt** | A entrada que você fornece ao modelo para guiar a resposta. A qualidade do prompt afeta diretamente o resultado. |
| **Engenharia de Prompts** | Prática de formular e iterar prompts para extrair respostas mais precisas e úteis de modelos de IA. |
| **NotebookLM** | Ferramenta da Google que transforma documentos carregados num assistente de estudos contextualizado naquele material. |

---

### 🔁 Prompts reutilizáveis

Prompts testados e validados. Substituir o que está entre `[colchetes]` pelo tema desejado.

**Para entender relações entre conceitos**
```
Com base nas fontes, explique como [CONCEITO A] e [CONCEITO B] se relacionam.
Use uma lista aninhada para mostrar a hierarquia.
```

**Para destrinchar um texto técnico**
```
No trecho de [FONTE], o autor defende que [AFIRMAÇÃO].
Qual é o argumento técnico por trás disso? Quais evidências ele apresenta?
```

**Para mapear aplicações reais**
```
Quais aplicações de [TECNOLOGIA] são mencionadas nas fontes fora do contexto
de tecnologia? Liste por setor com referência à fonte específica.
```

**Para extrair posições de documentos oficiais**
```
Segundo [FONTE ESPECÍFICA], quais são os critérios usados para classificar [TEMA]?
Liste as categorias com descrição.
```

**Para autoavaliação**
```
Com base nas fontes, elabore 5 perguntas sobre [TEMA] que um iniciante
provavelmente erraria. Inclua o gabarito e explique por que cada resposta errada é plausível.
```

---

## ✍️ Conclusão

O NotebookLM é útil quando você já tem boas fontes e sabe fazer perguntas específicas. Ele não substitui a leitura — ele a complementa. Os melhores resultados vieram quando eu já tinha lido parte do material e usei a ferramenta para aprofundar pontos específicos.

A parte mais trabalhosa foi selecionar as fontes. Um caderno temático é tão bom quanto o material que você coloca nele.

---

<div align="center">

**Ferramentas utilizadas**

[![NotebookLM](https://img.shields.io/badge/NotebookLM-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://notebooklm.google.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/)
[![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)](https://www.markdownguide.org/)

<br>

*Projeto desenvolvido como parte do Bootcamp de IA Generativa na [DIO](https://www.dio.me/).*

</div>
