# Execuções manuais (sem Snakemake)

Este guia mostra como executar cada script do pipeline individualmente a partir da pasta `tomografias_npy/`.

```bash
cd tomografias_npy
```

## 1) NPY → NIfTI (`.nii.gz`)

Script: `npy2nii.py`

```bash
python3 npy2nii.py 0801_clean_fdk_256.npy \
  --output imagens_ct/0801_clean_fdk_256.nii.gz \
  --spacing 1.5 1.5 1.5 \
  --lps \
  --center
```

**Saída:** `imagens_ct/0801_clean_fdk_256.nii.gz`

**Observações:**
- `--lps` grava o NIfTI em orientação LPS (compatível com ITK/vv e usado no `Snakefile`). Sem essa flag, o volume é salvo em RAS.
- Sem `--output`, o arquivo é salvo com o mesmo nome-base da entrada.

## 2) Segmentação (TotalSegmentator)

Script: `segmentation.py`

### Processar um único arquivo

```bash
python3 segmentation.py imagens_ct/0801_clean_fdk_256.nii.gz \
  --output resultados/0801_clean_fdk_256.nii \
  --device auto
```

**Saída:** `resultados/0801_clean_fdk_256.nii`

### Processar todos os `.nii.gz` em `imagens_ct/`

```bash
python3 segmentation.py --device auto
```

**Saídas:** `resultados/<sample>.nii`

## 3) NPY → MHD/RAW

Script: `npy2mhd.py`

```bash
python3 npy2mhd.py 0801_clean_fdk_256.npy \
  --output data/0801_clean_fdk_256.mhd \
  --spacing 1.5 1.5 1.5 \
  --center
```

**Saídas:**
- `data/0801_clean_fdk_256.mhd`
- `data/0801_clean_fdk_256.raw`

## 4) Simulação GATE (OpenGATE)

Script: `minDetec_DT.py`

```bash
python3 minDetec_DT.py 0 \
  --image data/0801_clean_fdk_256.mhd \
  --output-dir output \
  --tag 0801_clean_fdk_256
```

**Saídas (em `output/`):**
- `Dose-0801_clean_fdk_256.mhd` (`.raw`)
- `Edep-0801_clean_fdk_256.mhd` (`.raw`)
- `uEdep-0801_clean_fdk_256.mhd` (`.raw`)
- `stat-0801_clean_fdk_256.txt`
- `FDK_label.mhd` (`.raw`)

**Observações:**
- O primeiro argumento posicional (`0`) define o ângulo inicial (`inicio`, inteiro; cada execução processa `n = 4` projeções).
- `--materials-db` e `--hu2mat` apontam por padrão para `data/ICRP_HUmaterials.db` e `data/hu2mat.txt`.

## 5) Somar resultados (`Dose` / `Edep`)

Script: `sumResults.py`

```bash
python3 sumResults.py
```

**Saídas (em `output/`):**
- `Dose-total.mhd` (`.raw`)
- `Edep-total.mhd` (`.raw`)

## 6) Calcular doses por órgão e DVH

Script: `calculateDoses.py`

```bash
ln -sf resultados/0801_clean_fdk_256.nii 0801_clean_fdk_256.nii
python3 calculateDoses.py
```

**Entradas esperadas (definidas no topo de `calculateDoses.py`):**
- `SEGMENTATION_PATH = "0801_clean_fdk_256.nii"`
- `DOSE_PATH = "output/Dose-total.mhd"`

**Saídas (em `resultados_dvh/`):**
- `estatisticas_dose_por_orgao.csv`
- `dvh_todos_orgaos_estilo_classico.png`
- `dvh_todos_orgaos.csv`
- `mascaras_binarias/mascara_<orgao>.nii`
- `dvh_<orgao>.png` e `dvh_<orgao>.csv`

## Fluxo completo (exemplo)

```bash
# 1) NPY → NIfTI
python3 npy2nii.py 0801_clean_fdk_256.npy --output imagens_ct/0801_clean_fdk_256.nii.gz --spacing 1.5 1.5 1.5 --lps --center

# 2) Segmentação
python3 segmentation.py imagens_ct/0801_clean_fdk_256.nii.gz --output resultados/0801_clean_fdk_256.nii --device auto

# 3) NPY → MHD/RAW
python3 npy2mhd.py 0801_clean_fdk_256.npy --output data/0801_clean_fdk_256.mhd --spacing 1.5 1.5 1.5 --center

# 4) Simulação GATE
python3 minDetec_DT.py 0 --image data/0801_clean_fdk_256.mhd --output-dir output --tag 0801_clean_fdk_256

# 5) Soma de dose e energia depositada
python3 sumResults.py

# 6) DVH e estatísticas por órgão
ln -sf resultados/0801_clean_fdk_256.nii 0801_clean_fdk_256.nii
python3 calculateDoses.py
```
