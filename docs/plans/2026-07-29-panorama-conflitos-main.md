# Panorama de reconciliação — `candidatura-agent` local vs `linkedin-job-scraper/main`

## Resumo executivo

- `main` local e `origin/main` **não têm merge-base**. Não é merge comum; é reconciliação de histórias independentes.
- A árvore canônica mais atual hoje é **`fix/destravar-envio-candidaturas`** (`46816be`), não o `main` local (`645d285`).
- O conflito principal é **estrutural**:
  - remoto `linkedin-job-scraper/main`: scraper legado na raiz + `application-agent/` aninhado;
  - local `candidatura-agent`: produto promovido para a raiz do repo.

## Estado observado

- `fix/destravar-envio-candidaturas` local = `origin/fix/destravar-envio-candidaturas` (`46816be`)
- `main` local = `645d285`
- `origin/main` = `d35d619`

Commits em `fix/destravar-envio-candidaturas` que ainda não estão no `main` local:
- `46816be` feat: integrar coleta do LinkedIn e ampliar dashboard local
- `5e00cae` docs: registrar o plano de destravamento e ampliar ATS de simulação
- `57aa03e` fix: exigir evidência real de preenchimento e de envio
- `bd7249e` feat: reabrir candidaturas para nova tentativa
- `2fad8d1` feat: unificar e ampliar o registro de ATS
- `57168ce` feat: consultar respostas aprovadas do perfil antes de bloquear campos

## Matriz de decisão

### A. Manter como base canônica do futuro `main`

Usar a árvore de `fix/destravar-envio-candidaturas` / raiz do `candidatura-agent` como fonte principal para:

- `src/candidatura_agent/collect.py`
- `src/candidatura_agent/dashboard_page.py`
- `src/candidatura_agent/linkedin.py`
- `docs/COMO-FUNCIONA.md`
- `docs/arquitetura.html`
- `docs/plans/2026-07-13-candidatura-autonoma.md`
- `docs/plans/2026-07-23-destravar-envio.md`
- `docs/site-automation.md`
- `.github/workflows/notify-toolkit-site.yml`
- `AGENTS.md`
- `CLAUDE.md`
- `config.json`

Motivo: esses arquivos representam o produto já consolidado e não existem no `origin/main` legado.

### B. Já estão alinhados entre app local e `application-agent/` remoto

Podem ser portados sem discussão de comportamento:

- `scripts/run_dashboard.sh`
- `scripts/run_hourly.sh`
- `scripts/run_report.sh`
- `src/candidatura_agent/__init__.py`
- `src/candidatura_agent/daily_report.py`
- `src/candidatura_agent/notifications.py`
- `src/candidatura_agent/policy.py`
- `src/candidatura_agent/report.py`
- `src/candidatura_agent/run_lock.py`
- `tests/fixtures/generic_form.html`
- `tests/test_dashboard.py`
- `tests/test_policy.py`
- `tests/test_report.py`
- `tests/test_run_lock.py`

### C. Divergência real de código — precisam reconciliação consciente

Esses arquivos têm comportamento diferente entre a raiz local e `application-agent/` do remoto:

- `.gitignore`
- `README.md`
- `pyproject.toml`
- `scripts/setup.sh`
- `scripts/status.sh`
- `src/candidatura_agent/adapters.py`
- `src/candidatura_agent/asset_cli.py`
- `src/candidatura_agent/assets.py`
- `src/candidatura_agent/browser.py`
- `src/candidatura_agent/dashboard.py`
- `src/candidatura_agent/db.py`
- `src/candidatura_agent/hourly.py`
- `src/candidatura_agent/ingest.py`
- `tests/test_adapters.py`
- `tests/test_asset_cli.py`
- `tests/test_assets.py`
- `tests/test_browser.py`
- `tests/test_hourly.py`
- `tests/test_ingest_db.py`
- `tests/test_notifications.py`

Pontos mais sensíveis observados:
- `db.py`: remoto tem `connect()` com context manager + commit/rollback + `asset_queue(stage=...)`.
- `ingest.py`: remoto aceita contrato/feed padronizado e preserva `source_score`/`external_id` com fallback melhor.
- `asset_cli.py`/testes: remoto cobre melhor o estágio `resume`.
- `browser.py` / `adapters.py`: linhagens funcionais diferentes; alto risco de regressão se misturar no escuro.

### D. Legado do remoto que precisa decisão explícita

Esses itens existem em `linkedin-job-scraper/main` e não fazem parte da árvore raiz atual do `candidatura-agent`:

- `.githooks/pre-push`
- `LICENSE`
- `contracts/job-candidate.v1.schema.json`
- `linkedin_jobs.py`
- `linkedin_metrics.py`
- `requirements.txt`
- `scripts/audit_public_tree.py`
- `skills/linkedin-job-setup/SKILL.md`
- `tailor_cv.py`
- `tests/test_job_contract_output.py`

Decisão necessária por item:
- **preservar na raiz**,
- **mover para `legacy/`**,
- **integrar na nova arquitetura**, ou
- **aposentar**.

## Conclusão objetiva

O trabalho para colocar o `main` definitivo no `linkedin-job-scraper` não é resolver conflito de merge. É:

1. escolher `fix/destravar-envio-candidaturas` como base canônica;
2. portar para o `main` público apenas o legado do scraper que ainda tem valor real;
3. remover a duplicação estrutural `application-agent/` vs raiz;
4. reconciliar conscientemente os 20 arquivos divergentes.

## Recomendação

A sequência menos burra é:

1. criar um branch de reconciliação a partir de `fix/destravar-envio-candidaturas`;
2. reintroduzir do remoto antigo só o que for mantido (`LICENSE`, talvez `linkedin_jobs.py`, `tailor_cv.py`, `contracts/`);
3. decidir destino de `application-agent/` aninhado: o ideal é **sumir** e a raiz virar a única verdade;
4. só então promover isso para `main` no repo `linkedin-job-scraper`.
