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

---

## Familia Cerrada de Hipótesis Oficiales ($K = 10$) — Congelada el 2026-12-04
* **Activo:** SPY (ETF S&P 500), barras de 1 minuto (09:30–16:00 ET).
* **Partición:** In-Sample (2016–2021) | Out-of-Sample (2022–2025, un solo uso).
* **Costos base:** 1 pb por lado (2 pb ida y vuelta). Máximo 1 operación por día por regla. Sin nuevas entradas después de las 15:30 ET.

| ID | Estrategia | Regla / Parámetros | Salida | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **H1** | ORB-15 | Rango apertura 15 min (09:30–09:45) | Cierre EOD (15:55 ET) | Congelada |
| **H2** | ORB-15 Stop | Rango apertura 15 min (09:30–09:45) | Stop lado opuesto del rango o EOD | Congelada |
| **H3** | ORB-30 | Rango apertura 30 min (09:30–10:00) | Cierre EOD (15:55 ET) | Congelada |
| **H4** | ORB-30 Stop | Rango apertura 30 min (09:30–10:00) | Stop lado opuesto del rango o EOD | Congelada |
| **H5** | ORB-60 | Rango apertura 60 min (09:30–10:30) | Cierre EOD (15:55 ET) | Congelada |
| **H6** | ORB-60 Stop | Rango apertura 60 min (09:30–10:30) | Stop lado opuesto del rango o EOD | Congelada |
| **H7** | VWAP ±1.5σ | Calentamiento 30 min, banda ±1.5σ | Toque del VWAP o EOD (15:55 ET) | Congelada |
| **H8** | VWAP ±1.5σ EOD | Calentamiento 30 min, banda ±1.5σ | Cierre EOD (15:55 ET) | Congelada |
| **H9** | VWAP ±2.0σ | Calentamiento 30 min, banda ±2.0σ | Toque del VWAP o EOD (15:55 ET) | Congelada |
| **H10** | VWAP ±2.0σ EOD | Calentamiento 30 min, banda ±2.0σ | Cierre EOD (15:55 ET) | Congelada |
