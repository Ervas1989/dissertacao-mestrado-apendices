# Apêndices da Dissertação de Mestrado

**Impacto dos Sistemas de Certificação de Qualidade nos Pequenos Produtores Agrícolas na Agricultura Sustentável em Portugal**

Ervaldo Jorge dos Santos (N.º 74273)
Mestrado em Gestão Sustentável de Espaços Rurais
Faculdade de Ciências e Tecnologia, Universidade do Algarve, 2025/2026
Orientação: Prof. Dr. Luís Miguel de Amorim Ferreira Fernandes Nunes

---

Este repositório reúne as versões integrais dos apêndices da dissertação, a base de dados do inquérito, o script R e o guia que explica cada passo da análise. No texto da dissertação, cada apêndice é referido pela sua letra (por exemplo, «ver Apêndice E»); essa letra corresponde ao ficheiro indicado abaixo.

## Apêndices

| Apêndice | Conteúdo | Ficheiro |
|---|---|---|
| A | Análise qualitativa da Secção 13 (pergunta aberta): transcrição, codificação, análise léxica e diagramas de rede | [Apendice_A_Analise_Qualitativa_Seccao13.pdf](Apendice_A_Analise_Qualitativa_Seccao13.pdf) |
| B | Recolha, validação e tratamento dos dados, incluindo o exemplar do formulário | [Apendice_B_Recolha_e_Tratamento_de_Dados.pdf](Apendice_B_Recolha_e_Tratamento_de_Dados.pdf) |
| C | Tabela de correspondência e matriz de cruzamento | [Apendice_C_Tabela_de_Correspondencia_e_Matriz_de_Cruzamento.pdf](Apendice_C_Tabela_de_Correspondencia_e_Matriz_de_Cruzamento.pdf) |
| D | Análise comparativa estrutural: gráficos aluviais e boxplots | [Apendice_D_Analise_Estrutural_Aluviais_e_Boxplots.pdf](Apendice_D_Analise_Estrutural_Aluviais_e_Boxplots.pdf) |
| E | Análise estatística inferencial: as 41 hipóteses nulas (H0.1–H0.41), as análises complementares de H2 e H5, os resultados dos testes e a memória de cálculo (secção E.10.4), com índice de tabelas | [Apendice_E_Analise_Estatistica_Inferencial_H0.1_H0.41.pdf](Apendice_E_Analise_Estatistica_Inferencial_H0.1_H0.41.pdf) |
| F | Base de dados do inquérito (Excel): respostas, dados brutos, tabela de cobertura (com a fonte de cada pergunta) e tabela de correspondência, cálculo detalhado das medidas (codificação, reescala, exemplos e fundamentação), escolhas múltiplas opção a opção, memória de cálculo das percentagens, matriz de cruzamento (com o quadro-síntese das medidas), matriz de Spearman e robustez dos resultados | [Apendice_F_Estudo_Matriz_Corrigida.xlsx](Apendice_F_Estudo_Matriz_Corrigida.xlsx) |
| G | Composição das medidas da matriz de cruzamento, por inquirido | [Apendice_G_Matriz_de_Cruzamento_por_Inquirido.pdf](Apendice_G_Matriz_de_Cruzamento_por_Inquirido.pdf) |

## Reprodução da análise

| Ficheiro | Conteúdo |
|---|---|
| [Script_R_Estudo_Matriz_Corrigida.R](Script_R_Estudo_Matriz_Corrigida.R) | Script R que reproduz, passo a passo, a matriz de cruzamento, os dados dos gráficos aluviais, os boxplots, todos os testes e as análises de robustez (passo 14) |
| [dados_brutos.csv](dados_brutos.csv) | Dados de entrada do script (67 inquiridos × 36 colunas); idêntico à folha «Dados brutos (R)» do Apêndice F |
| [Guia_Detalhado_Script_R_Passo_a_Passo.pdf](Guia_Detalhado_Script_R_Passo_a_Passo.pdf) | Guia que explica cada comando do script, os resultados obtidos e a sua leitura (Passos 0 a 14) |

Para reproduzir os resultados: colocar `Script_R_Estudo_Matriz_Corrigida.R` e `dados_brutos.csv` na mesma pasta, definir essa pasta como diretório de trabalho no R e executar o script. O guia indica, para cada passo, os valores que devem ser obtidos.

## Notas

