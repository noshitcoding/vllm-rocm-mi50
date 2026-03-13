# vLLM ROCm/HIP für AMD MI50 (gfx906)

## Status: IN PROGRESS

vLLM auf AMD Instinct MI50 32GB mit ROCm/HIP zum Laufen bringen.

## System
- GPU: AMD Instinct MI50 32GB (`gfx906:sramecc+:xnack-`)
- ROCm: 6.2.4
- OS: Ubuntu 24.04
- Python: 3.12.3
- PyTorch: 2.6.0-dev+rocm6.2 (erkennt MI50 korrekt)
- hipcc: AMD clang 18.0.0

## Erwartete Probleme
Ähnlich wie bei Ollama: vLLM's ROCm-Wheels werden typischerweise nur
für neuere GPU-Architekturen kompiliert (gfx90a, gfx942 etc.).
gfx906 (MI50) wird oft nicht unterstützt.

## Dokumentation
See git log and docs/ for step-by-step progress.
