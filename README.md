# Classificação de células sanguíneas com CNN

Projeto para disciplina de Tópicos Avançados em Sistemas Inteligentes, UESB. Compara três redes convolucionais compactas para identificar hemácias infectadas pelo parasita da malária em pacientes ausentes do treinamento.

## Executar

Abra Malaria_CNN_1_0.ipynb no Google Colab e execute as células em ordem. O notebook baixa a [coleção oficial da NLM e seus mapeamentos por paciente](https://data.lhncbc.nlm.nih.gov/public/Malaria/) e verifica os hashes dos arquivos. O modo padrão usa a base completa. As versões das principais bibliotecas usadas na execução em CPU estão em requirements.txt.

## Experimento

São 27.558 imagens de 200 pacientes. Treino, validação e teste contêm, respectivamente, 140, 30 e 30 pacientes distintos. A CNN larga obteve F1 de 0,9520 na validação. No teste, classificou corretamente 3.938 das 4.090 células, com acurácia de 96,28%, sensibilidade de 95,11% e especificidade de 97,45%. A partição de teste já havia sido examinada em uma etapa exploratória.

## Arquivos

- resultados/checkpoints/cnn_larga.pt contém os pesos da configuração vencedora.
- resultados/selecao_final.json e normalizacao.json registram a seleção e as estatísticas RGB.
- resultados/tabelas contém a divisão dos dados, a comparação na validação e as métricas no teste.
- entrega contém o artigo e a apresentação em PDF.