- Cada apêndice em PDF é um documento autónomo, com paginação própria e com as suas próprias referências bibliográficas no final.
- Na base de dados (Apêndice F) e no ficheiro `dados_brutos.csv`, os inquiridos estão identificados apenas por número (1 a 67). A participação foi anónima e os dados são tratados de forma agregada, em conformidade com o RGPD.
- A análise estatística foi feita no R 4.6.1 (R Core Team, 2026), com nível de significância α = 0,05 e correção de Benjamini-Hochberg dentro de cada bloco de testes.
- A versão atual (v2.0) corresponde à dissertação com a **matriz de cruzamento corrigida**: cada pergunta entra numa só medida, as perguntas de caracterização (1.1–1.4) servem apenas como variáveis de grupo e as respostas são reescaladas para 1–5. As versões anteriores (v1.0 e v1.1) continuam disponíveis em *Releases*, apenas para registo.
- Atualização de 7 de novembro de 2026: acrescentadas a folha «Escolhas múltiplas (detalhe)» e a folha «Robustez» ao Apêndice F, a secção E.10 ao Apêndice E e o Passo 14 ao script R e ao guia (tamanho do efeito, intervalos de confiança, poder e repetição do Bloco 4 por região). Nenhum resultado das 41 hipóteses mudou.
- Atualização de 11 de novembro de 2026: acrescentada ao Apêndice F a folha «Cálculo detalhado das medidas», que mostra, pergunta a pergunta, a codificação, a reescala para 1–5, um exemplo para qualquer inquirido e a fundamentação de cada regra; a folha «Cobertura do Questionário» passou a indicar a fonte em que se baseou cada pergunta. Os Apêndices B e C e o guia remetem para estas folhas. Nenhum valor nem resultado mudou.
- Atualização de 27 de novembro de 2026: nos apêndices, no guia, no script R e no Apêndice F, os três índices de impacto (IndEco, IndSoc e IndAmbEC) passam a designar-se «índices», e não «indicadores», e a sustentabilidade é tratada em três dimensões (económica, social e ambiental, esta com a vertente ecológica); os índices de cada apêndice têm as páginas atualizadas. No exemplar do formulário (Apêndice B) e na folha «Respostas do Inquérito» do Apêndice F, os títulos das Secções 4, 5 e 6 passam a «Impactos», com uma nota a assinalar a uniformização; o conteúdo das perguntas e as opções de resposta não mudaram. Nenhum valor nem resultado mudou.
- Atualização de 30 de novembro de 2026: acrescentada ao Apêndice E a secção E.10.4 («Memória de Cálculo»), que apresenta, passo a passo e com os valores do estudo, os cálculos cujo resultado final é referido na dissertação: dimensão da amostra (Cochran), margem de erro, potência para as correlações, alfa de Cronbach do Obj4, V de Cramér corrigido, índice w de Cohen, épsilon-quadrado com a correção de Bonferroni e eta-quadrado parcial. Nenhum valor nem resultado mudou.
- Atualização de 12 e 13 de dezembro de 2026: no Apêndice F, a folha «Matriz de cruzamento» passou a ter um quadro-síntese das medidas, igual à Tabela 5.6 da dissertação, e a folha «Memória Cálculo %» passou a ter todas as frequências calculadas por fórmulas, as percentagens por nível das motivações (Secção 3) e uma nota descritiva por pergunta. No Apêndice E, acrescentado um índice de tabelas com ligação a cada tabela, e as análises complementares de H5 (secção E.7.1) e H2 (secção E.7.2) passaram a apresentar a hipótese, o teste utilizado (correlação de Spearman e teste de Mann-Whitney U), o resultado e a nota. Como o Capítulo V da dissertação passou a estar organizado por objetivo específico, as remissões para a dissertação nos Apêndices D, E e F foram atualizadas. Nenhum valor nem resultado mudou.
- Atualização de 15 de dezembro de 2026 (v2.5): as remissões dos Apêndices A, B, C, E e F para a dissertação passam a seguir a numeração da versão final (sete capítulos). Nos Apêndices A e B, as tabelas e figuras passam a ser numeradas A.1… e B.1…, com índices atualizáveis. No Apêndice A, a fonte de cada figura passa para uma linha própria, fora da legenda. Na Tabela E.2, o p corrigido de Bonferroni da comparação «1–3 trabalhadores vs. só mão de obra familiar» (H0.24) passa de 0,021 para 0,022 (valor exato: 0,0215). Na Tabela C.3, a remissão das motivações passa para a Tabela E.5. Nenhum resultado das 41 hipóteses mudou.

## Como citar

Santos, E. J. dos (2026). *Impacto dos Sistemas de Certificação de Qualidade nos Pequenos Produtores Agrícolas na Agricultura Sustentável em Portugal* [Dissertação de Mestrado, Universidade do Algarve]. Apêndices disponíveis em https://github.com/Ervas1989/dissertacao-mestrado-apendices

---

© 2026 Ervaldo Jorge dos Santos. Todos os direitos reservados.
