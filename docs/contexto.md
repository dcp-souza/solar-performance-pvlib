# Contexto de estudos – estágio CdV

## Objetivo
Chegar em 18/01/2027 com fundamento em Python/pandas, SQL, solar e estatística aplicada, e com um projeto no GitHub: estimar a geração de uma usina solar (ONS + NASA POWER + pvlib) e explicar as diferenças em relação ao real.

## Meu ponto de partida
- SQL: teoria boa (curso Udemy), pouca prática no BigQuery.
- Estatística: teoria boa (StatQuest e livros).
- Python/pandas: já usei em um curso de ML.
- Estudo com IA como tutor, não como piloto (pedido do meu chefe).

## Restrições
- 6h por sessão, 2 a 3 dias por semana.
- Viagem de 24/12 a 09/01: sem estudo (leitura leve opcional).
- Prioridade do roadmap: Python/pandas → SQL → Negócio solar → Estatística.
- Fora do escopo agora: Django, ML além de resíduo/anomalia, OpenOA, POO e algoritmos.

## Ambiente
Windows, Python 3.12, VS Code, venv em .venv. Repositório: solar-performance-pvlib (GitHub, HTTPS), branch por sessão, PR para mim mesmo.

## Plano (6 sessões)
1. dados da ONS e NASA POWER, pandas, Git. Entrega: notebook 01 com dados limpos e plotados.
2. fundamentos solares (GHI/DNI/DHI/POA, tracker, temperatura) e pvlib. Entrega: geração esperada em céu claro e com irradiância real.
3. SQL no BigQuery sandbox (agregações, CTEs, LAG, média móvel) + primeiro gráfico real × esperado.
4. estatística na prática (resíduos, viés e dispersão, outliers, regressão, incerteza) e PR.
5. causas da divergência (clipping, curtailment, indisponibilidade, sujeira), setor elétrico, refatoração e pytest.
6. README, gráficos finais, eólica conceitual, lista de dúvidas para a primeira semana.

## Premissas do projeto
Sem dados do inversor e do módulo: assumir tracker de 1 eixo e uma relação DC/AC, e documentar tudo no README.

## Status
- 15/12: setup concluído (repositório, venv, pacotes, primeiro PR). Próximo: sessão 1.