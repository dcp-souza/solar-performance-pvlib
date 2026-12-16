## 2026-12-16, sessão 1: ONS no pandas
**Feito**
- Leitura do CSV mensal de geração por usina (ONS, nov/2026): `sep=";"`, caminho relativo a partir de `notebooks/`.
- Colunas (12) e dtypes conferidos; `din_instante` convertido para datetime (tz-naive).
- Contagem de linhas: 691 usinas × 720 h esperado = 497520; real = 497856. Diferença: 1 usina com 1440 linhas e 1 com 336 (14 dias). Não investigadas.
- Filtro solar (`nom_tipousina == "FOTOVOLTAICA"`): 100080 linhas = 139 usinas × 720 h.
- Uma usina solar do Nordeste: curva do dia 10/11 e perfil médio por hora do mês.

**Aprendi**
- Separador `;` no `read_csv`; índice de datetime para fatiar e agrupar por hora.
- `val_geracao` está em MWmed; em dado horário, 1 MWmed numa hora equivale a 1 MWh.
- NaN não é zero: uma usina do Ceará veio toda nula, e `NaN > 0` dá False.
- O min/max (00:00 a 23:00) sugere rótulo de início de hora; confirmar no dicionário do ONS.

**Dúvidas abertas**
- Fuso: curva em Brasília (UTC-3) pelo nascer/pôr do sol, mas só confirmado em uma usina.
- Pico médio às 14h, assimétrico (meio-dia solar ~11h30): curtailment, rótulo deslocado ou particularidade da usina?
- Usinas com 1440 e 336 linhas, e usinas com geração toda nula.

**Próximo passo**
- Abrir o PR do notebook 01 (git).
- Repetir o perfil médio horário em 2 ou 3 usinas de estados diferentes, para ver se o pico das 14h se repete.
- Sessão 2: NASA POWER e comparação com a irradiância.