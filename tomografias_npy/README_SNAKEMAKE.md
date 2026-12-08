# Pipeline com Snakemake

O arquivo [`Snakefile`](Snakefile) automatiza o fluxo completo de preparação, segmentação, simulação Monte Carlo e cálculo dosimétrico, registrando métricas de tempo e memória (`benchmarks/`) para cada regra.

## Etapas automatizadas

1. `convert_npy_to_nii` — converte `<sample>.npy` em `imagens_ct/<sample>.nii.gz` (`npy2nii.py`, com `--lps`).
2. `convert_npy_to_mhd` — converte `<sample>.npy` em `data/<sample>.mhd` + `.raw` (`npy2mhd.py`).
3. `segment_with_totalsegmentator` — segmenta `imagens_ct/<sample>.nii.gz` em `resultados/<sample>.nii` (`segmentation.py`).
4. `simulateGate` — executa a varredura angular CBCT em OpenGATE (`minDetec_DT.py`) via wildcard `{inicio}` (por padrão 90 jobs paralelos de `0` a `356` em passos de `4`, cada um processando `n = 4` projeções), gerando `output/Dose-{inicio}.mhd`, `output/Edep-{inicio}.mhd` e `output/stat-{inicio}.txt`.
5. `sumResults` — consolida os arquivos de dose e energia depositada em `output/Dose-total.mhd` e `output/Edep-total.mhd` (`sumResults.py`).
6. `calculateDoses` — calcula estatísticas por órgão, máscaras binárias e curvas de DVH em `resultados_dvh/` (`calculateDoses.py`).

## Estrutura esperada

Execute os comandos a partir de `tomografias_npy/`:

- Entradas `.npy`: `tomografias_npy/<sample>.npy`
- Entradas `.nii.gz` já prontas: `tomografias_npy/imagens_ct/<sample>.nii.gz`
- Arquivos de materiais do GATE: `tomografias_npy/data/ICRP_HUmaterials.db` e `tomografias_npy/data/hu2mat.txt`
- Diretório irmão esperado pela regra `simulateGate`: `../gate-first-simulator`
- Saídas geradas:
  - `data/<sample>.mhd` e `.raw`
  - `resultados/<sample>.nii`
  - `output/Dose-*.mhd`, `output/Edep-*.mhd`, `output/stat-*.txt`
  - `resultados_dvh/` (CSVs, gráficos PNG e `mascaras_binarias/`)
  - `benchmarks/<regra>/*.tsv`

## Configuração (`config.yaml`)

Edite [`config.yaml`](config.yaml) para ajustar os parâmetros do workflow:

```yaml
spacing:
  - 1.5
  - 1.5
  - 1.5
center_mhd: true
# origin_mhd: [-192.0, -192.0, -192.0]  # alternativa mutuamente exclusiva com center_mhd: true
# gate_angulo_final: 360                # ângulo final da varredura CBCT (padrão: 360)
# gate_passo: 4                         # passo angular por job (padrão: 4 -> 90 jobs)
```

## Execução

No diretório `tomografias_npy/`:

```bash
# Dry-run: mostra o plano de execução sem rodar os comandos
snakemake -n -p

# Execução com 1 núcleo
snakemake --cores 1 -p

# Execução paralela (exemplo com 6 núcleos)
snakemake --cores 6 -p
```

### Gerar novamente o gráfico do DAG

```bash
snakemake --dag | dot -Tsvg > dag.svg
```

## Observações

- Se já existir `imagens_ct/<sample>.nii.gz`, o Snakemake reutiliza o arquivo diretamente na segmentação.
- Se não existir, mas houver `<sample>.npy`, a conversão `convert_npy_to_nii` é executada automaticamente antes da segmentação.
- A regra `calculateDoses` atualmente aponta para a amostra `0801_clean_fdk_256` (criando links simbólicos temporários para `calculateDoses.py`).

## Solução de problemas na instalação

Caso ocorra o erro abaixo ao executar o Snakemake:

```text
AttributeError: module 'pulp' has no attribute 'list_solvers'. Did you mean: 'listSolvers'?
```

Instale uma versão compatível do `pulp` ou atualize o Snakemake:

```bash
pip install "pulp<2.8.0"
# ou
pip install --upgrade snakemake
```
