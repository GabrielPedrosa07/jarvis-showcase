# J.A.R.V.I.S Desktop — Vitrine Visual & Arquitetura

Diário visual e técnico do **J.A.R.V.I.S**, projeto pessoal de assistente desktop em **Electron 41**, **Node.js/Express**, **JavaScript puro (Canvas 2D)** e reconhecimento de voz offline em PT-BR com *wake word* em segundo plano.

*(O código completo do assistente segue em repositório privado; este espaço reúne os prints da interface e aprendizados de arquitetura.)*

---

## 2026-12-16 — Orbe Vivo com Simplex Noise 3D em JavaScript Puro

![Interface futurista do J.A.R.V.I.S Desktop em dark mode com orbe animado e grade holográfica](screenshots/2026-12-16-jarvis-orb-ui.png)

### Visual e experiência na prática
A tela principal foi desenhada para rodar leve na bandeja do Windows: fundo escuro com grade holográfica, partículas sutis, um orbe central reativo ao microfone e atalhos rápidos (`Espaço` para fala única, `Shift + Espaço` para escuta contínua e *wake word* `"Jarvis"`).

### Detalhe técnico
- Em vez de puxar uma biblioteca 3D pesada (como Three.js) só para a animação central, o módulo `js/orb.js` implementa um **Simplex Noise 3D** compacto em JavaScript puro (com tabela de permutação embaralhada por *Fisher-Yates* com semente determinística) para deformar o contorno do orbe de forma orgânica e fluida no Canvas.
- Isso mantém o app desktop leve e responsivo mesmo rodando junto com o backend local e o motor de reconhecimento de voz.
