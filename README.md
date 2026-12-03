🎬 Semantic Movie Search (busca-semantica-filmes)

Sistema de busca semântica de filmes a partir de descrições em linguagem natural, desenvolvido como projeto prático de IA Aplicada (Semana 10 — Bancos Vetoriais).

O objetivo é permitir que um usuário encontre o filme desejado descrevendo o enredo ou o tema com suas próprias palavras, sem precisar saber o título exato nem usar as mesmas palavras-chave cadastradas na sinopse.

🧠 Como Funciona

Diferente de uma busca literal tradicional (que depende da correspondência exata de palavras), a busca semântica representa textos como vetores numéricos em um espaço multidimensional:

Geração de Embeddings: O modelo pré-treinado paraphrase-multilingual-MiniLM-L12-v2 (via sentence-transformers) converte o título e a sinopse de cada filme em um vetor normalizado de 384 dimensões.

Indexação Vetorial: Os vetores, textos e metadados são armazenados em uma coleção em memória no ChromaDB, configurada com métrica de distância cosseno.

Consulta por Similaridade: A pergunta do usuário passa pelo mesmo modelo de embedding e o ChromaDB retorna os filmes mais próximos semanticamente (menor distância cosseno).

Nota: A aplicação atua exclusivamente como sistema de recuperação (retrieval) sobre o catálogo cadastrado, sem geração de texto ou invenção de sinopses.

🛠️ Tecnologias Utilizadas

Python 3

Sentence-Transformers (paraphrase-multilingual-MiniLM-L12-v2 — Hugging Face)

ChromaDB (Banco de dados vetorial em memória)

Google Colab / Jupyter Notebook

📂 Estrutura do Repositório

├── Notebook_Python_para_o_Colab.ipynb   # Código-fonte completo com instalação, indexação, busca e testes
├── busca_vetorial_filmes.pdf            # Apresentação executiva do projeto (3 slides)
└── README.md                            # Documentação do repositório


🚀 Como Executar

No Google Colab (Recomendado)

Abra o arquivo .ipynb diretamente no Google Colab.

Execute as células sequencialmente de cima para baixo (Ambiente de execução > Executar tudo).

A primeira célula instalará as dependências necessárias:

%pip -q install --no-warn-conflicts "sentence-transformers>=5,<6" "chromadb>=1.1,<2"


(Observação: Caso o Colab exiba alertas de conflito de pacotes pré-instalados como google-adk ou tweepy, eles podem ser ignorados ou silenciados com --no-warn-conflicts, pois não afetam a execução do projeto).

Localmente

pip install "sentence-transformers>=5,<6" "chromadb>=1.1,<2" jupyter
jupyter notebook


📊 Exemplo de Resultado

Consulta do usuário:

"Quero ver uma aventura com astronautas explorando outros mundos."

Busca literal (frase exata): nenhuma correspondência

Busca vetorial (Top 2):

[F01] Sinal de Órion. Uma tripulação viaja pelo espaço e descobre um planeta desconhecido ao receber um sinal misterioso. (menor distância cosseno)

[F04] A Floresta de Vidro. Uma jovem aprendiz de magia atravessa uma floresta encantada para salvar um dragão ferido.

Avaliação Automatizada

O notebook inclui uma bateria de 3 consultas de teste com gabarito (Ficção Científica, Mistério Policial e Comédia Gastronômica), alcançando 3/3 acertos na primeira posição (top-1).

⚠️ Limitações Conhecidas

Consultas fora de domínio: Como o banco vetorial sempre calcula a distância até os itens existentes, perguntas sem relação com cinema (ex.: "Qual é a previsão do tempo para amanhã?") ainda retornarão os filmes matematicamente mais próximos. Em um ambiente de produção, recomenda-se definir um limiar máximo de distância (threshold) para filtrar resultados irrelevantes.

👤 Autor

João Pedro Almeida

Projeto desenvolvido na disciplina de IA.
