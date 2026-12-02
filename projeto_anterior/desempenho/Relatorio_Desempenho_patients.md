# Plano e Relatório de Teste de Desempenho

**Equipe:** Kamila Rocha, Vitória Barbosa e Mylena Duarte  
**Pacote/Projeto:** Projeto anterior – Mini-Prontuário  
**Data:** 26/11/2026

## 1. Plano

| Item | Preenchimento |
|---|---|
| Pergunta / hipótese | Com o aumento gradual de usuários simultâneos, a operação de listagem de pacientes deverá manter P95 ≤ 300 ms e taxa de falhas ≤ 0,5% nos patamares planejados. |
| Operações testadas e proporção | GET /api/patients – 100% das requisições. |
| Verificações de conteúdo | Status HTTP 200; resposta em JSON válido; conteúdo em formato de lista; registros com os campos id, name, birthDate, nationalId e active. |
| Think time (pausa entre ações) | 0,2 a 0,6 segundo. |
| Massa de dados | Base de dados SQLite do Mini-Prontuário, utilizando os pacientes já cadastrados. |
| Perfis (usuários, ritmo, duração) | Referência: 5 usuários, 1 usuário/s, 90 s. Nominal: 20 usuários, 2 usuários/s, 90 s. Estresse 1: 50 usuários, 5 usuários/s, 90 s. Estresse 2: 100 usuários, 10 usuários/s, 90 s. Recuperação: 20 usuários, 2 usuários/s, 90 s. Verificação inicial: 1 usuário, 1 usuário/s, 15 s. |
| Repetições | 3 por patamar de referência, nominal, estresse 1 e estresse 2. Recuperação executada uma vez. Verificação inicial executada uma vez. |
| Metas (SLA) | P95 ≤ 300 ms; falhas ≤ 0,5%. |
| Critério de parada | Interromper se a máquina apresentar instabilidade, se as falhas ultrapassarem 20% por 10 segundos ou se o P95 ultrapassar 2000 ms por 10 segundos. |

## 2. Ambiente

| Item | Valor |
|---|---|
| Processador / memória | A confirmar com as informações do notebook utilizado nos testes. |
| Sistema operacional | A confirmar. |
| Python ou JDK (versão) | A confirmar. |
| Ferramenta e versão (Locust/Gatling) | Locust – versão a confirmar. |
| Servidor e gerador de carga na mesma máquina? | Sim. |

## 3. Resultados

Foram analisados os arquivos CSV gerados pelo Locust, considerando a quantidade de requisições, falhas, tempo médio de resposta, percentil 95 (P95), vazão de requisições por segundo e tempo máximo de resposta.

A operação avaliada em todas as execuções foi `GET /api/patients`.

### 3.1 Resultados por execução

| Perfil | Execução | Requisições | Falhas | Tempo médio (ms) | P95 (ms) | Vazão (req/s) |
|---|---:|---:|---:|---:|---:|---:|
| Verificação | Única | 34 | 0 | 6,58 | 10 | 2,45 |
| Referência | R1 | 1.056 | 0 | 4,92 | 7 | 11,92 |
| Referência | R2 | 1.065 | 0 | 4,79 | 7 | 12,01 |
| Referência | R3 | 1.067 | 0 | 4,65 | 7 | 12,03 |
| Nominal | R1 | 4.108 | 0 | 4,36 | 7 | 46,34 |
| Nominal | R2 | 4.114 | 0 | 4,73 | 7 | 46,46 |
| Nominal | R3 | 4.128 | 0 | 4,73 | 7 | 46,57 |
| Estresse 1 | R1 | 10.288 | 0 | 5,02 | 8 | 116,21 |
| Estresse 1 | R2 | 10.246 | 0 | 5,10 | 8 | 115,89 |
| Estresse 1 | R3 | 10.312 | 0 | 5,01 | 8 | 116,59 |
| Estresse 2 | R1 | 20.567 | 0 | 5,85 | 11 | 232,53 |
| Estresse 2 | R2 | 20.609 | 0 | 5,78 | 11 | 232,81 |
| Estresse 2 | R3 | 20.508 | 0 | 5,72 | 10 | 231,82 |
| Recuperação | Única | 4.118 | 0 | 4,69 | 7 | 46,45 |

**Total de requisições:** 112.220  
**Total de falhas registradas:** 0

### 3.2 Resumo por perfil

