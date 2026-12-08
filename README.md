# Simulation Pipeline — TCC (UESC)

Pipeline automatizado em Python para preparação, execução e análise dosimétrica de simulações computacionais Monte Carlo de CBCT no **OpenGATE**, desenvolvido como Trabalho de Conclusão de Curso (TCC) na **Universidade Estadual de Santa Cruz (UESC)**.

O fluxo integra, sob orquestração do **Snakemake**, a conversão de volumes tomográficos `.npy`, a segmentação anatômica automática com **TotalSegmentator**, a simulação de transporte de radiação com **OpenGATE (Geant4)**, a consolidação de projeções angulares e o cálculo de estatísticas e curvas de **DVH (Dose-Volume Histogram)** por órgão.

## Fluxo do Pipeline

![DAG do pipeline Snakemake](tomografias_npy/dag.svg)

| Etapa | Regra (`Snakefile`) | Script | Entrada → Saída |
| --- | --- | --- | --- |
| 1. Conversão NIfTI | `convert_npy_to_nii` | `tomografias_npy/npy2nii.py` | `<sample>.npy` → `imagens_ct/<sample>.nii.gz` |
| 2. Conversão MetaImage | `convert_npy_to_mhd` | `tomografias_npy/npy2mhd.py` | `<sample>.npy` → `data/<sample>.mhd` (`.raw`) |
| 3. Segmentação | `segment_with_totalsegmentator` | `tomografias_npy/segmentation.py` | `imagens_ct/<sample>.nii.gz` → `resultados/<sample>.nii` |
| 4. Simulação Monte Carlo | `simulateGate` | `tomografias_npy/minDetec_DT.py` | `data/<sample>.mhd` → `output/{Dose,Edep}-{inicio}.mhd`, `output/stat-{inicio}.txt` (varredura 360°) |
| 5. Consolidação | `sumResults` | `tomografias_npy/sumResults.py` | `output/{Dose,Edep}-*.mhd` → `output/{Dose,Edep}-total.mhd` |
| 6. Dosimetria e DVH | `calculateDoses` | `tomografias_npy/calculateDoses.py` | Segmentação + `Dose-total.mhd` → `resultados_dvh/` (CSV, PNG e máscaras `.nii`) |

> **Órgãos avaliados no DVH:** pulmão esquerdo, pulmão direito, coração, esôfago, traqueia e medula espinhal.

## Estrutura do Repositório

```text
simulationPipeline/
├── README.md                              # Documentação principal do projeto
├── requirements.txt                       # Dependências Python do ambiente OpenGATE
└── tomografias_npy/                       # Diretório operacional do pipeline
    ├── Snakefile                          # Definição das regras e benchmarks do Snakemake
    ├── config.yaml                        # Parâmetros de conversão e simulação
    ├── dag.svg                            # Grafo acíclico dirigido (DAG) do workflow
    ├── README_SNAKEMAKE.md                # Guia de execução via Snakemake
    ├── README_EXECUCOES.md                # Guia de execução manual passo a passo
    ├── npy2nii.py                         # Conversão .npy → .nii.gz (calibração HU, máscara cilíndrica, RAS/LPS)
    ├── npy2mhd.py                         # Conversão .npy → .mhd/.raw via SimpleITK
    ├── segmentation.py                    # Segmentação multi-label com TotalSegmentator
    ├── minDetec_DT.py                     # Simulação CBCT em OpenGATE (fonte gamma 140 keV, DoseActor)
    ├── sumResults.py                      # Soma voxel a voxel das saídas de dose e energia depositada
    ├── calculateDoses.py                  # Extração de máscaras por órgão, estatísticas e DVH cumulativo
    ├── 0801_clean_fdk_256.npy             # Volume tomográfico de referência (256³)
    ├── imagens_ct/                        # Volumes NIfTI convertidos
    ├── benchmarks/                        # Métricas .tsv coletadas pelo Snakemake por etapa
    └── tcc_resultados/                    # Scripts, figuras, tabelas CSV e seções LaTeX/MD do TCC
```

## Requisitos

- **Python 3.10+** (ambiente Linux / WSL ou servidor HPC recomendado para OpenGATE)
- **OpenGATE 10.1+** e dependências científicas listadas em [`requirements.txt`](requirements.txt)
- **Snakemake** (orquestração do pipeline)
- **TotalSegmentator** + **PyTorch** (segmentação automática em CPU ou GPU) e **NiBabel** (leitura/escrita NIfTI)
- **Arquivos de materiais do GATE** esperados em `tomografias_npy/data/` (`ICRP_HUmaterials.db` e `hu2mat.txt`) e diretório irmão `../gate-first-simulator` quando executado via regra `simulateGate` do `Snakefile`

## Instalação

```bash
git clone https://github.com/Wssfilho/simulationPipeline.git
cd simulationPipeline
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install snakemake TotalSegmentator nibabel
```

> Caso encontre erro relacionado ao pacote `pulp` ao iniciar o Snakemake, consulte a nota de solução em [`tomografias_npy/README_SNAKEMAKE.md`](tomografias_npy/README_SNAKEMAKE.md).

## Como Executar

### 1. Execução automatizada com Snakemake (recomendado)

Ajuste os parâmetros em `tomografias_npy/config.yaml` (ex.: `spacing` e `center_mhd`) e execute a partir de `tomografias_npy/`:

```bash
cd tomografias_npy

# Simulação a seco (valida o plano de execução sem rodar os scripts)
snakemake -n -p

# Execução completa (ajuste o número de núcleos conforme a máquina)
snakemake --cores 6 -p
```

Detalhes completos em [`tomografias_npy/README_SNAKEMAKE.md`](tomografias_npy/README_SNAKEMAKE.md).

### 2. Execução manual (etapa por etapa)

Cada script pode ser executado isoladamente via linha de comando. Consulte os comandos completos em [`tomografias_npy/README_EXECUCOES.md`](tomografias_npy/README_EXECUCOES.md).

## Desempenho e Escalabilidade

Os resultados medidos de tempo de execução, consumo de memória e escalabilidade em HPC (aquisição completa de 360° dividida em 90 instâncias paralelas de 4 projeções) estão documentados em [`tomografias_npy/tcc_resultados/secao_desempenho.md`](tomografias_npy/tcc_resultados/secao_desempenho.md) e reproduzíveis por [`tomografias_npy/tcc_resultados/gerar_resultados.py`](tomografias_npy/tcc_resultados/gerar_resultados.py):

- **Perfil local (i5-1335U, 1×10⁶ primárias):** `259,48 s` no total — simulação GATE concentra **81,4%** do tempo (`211,15 s`) e TotalSegmentator concentra o pico de RAM (**5,18 GB**).
- **HPC (2× Xeon Gold 5318Y, 5×10⁶ primárias/projeção):** distribuição dos 90 jobs independentes reduz o tempo da aquisição completa de 360° de ~236 h (serial) para **~5,2 h** (48 núcleos físicos) ou **~2,6 h** (90–96 threads).

## Autor

- **Wilson Santos Silva Filho** — [@Wssfilho](https://github.com/Wssfilho)
