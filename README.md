# J.A.R.V.I.S. // TAP-OS 2.0

Assistente controlado por toques na mesa. O telemóvel fica pousado de costas, o acelerómetro ouve a mesa.

- `index.html` – versão 2.0 (tudo num ficheiro, sem dependências)
- `jarvis-toques.html` – protótipo original

## Usar
1. Servir por HTTPS (GitHub Pages serve: Settings → Pages → branch). O iPhone não dá o sensor sem HTTPS.
2. Abrir no telemóvel, pousar na mesa, carregar em **Iniciar sistema** e não tocar durante a calibração.
3. Dois toques acordam. No computador há **Modo simulação** (espaço = toque, shift+espaço = murro).

## Motor
Passa-alto 1,5 Hz por eixo → |a| → ruído por mediana + MAD → onset com janela de pico de 45 ms →
refratário desde o início do impacto → seguidor de envolvente com τ aprendido da mesa → classificador
de manuseamento → ritmo por grupos (`2·1`, `1!`…) ou por perfis aprendidos (intervalos normalizados,
independentes do andamento). Detetor surdo enquanto o sistema fala, para não se ouvir a si próprio.

## Sonómetro
Microfone sem AGC/cancelamento de ruído → RMS por bloco de 2048 amostras → fração ponderada A (IEC 61672)
calculada no espectro → média Fast 125 ms / Slow 1 s → dB(A). LAeq por média de energia, dose NIOSH
(85 dB(A)/8 h, troca de 3 dB), espectro em 1/3 de oitava e histórico de 60 s. Validado com tons de nível
conhecido: 1 kHz a −20 dBFS dá 83,0 dB(A) (esperado 83,0); 100 Hz dá 64,0 (esperado 63,9).
Sem calibração o valor absoluto erra ±5–10 dB: calibra contra um sonómetro de referência.