| Perfil | Usuários | Requisições (média) | Tempo médio (média) | P95 observado | Vazão média (req/s) | Falhas |
|---|---:|---:|---:|---:|---:|---:|
| Verificação | 1 | 34 | 6,58 ms | 10 ms | 2,45 | 0% |
| Referência | 5 | 1.062,67 | 4,79 ms | 7 ms | 11,99 | 0% |
| Nominal | 20 | 4.116,67 | 4,61 ms | 7 ms | 46,46 | 0% |
| Estresse 1 | 50 | 10.282 | 5,04 ms | 8 ms | 116,23 | 0% |
| Estresse 2 | 100 | 20.561,33 | 5,78 ms | 11 ms | 232,39 | 0% |
| Recuperação | 20 | 4.118 | 4,69 ms | 7 ms | 46,45 | 0% |


### 3.3 Verificação das metas

| Critério | Meta definida | Resultado observado | Situação |
|---|---|---|---|
| P95 | ≤ 300 ms | Maior P95 observado: 11 ms | Atendeu |
| Taxa de falhas | ≤ 0,5% | 0% em todas as execuções | Atendeu |

## 4. Análise

Os resultados demonstram que a operação de listagem de pacientes manteve um comportamento estável durante os diferentes níveis de carga aplicados.

Na verificação inicial, com apenas um usuário, foram registradas 34 requisições, sem falhas, com tempo médio de resposta de 6,58 ms e P95 de 10 ms. Esse resultado confirmou o funcionamento inicial da operação antes da aplicação dos demais perfis.

No perfil de referência, com 5 usuários simultâneos, as três execuções apresentaram resultados próximos, com vazão média de aproximadamente 11,99 requisições por segundo e P95 de 7 ms. Não foram registradas falhas.

No perfil nominal, com 20 usuários, a vazão média aumentou para aproximadamente 46,46 requisições por segundo. O tempo médio permaneceu próximo de 4,61 ms, enquanto o P95 continuou em 7 ms nas três repetições.

No primeiro nível de estresse, com 50 usuários simultâneos, a aplicação processou, em média, 10.282 requisições por execução, alcançando vazão média de 116,23 requisições por segundo. O P95 foi de 8 ms nas três execuções, sem falhas registradas.

No segundo nível de estresse, com 100 usuários simultâneos, a vazão média chegou a aproximadamente 232,39 requisições por segundo. O tempo médio de resposta foi de aproximadamente 5,78 ms, e o P95 variou entre 10 e 11 ms. Mesmo com o aumento da carga, não foram registradas falhas.

Após o segundo nível de estresse, foi executado o perfil de recuperação, retornando a 20 usuários simultâneos. Nessa execução, foram registradas 4.118 requisições, vazão de 46,45 requisições por segundo, tempo médio de 4,69 ms e P95 de 7 ms, sem falhas. Os valores ficaram próximos aos observados no perfil nominal, indicando recuperação do comportamento de resposta após a redução da carga.

De forma geral, todas as execuções atenderam às metas estabelecidas no plano. O maior P95 registrado foi de 11 ms, valor consideravelmente inferior ao limite de 300 ms. A taxa de falhas permaneceu em 0%, também abaixo do limite de 0,5%.

## 5. Limitações e recomendações

Apesar dos resultados positivos, algumas limitações devem ser consideradas na interpretação dos testes:

- Os testes avaliaram exclusivamente a operação `GET /api/patients`.
- A massa de dados utilizada corresponde aos pacientes cadastrados na base SQLite durante os testes. Portanto, os resultados não permitem afirmar como a aplicação se comportaria com uma base de dados muito maior.
- O servidor e o gerador de carga foram executados na mesma máquina, de modo que os resultados representam o ambiente local de teste e não necessariamente o comportamento em produção.

Como recomendação, sugere-se ampliar os testes futuramente para outras operações da aplicação, utilizar massas de dados maiores e realizar testes em um ambiente separado para o servidor e o gerador de carga. Também seria interessante repetir o perfil de recuperação em novas campanhas para aumentar a confiança na comparação dos resultados.

**Conclusão:** considerando os perfis executados e os critérios definidos no plano, a operação `GET /api/patients` apresentou desempenho satisfatório no ambiente testado, mantendo tempos de resposta baixos e nenhuma falha registrada, inclusive no cenário de 100 usuários simultâneos.
