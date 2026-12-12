# Evidências

Prints esperados nesta pasta (gerados com `notebooks/04_evidencias` e com a tela de runs do Job):

| Arquivo | Conteúdo |
|---|---|
| `execucao_01_full_load.png` | control log da Execução 1: 6 coleções, `load_type = full`, `SUCCESS`, contagens |
| `execucao_02_incremental_sem_novidades.png` | Execução 2: `comments`/`movies` `incremental`, `qtd_lida_origem = 0`, `SUCCESS` |
| `execucao_03_incremental_com_dados.png` | Execução 3: `qtd_lida_origem` = comentários inseridos + os registros novos na Bronze |
| `bronze_sem_duplicatas.png` (opcional) | seção 3 do notebook 04: linhas = `_source_id` distintos |
| `job_runs.png` (opcional) | tela do Job com as 3 tasks |
