# 🎙️ Guia de Narração (ElevenLabs) e Edição (CapCut)

## 1. Gerando a Voz no ElevenLabs

1. Acesse [ElevenLabs](https://elevenlabs.io/) e faça login.
2. Vá em **Text to Speech**.
3. Escolha uma voz compatível com **Português (Brasil)** (ex: *Antoni*, *Adam*, *Rachel* ou vozes da biblioteca da comunidade em PT-BR) e selecione o modelo **Eleven Multilingual v2**.
4. Cole o texto limpo gerado no **Prompt 3** (`prompts/01-roteiro-chatgpt.md`).
5. Ajuste as configurações sugeridas:
   - **Stability:** `45%` a `55%` (mais expressividade sem perder consistência)
   - **Similarity:** `75%`
   - **Style Exaggeration:** `10%` a `20%`
6. Clique em **Generate** e baixe o arquivo `.mp3`.

> 💡 **Dica:** Se o episódio tiver dois apresentadores, gere as falas de cada personagem separadamente e junte na edição!

---

## 2. Editando o Podcast no CapCut

1. Abra o [CapCut](https://www.capcut.com/pt-br/) (Web ou Desktop) e crie um novo projeto.
2. Importe:
   - Os áudios gerados no ElevenLabs.
   - Uma trilha sonora livre de direitos autorais (ex: *Lo-fi Tech* ou *Ambient Electronic* da própria biblioteca do CapCut ou Pixabay Music).
3. Na linha do tempo:
   - Deixe a trilha de abertura um pouco mais alta nos primeiros `3-5 segundos`.
   - Abaixe o volume da trilha para cerca de `-18 dB` a `-22 dB` (ou `10%` a `15%`) quando a voz começar.
   - Corte pausas muito longas ou respirações estranhas.
4. Exporte apenas o áudio no formato **MP3** e salve no repositório como:

`output/podcast_editado.mp3`
