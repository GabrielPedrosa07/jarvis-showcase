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

---

## 2026-12-17 — Reconhecimento de Fala Offline em PT-BR + Wake Word em Segundo Plano

### Arquitetura em duas etapas
Para evitar depender da nuvem (e da instabilidade da `Web Speech API` no desktop) quando o assistente está em segundo plano no Windows, o **J.A.R.V.I.S** separa a detecção da palavra de ativação da transcrição completa da frase:

1. **Wake Word contínuo e leve (`desktop/wake-word.ps1` + `desktop/main.cjs`):**
   - O processo principal do Electron sobe em segundo plano (`windowsHide: true`) um script PowerShell usando `System.Speech.Recognition.SpeechRecognitionEngine` com uma gramática restrita apenas às variações do gatilho (`"jarvis"`, `"oi jarvis"`, `"fala jarvis"`, `"ok jarvis"`, `"hey jarvis"`), filtro de confiança mínima (`0.56`) e fallback automático de cultura (`pt-BR`, `pt-PT`, `en-US`, `en-GB`).
   - Cada evento sai em *stdout* como JSON (`status`, `wake-word`, `restart`, `error`), permitindo que o Electron acorde a interface ou dispare a notificação nativa sem consumir CPU com um modelo pesado o tempo todo.

2. **Transcrição offline em PT-BR (`desktop/native-stt.py` + `js/speech.js`):**
   - Quando ativado pela *wake word* ou pelos atalhos (`Espaço` / `Shift + Espaço`), o `SpeechManager` prioriza a ponte nativa (`window.jarvisDesktop.startNativeListening`) em vez do reconhecimento do navegador.
   - O Electron executa o `native-stt.py` com **Vosk (`KaldiRecognizer`)** + `sounddevice` em PCM 16-bit mono, medindo a energia RMS dos blocos de áudio para detectar início de fala e encerrar automaticamente após silêncio (`silence-ms`) ou tempo máximo (`timeout-ms`), emitindo eventos `ready`, `listening`, `partial`, `result` e `end` em JSON.

### Aprendizado técnico
- Manter uma gramática enxuta no `System.Speech` para o *wake word* e só abrir o `KaldiRecognizer` do Vosk na hora da frase resolve dois problemas comuns em assistentes desktop: reduz falsos positivos enquanto o microfone fica aberto e evita latência ou falha de rede no reconhecimento em português.
