# Agrupamento-de-Municipios-do-Brasil-por-IDHM
Estudo para o trabalho final de Aprendizado de Máquina Não-Supervisionado(IMD3003)da UFRN. Consta numa aplicação das técnicas aprendidas na disciplina para a visualização do agrupamento dos municípios brasileiros e verificação se esses coencidem com as regiões administrativas/geográficas ou se emergem clusters transversais de desenvolvimento. 

# Dados
Todos os dados utilizados nesse projeto foram retirados da plataforma Atlas Brasil(https://www.atlasbrasil.org.br/). 
Foram utilizados os dados do censos 1991, 2000 e 2010, com os indicadores de IDHM, IDHM Renda, IDHM Educação e IDHM Longetividade.

## 🛠️ Técnicas Utilizadas

O pipeline analítico do projeto engloba:
- **Pré-processamento:** Limpeza, tratamento de valores ausentes e padronização (StandardScaler) das variáveis.
- **Redução de Dimensionalidade:** Aplicação de métodos como PCA e/ou UMAP para visualização e suporte ao espaço vetorial.
- **Agrupamento (Clustering):** Comparação entre algoritmos de famílias diferentes (ex: K-Means baseado em centroides e DBSCAN ou Agrupamento Hierárquico baseados em densidade/hierarquia).
- **Avaliação e Interpretação:** Uso de métricas de validação (como *Silhouette* e *Davies-Bouldin*), análise de sensibilidade a hiperparâmetros/sementes e interpretação dos perfis formados e dos ruídos/outliers.

# Participante
## Felipe Augusto Lemos Barreto
LinkedIn: www.linkedin.com/in/felipe-augusto-lemos-barreto-478814329 
