# OpenCode Go cost/peak

A faixa acima do campo de entrada mostra a tarifa do modelo atual e seu preço por 1M de tokens — nominal ou efetivo com o limite incluído da assinatura OpenCode Go (Go por padrão: $10/mês; por exemplo, o limite de $100 do DeepSeek V4.1 Flash dá um fator ×0.10).

- **Pico** — rosa, com a contagem regressiva até o fim do período.
- **Fora de pico** — verde, também com contagem regressiva.
- **Única** — azul: o modelo não tem horários de pico nem fora de pico.
- **Gratuita** — verde: todos os tokens custam $0, sem período.

À esquerda, o preço da tarifa atual (entrada · saída · cache, e gravação de cache se o modelo cobrar); à direita, a fase, o fim do período no seu fuso horário e o tempo restante.

As configurações ficam nesta página: catálogo de modelos, preço com o limite incluído (Go, Go Plus, Go Teams ou nominal), horários de pico, comportamento, CSS próprio e redefinição. O plug-in sempre segue o idioma da interface do DSH.
