# DirectionFire — Relatório Técnico

## Problema
Incêndios florestais causam danos ambientais e humanos massivos.
A detecção manual é lenta. O DirectionFire aplica Visão Computacional
para detectar focos de incêndio em imagens e classificar o nível de
severidade, simulando o processamento de imagens de satélites como
AQUA/TERRA (NASA) e CBERS-4A (INPE).

## Metodologia
- Dataset: Forest Fire Dataset (Kaggle, Phylake1337) — 999 imagens
- Modelo: Transfer Learning com EfficientNetB0 (pré-treinado ImageNet)
- Treinamento em 2 fases: cabeça customizada → fine-tuning
- Módulo de severidade: segmentação HSV para classificar Baixo/Médio/Alto

## Resultados
| Métrica   | Valor  |
|-----------|--------|
| Acurácia  | 99.5%  |
| Precisão  | 97.9%  |
| Recall    | 100%   |
| F1-Score  | 98.9%  |
| AUC-ROC   | 99.9%  |
