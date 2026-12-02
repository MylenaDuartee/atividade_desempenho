# Relatório de Testes Funcionais — Mini‑Prontuário

**Data do relatório:** 26 de novembro de 2026  
**Projeto avaliado:** Mini‑Prontuário  
**Automação analisada:** `projeto_anterior/funcionais/test_prontuario.py`

## 1. Objetivo

Documentar os testes funcionais automatizados encontrados no projeto, que verificam operações centrais do Mini‑Prontuário pela interface web: consulta e busca de pacientes, cadastro e registro de atendimentos.

## 2. Escopo e abordagem

Os testes usam Python, pytest e Selenium WebDriver com Chrome. A aplicação deve estar disponível em `http://127.0.0.1:3000` (ou no endereço definido em `BASE_URL`). O navegador é executado em modo headless por padrão. Os cenários exercitam a interface e verificam textos, filtros e mensagens apresentados ao usuário.

O escopo documentado neste relatório é o conjunto de oito testes presentes no arquivo indicado acima. O material do projeto também contém relatórios de **desempenho**, mas eles não são resultados dos testes funcionais descritos aqui.

## 3. Casos de teste automatizados

| ID    | Caso                                    | Resultado esperado                                                                       |
| ----- | --------------------------------------- | ---------------------------------------------------------------------------------------- |
| TF-01 | Carregar a lista de pacientes           | A lista é exibida e contém a paciente Ana Beatriz Nogueira.                              |
| TF-02 | Buscar paciente pelo nome               | A busca por “Carlos Eduardo” exibe Carlos Eduardo Matias e oculta Ana Beatriz Nogueira.  |
| TF-03 | Filtrar somente pacientes ativos        | Eduardo Vasconcelos não aparece; Ana Beatriz Nogueira permanece na lista.                |
| TF-04 | Cadastrar paciente válido               | O sistema confirma o cadastro e exibe o novo paciente na lista.                          |
| TF-05 | Tentar cadastrar CNS duplicado          | O sistema rejeita o cadastro e informa que já existe registro com esse CNS.              |
| TF-06 | Tentar cadastrar sem nome               | O sistema rejeita os dados e apresenta mensagem de validação para o campo `name`.        |
| TF-07 | Registrar atendimento válido            | O atendimento é salvo e sua queixa aparece no painel de detalhes do paciente.            |
| TF-08 | Tentar registrar atendimento sem queixa | O sistema rejeita o atendimento e apresenta mensagem de validação para `chiefComplaint`. |

## 4. Resultado e evidências disponíveis

O repositório contém a implementação dos oito cenários e o cache do pytest lista esses oito identificadores como coletados em uma execução anterior. O cache, por si só, **não comprova aprovação**: não há nele os resultados completos, duração, versão das dependências ou registro inequívoco de sucesso/falha. Também não foram encontradas capturas de tela de falhas em `projeto_anterior/funcionais/evidencias/`.

Assim, o status que pode ser afirmado com base nas evidências disponíveis é: **oito testes automatizados implementados; resultado da execução não confirmado neste relatório**. Não se atribui status “aprovado” aos casos sem um relatório de execução verificável.

## 5. Como executar e registrar os resultados

Com Node.js, npm, Python, Chrome e as dependências instaladas, inicie a aplicação em um terminal:

```bash
cd projeto_anterior
npm install
npm run db:reset
npm run dev
```

Em outro terminal, na raiz do repositório:

```bash
python -m pip install selenium pytest
python -m pytest test_prontuario.py -v --html=..\..\resultados\projeto_anterior\testes-funcionais\prontuario.html --self-contained-html
```

O comando pytest apresenta o resultado individual de cada caso e o resumo de aprovação/falha. Se algum teste falhar durante a execução, o fixture tenta salvar uma captura de tela em `projeto_anterior/funcionais/evidencias/`.

## 6. Conclusão

Os testes cobrem fluxos positivos de consulta, cadastro e registro de atendimento, além de validações negativas para CNS duplicado, nome vazio e queixa vazia. O filtro de pacientes ativos também possui um cenário próprio. Para concluir a avaliação com resultados de aprovação, é necessário consultar uma saída completa de execução do pytest em ambiente com a aplicação e o Chrome disponíveis.

## 7. Referências do projeto

- Casos automatizados: `projeto_anterior/funcionais/test_prontuario.py`
- Configuração do navegador e captura em falhas: `projeto_anterior/funcionais/conftest.py`
- Instruções de execução: `projeto_anterior/funcionais/README.md`
