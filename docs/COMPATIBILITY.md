# Ambiente, compatibilidade e precisão

- **Reprodução exata do ambiente oficial (`requirements.txt` fixado):** `Python 3.12.7`, `pandas==3.0.6`, `openpyxl==3.1.5`, `pytest==8.4.2`. Este conjunto reproduz os `29` testes sem avisos, as `18` reconciliações e todos os `15/15` arquivos de relatório byte a byte.
- **Compatibilidade entre versões (validada em ambiente separado):** testado com `pandas==2.2.3`, `openpyxl==3.1.5` e `pytest==9.0.2`, mantendo `100%` dos indicadores comerciais, `18/18` reconciliações e `0 FutureWarning`, com diferença esperada apenas na exibição textual de `dtypes` no `relatorio_qualidade.md` (`object`/`datetime64[ns]` no Pandas 2.2.x vs `str`/`datetime64[us]` no Pandas 3.0.x).

## Precisão numérica

**Limites naturais de precisão numérica do Excel (`.xlsx`):** células numéricas em planilhas `.xlsx` usam ponto flutuante IEEE-754 de 64 bits (53 bits de significando, ~15 dígitos decimais exatos), de modo que inteiros acima de `2**53` perdem precisão na origem se gravados como número no Excel (só preservam exatidão no Excel quando armazenados como texto). Já na ingestão de arquivos `.csv`, o projeto lê com `dtype=str` e valida via `int`/`Decimal`, preservando precisão integral acima de `2**53`. O uso de `Decimal(str(...))` elimina erros acumulados de soma, mas depende da representação recebida da planilha.
