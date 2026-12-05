# Bitácora de Hipótesis Cuantitativas — Tesis S&P 500

Registro cronológico de observaciones de mercado, definiciones operacionales y resultados empíricos antes de validación final.

---

## Hipótesis #001: Reversión a la media en bandas de ±2σ del VWAP intradía
- **Fecha de registro:** 2026-12-04
- **Activo y frecuencia:** SPY (ETF S&P 500), velas de 5 minutos, sesión regular NY (09:30–16:00 ET).
- **Muestra exploratoria:** Últimos 60 días hábiles (~50 eventos).
- **Regla evaluada:** Entrar en dirección contraria (reversión al VWAP) en el primer cruce diario de +2σ o -2σ (excluyendo los primeros 60 min de apertura). Costo asumido: 2 bps ida y vuelta.
- **Signo esperado (teoría retail):** Retorno de reversión positivo y ~95.45% de observaciones dentro de ±2σ.
- **Resultado empírico:**
  - Frecuencia fuera de ±2σ: **7.56%** (vs. 4.55% normal teórico → confirma colas pesadas).
  - Horizonte 15 min: Media bruta `-1.44 bps` (`t = -0.62`), Neta `-3.44 bps`.
  - Horizonte 30 min: Media bruta `-1.98 bps` (`t = -0.68`), Neta `-3.98 bps`.
  - Horizonte 60 min: Media bruta `-5.25 bps` (`t = -1.34`), Neta `-7.25 bps`.
- **Conclusión:** No existe evidencia estadística de reversión a la media tras cruzar ±2σ en esta muestra; el signo promedio apunta a continuación de tendencia, aunque sin significancia estadística.
- **Código asociado:** `01_diagnostico_vwap_spy.ipynb`
