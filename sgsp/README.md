# SGSP — organização independente de saúde pessoal

Versão 1.0. Este diretório contém somente documentação técnica genérica, sem prontuários, identificadores, links privados ou credenciais. O armazenamento clínico é independente de Gus, Hub, TioGu, servidor ou modelo de IA.

## Contrato operacional
- O arquivo raiz README da instalação local é o ponto de entrada.
- Preservar documento original, transcrição clínica integral, dados JSON e análise separada. Para séries densas, incluir CSV.
- Identificador estável por exame; data real ISO 8601; preservar precisão mensal quando dia desconhecido.
- Indexar por exame e parâmetro; dados estruturados são fonte de comparação, índices são derivados.
- Não imputar resultados censurados: preservar valor original, operador e limite; valor numérico nulo. Não transformar qualitativo em zero.
- Registrar fonte, página/linha, método, unidade, referência e contexto; marcar ausente/ilegível. Separar valor medido, calculado e hipótese.
- Validar esquema e conferir todas as páginas. Legado sem documento original deve ser marcado não validado.
- MAPA: séries temporais, períodos, estatísticas, referências, diário; imagem: órgão, região, lateralidade, dimensão, certeza, achados negativos, técnica e laudo.
- Comparar apenas parâmetros compatíveis; reconciliar duplicidades de laudos evolutivos.
- Não registrar dados clínicos identificáveis em repositório público; verificar privacidade e permissões antes de qualquer transferência.
- Operações de escrita precisam de confirmação por leitura. Não apagar originais; manter trilha de alterações.

O armazenamento clínico privado é separado desta documentação.