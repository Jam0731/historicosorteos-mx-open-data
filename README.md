# HistóricoSorteos.com — Open Historical Data Companion (Mexico Public Draws, 1984–2026)

> **Independent public historical archive and statistical tool site — NOT affiliated with Lotería Nacional or Pronósticos para la Asistencia Pública. No ticket sales, no bets, no payments or deposits.**

This repository documents the public dataset schemas, era boundaries, and Excel-ready UTF-8 BOM CSV exports maintained at [HistóricoSorteos.com](https://historicosorteos.com/).

**Direct CSV Download Center (Free, No Login, No Captcha):**  
[descargar datos históricos en CSV y Excel (UTF-8 BOM)](https://historicosorteos.com/descargar-datos-historicos/)

---

## Dataset Coverage (57,308+ Verified Official Draws)

All historical series originate from official public records published by Lotería Nacional de México (`loterianacional.gob.mx`) and are normalized to the **`America/Mexico_City` (UTC-6)** timezone.

| Series | Historical Span | Verified Records | Official Rules & Notes | Live Archive |
|---|---|---:|---|---|
| **Tris** | 1996-07-20 to Present | 34,184 | 4-digit format (`#2913–#11032`); 5-digit format from `#11033` (2007-09-03, 26,065+ draws); Multiplicador sphere from `#29808` (2022-12-19). Official skipped draw `#9458` (2005) is preserved as absent and never fabricated. | [Tris Histórico](https://historicosorteos.com/tris/historico/) |
| **Chispazo** | 1999-01-05 to Present | 12,436 | Sequential draws `#1` onward with zero gaps; modern 28-sphere era (`1–28`) begins 2006-01-01 (replacing legacy 25-sphere era). Two daily slots (`De las Tres` & `Clásico`). | [Chispazo Histórico](https://historicosorteos.com/chispazo/historico/) |
| **Melate (+ Revancha / Revanchita)** | 1984-08-19 to Present | 4,304 | Zero gaps since `#1`. Six urn-size expansions (`39 → 44 → 47 → 50 → 51 → 56` spheres); modern 56-sphere series starts 2007-01-01 (2,314+ draws). Pre-1993 MXP jackpots are separated from modern MXN jackpots. | [Melate Histórico](https://historicosorteos.com/melate/historico/) |
| **Melate Retro** | 2010-06-01 to Present | 1,695 | 6 natural balls (`1–39`) + 1 Adicional ball, zero gaps since `#1`. | [Melate Retro Histórico](https://historicosorteos.com/melate-retro/historico/) |
| **Gana Gato** | 2006-11-04 to Present | 3,101 | 8 outer cells (`F1–F8`, values `1–5`) around a free center wildcard (`★`). | [Gana Gato Resultados](https://historicosorteos.com/gana-gato/resultados/) |
| **Progol (+ Progol Revancha)** | 1993-08-15 to Present | 1,588 | 14 football matches (`L`, `E`, `V`) + 7 Revancha matches (`#1418+` from 2007-09-09). | [Progol Histórico](https://historicosorteos.com/progol/historico/) |

---

## Export Formats (Dual UTF-8 BOM CSVs)

Every game on the [CSV Download Center](https://historicosorteos.com/descargar-datos-historicos/) is exported in **two CRLF (`\r\n`) CSV variants encoded in UTF-8 with BOM (`\uFEFF`)** so Spanish characters (`Día`, `Clásico`, `Sábado`) render cleanly in desktop Microsoft Excel, LibreOffice Calc, Google Sheets, Python (`pandas`), and R:

1. **`*-oficial.csv`** — Preserves original official draw column order and `DD/MM/YYYY` date strings.
2. **`*-ordenado.csv`** — Analysis-ready layout with ISO `YYYY-MM-DD` dates, sorted ball columns (where applicable), and precomputed descriptive columns (`SUMA`, `PARES`, `PRIMOS`, `CONSECUTIVOS`, `REPETIDOS`, or `LOCALES/EMPATES/VISITAS/RACHA_MAX` for Progol).

### Public Static JSON Endpoints

The web portal consumes lightweight yearly JSON shards and summary manifests under `/data/`:

- `/data/latest.json` — Most recent verified results with `America/Mexico_City` timestamp.
- `/data/{game}-{year}.json` — Yearly shards (for example `/data/tris-2026.json`) using compact keys: `c` (concurso), `d` (ISO date CDMX), `s` (time slot slug), `n` (winning numbers array), `a` (additional ball), `m` (Tris Multiplicador boolean), `b` (jackpot in MXN).
- `/data/impuestos-estados.json` — Official 32-state retention schedule under LISR Art. 138.
- `/data/stats-summary.json` — Precomputed frequencies, gaps, and era-filtered summaries.

For full validation rules and walk-forward statistical audit boundaries, see [Metodología y Fuentes de Datos](https://historicosorteos.com/metodologia-datos/).

---

## 32-State Tax Reference (LISR Art. 138) & 60-Day Claim Rule

Under **Article 138 of Mexico's Ley del Impuesto sobre la Renta (LISR)**, official prize payouts apply a **1.00% federal ISR** withholding (provided the state tax does not exceed 6.00%) plus the state rate of the entity where the prize is claimed:

- **2.65% total** in **Zacatecas** (1.00% federal + 1.65% state)
- **6.00% total** in **Morelos** (1.00% federal + 5.00% state)
- **6.95% total** in **Durango** (1.00% federal + 5.95% state)
- **7.00% total** in the remaining **29 states** (including CDMX, Estado de México, Jalisco, Nuevo León)

Interactive 32-state calculator, Cachito (1/20 series) converter, SAT `$600,000 MXN` annual reporting note, and **60-calendar-day** unified claim deadline tracker (effective since January 2021):  
[Calculadora de Impuestos de Lotería en México (32 Estados)](https://historicosorteos.com/impuestos-loteria-mexico/)

---

## Español (Resumen de Datos Abiertos)

**HistóricoSorteos.com** es un archivo histórico público independiente y gratuito que reúne más de **57,308 sorteos oficiales** de México (Tris, Chispazo, Melate, Melate Retro, Gana Gato y Progol) desde 1984, normalizados al huso horario **`America/Mexico_City` (UTC-6)**.

- **Descarga gratuita en CSV / Excel (UTF-8 con BOM, sin registro ni captcha)**: [historicosorteos.com/descargar-datos-historicos/](https://historicosorteos.com/descargar-datos-historicos/)
- **Tabla oficial de retenciones por estado (32 entidades · LISR Art. 138) y vigencia de 60 días naturales**: [historicosorteos.com/impuestos-loteria-mexico/](https://historicosorteos.com/impuestos-loteria-mexico/)
- **Metodología de validación sin huecos y separación por etapas**: [historicosorteos.com/metodologia-datos/](https://historicosorteos.com/metodologia-datos/)

> **Aviso importante (18+):** Sitio informativo y estadístico independiente. No somos Lotería Nacional ni Pronósticos para la Asistencia Pública. No vendemos boletos, no intermediamos apuestas ni recibimos depósitos. Todos los sorteos son aleatorios e independientes; los resultados oficiales válidos para cobro son exclusivamente los emitidos por Lotería Nacional junto con el boleto físico autorizado.
