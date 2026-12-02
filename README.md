# Testes Funcionais e de Desempenho — ES III

Este repositório reúne os materiais e resultados atuais dos testes da disciplina: os pacotes didáticos A e B e o projeto anterior da equipe, o Mini-Prontuário.

## Estrutura atual

```text
pacote-A/
  app/                         Aplicação Flask, porta 5000
  exemplo/                     Exemplos de aula
  desafio/locustfile_matricula.py
pacote-B/
  app.py                       Aplicação didática, porta 8000
  exemplo/
  desafio/desafio_locust.py    Teste de desempenho de cursos
projeto_anterior/
  src/, public/, database/     Mini-Prontuário (Node.js, SQLite)
  desempenho/locustfile_patients.py
  funcionais/test_prontuario.py
resultados/
  pacote-A/                    Carga, pico, estresse e registro consolidado
  pacote-B/
                               Resultados do Pacote B
  projeto_anterior/testes-funcionais/
                               Relatórios e matriz dos testes funcionais
Modelo_Matriz_Casos_de_Teste.csv
Modelo_Registro_Resultados_Desempenho.csv
00_LEIA-ME_Guia_do_Aluno.pdf
```

Consulte também os READMEs de [Pacote A](pacote-A/README.md), [Pacote B](pacote-B/README.md) e [Mini-Prontuário](projeto_anterior/README.md), além do [guia da disciplina](00_LEIA-ME_Guia_do_Aluno.pdf).

## Preparar o ambiente

Use Python 3.11 ou superior, Google Chrome para os testes Selenium e Node.js 22 ou superior para o Mini-Prontuário. Na raiz deste diretório, crie e ative um ambiente virtual:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Instale as dependências Python pelo `requirements.txt` do pacote que será executado. Para o Mini-Prontuário, rode `npm install` dentro de `projeto_anterior`.

## Iniciar as aplicações

Mantenha cada servidor aberto em seu terminal e rode os testes em outro.

**Pacote A — Matrícula, porta 5000**

```powershell
cd pacote-A/app
python -m pip install -r requirements.txt
python app.py
```

**Pacote B — Biblioteca e Minicursos, porta 8000**

```powershell
cd pacote-B
python -m pip install -r requirements.txt
python app.py
```

**Projeto anterior — Mini-Prontuário, porta 3000**

```powershell
cd projeto_anterior
npm install
npm run db:reset
npm run dev
```

O reset do Mini-Prontuário restaura o banco SQLite para os dados de exemplo.

## Executar os testes

### Pacote A — desempenho da matrícula

Com o servidor do Pacote A ativo, abra outro terminal:

```powershell
cd pacote-A/desafio
curl.exe -X POST http://localhost:5000/api/admin/reset
$env:TIPO_TESTE = "carga"
locust -f locustfile_matricula.py --host http://localhost:5000 --headless --csv ../../resultados/pacote-A/carga-r1 --html ../../resultados/pacote-A/carga-r1.html
```

O script também aceita `TIPO_TESTE="pico"` e `TIPO_TESTE="estresse"`. Rode uma simulação por vez, faça reset antes de cada execução e use um prefixo novo a cada repetição. Guarde os arquivos em `resultados/pacote-A/`.

Já existem três repetições de carga, pico e estresse. O resumo está em [Registro_Resultados_Desempenho.csv](resultados/pacote-A/Registro_Resultados_Desempenho.csv). Em todas as execuções registradas, o p95 do comprovante excedeu a meta de 1.500 ms. No estresse, matrículas acima dos 200 alunos cadastrados geraram HTTP 401; também ocorreram falhas de socket do Windows (WinError 10048).

### Pacote B — desempenho da Biblioteca e Minicursos

Com a aplicação do Pacote B ativa, inicie o Locust a partir da raiz do pacote:

```powershell
cd pacote-B
python -m locust -f desafio/desafio_locust.py --host http://127.0.0.1:8000
```

Abra [http://localhost:8089](http://localhost:8089), faça uma verificação inicial com 1 usuário e siga os patamares no [README do Pacote B](pacote-B/README.md). Rode uma execução de cada vez e repita cada patamar três vezes, com nomes de saída diferentes.

O servidor limita artificialmente a quatro operações simultâneas de catálogo/cursos e adiciona 30 ms por chamada. Sob carga acima desse limite, pode responder HTTP 503 de propósito. Registre o 503 como falha na métrica e interprete-o como evidência do limite didático, não como defeito no script. Os resultados estão em [resultados/03_Pacote_B_Biblioteca_Minicursos/](resultados/03_Pacote_B_Biblioteca_Minicursos/).

### Projeto anterior — testes funcionais

Com o servidor do Mini-Prontuário ativo, execute a partir da raiz deste diretório:

```powershell
python -m pip install pytest selenium pytest-html
python -m pytest projeto_anterior/funcionais/test_prontuario.py -v --html=resultados/projeto_anterior/testes-funcionais/funcional-4.html --self-contained-html
```

O navegador fica headless por padrão. A suíte contém oito casos de listagem, busca, filtro de ativos, cadastro e atendimentos. [funcional-2.html](resultados/projeto_anterior/testes-funcionais/funcional-2.html) e [funcional-3.html](resultados/projeto_anterior/testes-funcionais/funcional-3.html) mostram os oito casos aprovados. `funcional-1.html` não contém testes executados. A matriz está em [Matriz_Casos_Teste_Projeto_Anterior.csv](resultados/projeto_anterior/testes-funcionais/Matriz_Casos_Teste_Projeto_Anterior.csv).

### Projeto anterior — desempenho

O script está em `projeto_anterior/desempenho/locustfile_patients.py`. Consulte [Relatorio_Desempenho_patients.md](projeto_anterior/desempenho/Relatorio_Desempenho_patients.md) para os perfis e resultados desse teste.

## Modelos e entrega

`Modelo_Matriz_Casos_de_Teste.csv` e `Modelo_Registro_Resultados_Desempenho.csv` são modelos. Mantenha os originais intactos; salve cópias preenchidas e evidências em `resultados/`.

Não inclua ambientes virtuais (`.venv`), dependências instaladas (`node_modules`) ou arquivos temporários na entrega.
