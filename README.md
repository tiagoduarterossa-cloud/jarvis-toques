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
