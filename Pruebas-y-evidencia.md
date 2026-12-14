# Pruebas y evidencia

Medido el 13 dic 2026; detalle en `docs/EVIDENCIA-RNF.md` del repo.

| Métrica | Resultado |
|---|---|
| Tests backend | 1.074 |
| Tests front | 230 |
| E2E Playwright | 6/6 en CI |
| Cobertura backend | 88,56 % (92 % sin `config/` ni `mcp_oauth/`) |
| Latencia mediana en producción | 0,45–0,53 s (máx. 0,67 s) |
| CodeQL | 0 alertas abiertas |
| Pago real Wompi | $2.000 COP aprobado, 11 dic 2026 |
| Responsive | Sin desborde a 320/390 px; inputs ≥16 px; táctiles ≥44 px |

## Lo honesto
- **Concurrencia débil:** 20 peticiones simultáneas → mediana 4,15 s. Los 500 usuarios concurrentes del RNF no están demostrados.
- Avisar al terminar una tutoría (RF-20) es parcial: se avisa al cancelar, no un aviso propio al terminar.
- Apps nativas Expo en curso, sin APK/IPA verificados aún.
