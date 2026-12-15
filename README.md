# Estudo de Disciplinas Semelhantes do ICMC-USP

## Resumo

Coleta no JúpiterWeb as ementas, os programas e os requisitos das disciplinas do catálogo do ICMC e das grades de 12 cursos de graduação ligados ao instituto, consolida as disciplinas equivalentes e compara seus textos. Os resultados estão disponíveis em [`index.html`](https://gcarbs1.github.io/study-icmc/):

- **Disciplinas.** 636 registros coletados resultam em 528 disciplinas únicas, depois de unir códigos com o mesmo nome ou o mesmo texto.
- **Tópicos.** Embeddings `gemini-embedding-001` (768 dimensões) e BERTopic (UMAP + HDBSCAN) agrupam as disciplinas em 26 tópicos, mostrados em um mapa de vizinhanças e em nuvens de palavras.
- **Semelhança.** O cosseno entre embeddings ordena as disciplinas mais parecidas com uma disciplina de referência, com um limiar ajustável.
- **Cursos.** A grade de cada curso aparece com seus requisitos, e um treemap mostra a carga horária por tópico.

Projeto da disciplina SCC5836 Visualização Computacional (ICMC-USP, 2026/2). O relatório final está em `report/relatorio.pdf`.

## Estrutura

- `notebooks/00-data_collection.ipynb`: coleta o catálogo, as grades, as páginas das disciplinas e os requisitos.
- `notebooks/01-data_processing.ipynb`: normaliza os textos, detecta equivalências e exporta uma linha por disciplina única.
- `notebooks/02-methodology.ipynb`: calcula os embeddings, os tópicos, a semelhança e a carga por tópico, e gera os dados do site.
- `data/raw/`: páginas originais do JúpiterWeb (`jupiter/`) e tabelas extraídas.
- `data/processed/`: disciplinas únicas, tópicos, arestas de semelhança, requisitos, auditorias e o cache dos embeddings.
- `index.html` e `html/`: site estático em D3.js, com estilos, fontes, bibliotecas e dados (`html/data/disciplinas.js`).
- `report/`: relatório em LaTeX (classe USPSC), figuras e PDF.
- `docs/enunciado.pdf`: enunciado do projeto.

## Configuração

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Execute os notebooks em ordem. O notebook 02 reutiliza `data/processed/embeddings.npz`; para gerar os embeddings de novo, copie `.env.example` para `.env`, preencha `GEMINI_API_KEY` e defina `REFRESH_EMBEDDINGS = True`. Para abrir o site localmente:

```bash
python3 -m http.server 8000
```

## Saídas

| arquivo | conteúdo |
|---|---|
| `data/processed/subjects.csv` | uma linha por disciplina única, com códigos, departamento, créditos e carga horária |
| `data/processed/duplicates.csv` | pares de códigos unidos e a regra usada |
| `data/processed/topics.csv`, `topic_dictionary.csv` | tópicos e suas palavras |
| `data/processed/subject_topics.csv` | tópico, posição no mapa e vizinho mais próximo de cada disciplina |
| `data/processed/similarity_edges.csv` | arestas da rede de semelhança |
| `data/processed/subject_requisites.csv`, `course_requisites.csv` | requisitos entre disciplinas, por curso e consolidados |
| `data/processed/course_topic_hours.csv` | carga horária de cada curso por tópico |
| `html/data/disciplinas.js` | dados do site |
| `report/relatorio.pdf` | relatório final |
