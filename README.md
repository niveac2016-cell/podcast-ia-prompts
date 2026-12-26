<p align="center">
  <img src="./assets/cover.png" width="300" alt="Capa do Podcast Código & Futuro" />
</p>

<p align="center">
  <a href="https://dio.me/">
    <img src="https://img.shields.io/badge/DIO-Desafio_de_Projeto-28DA77?logo=youtube" alt="DIO - Desafio de Projeto" />
  </a>
  <img src="https://img.shields.io/badge/IA-Podcast_Generativo-6E56CF" alt="IA - Podcast Generativo" />
</p>

<p align="center">
  <strong>🎧 Preview do Podcast</strong>
</p>

<div align="center">
  <audio src="output/podcast_editado.mp3" controls title="Podcast editado"></audio>
</div>

# 🎙️ Podcast Gerado por I.A.s — Tecnologia e Inteligência Artificial

> ℹ️ **Nota:** Este repositório foi desenvolvido como entrega de desafio de projeto da [DIO](https://dio.me/), aplicando uma esteira de prompts para criar um episódio completo de podcast utilizando ferramentas de Inteligência Artificial.

Projeto com o objetivo de produzir um episódio de podcast do zero — do roteiro à capa e edição final de áudio — utilizando uma esteira estruturada de prompts.

## 💻 Tecnologias Utilizadas

- [ChatGPT](https://chat.openai.com/) — Criação da pauta, estrutura e roteiro do episódio
- [Midjourney](https://www.midjourney.com/) — Geração da imagem de capa do podcast
- [ElevenLabs](https://elevenlabs.io/) — Síntese de voz (Text-to-Speech) realista
- [CapCut](https://www.capcut.com/pt-br/) — Edição de áudio, cortes e trilha sonora de fundo

## ✨ Como Foi Feito

1. **Roteiro:** Estruturado com prompts em cadeia no ChatGPT (`prompts/01-roteiro-chatgpt.md`).
2. **Capa:** Gerada no Midjourney com prompt focado em estética tech/podcast (`prompts/02-capa-midjourney.md`) e salva em `assets/cover.png`.
3. **Narração:** Áudio gerado no ElevenLabs a partir do roteiro (`prompts/03-voz-elevenlabs.md`).
4. **Edição Final:** Tratamento de áudio, música de abertura/fundo e exportação em MP3 no CapCut, salvo em `output/podcast_editado.mp3`.

## 📂 Estrutura do Repositório

```text
.
├── assets/
│   └── cover.png                 # Capa do podcast gerada no Midjourney
├── output/
│   └── podcast_editado.mp3       # Áudio final editado do episódio
├── prompts/
│   ├── 01-roteiro-chatgpt.md     # Prompts para geração do roteiro
│   ├── 02-capa-midjourney.md     # Prompts para criação da capa no Midjourney
│   └── 03-voz-elevenlabs.md      # Guia e prompts para narração e edição
└── README.md
```

## 📚 Materiais e Links

- [Roteiro e Prompts do ChatGPT](./prompts/01-roteiro-chatgpt.md)
- [Roteiro Pronto — Episódio 01 (para ElevenLabs)](./prompts/roteiro-episodio-01.md)
- [Prompts de Capa no Midjourney](./prompts/02-capa-midjourney.md)
- [Guia de Narração (ElevenLabs) e Edição (CapCut)](./prompts/03-voz-elevenlabs.md)
- [Link do Template no Figma / Notion (opcional)](https://www.figma.com/)

## 🛠️ Instruções de Reprodução

1. Copie e execute os prompts em [`prompts/01-roteiro-chatgpt.md`](./prompts/01-roteiro-chatgpt.md) no **ChatGPT** para gerar o roteiro.
2. Use os prompts em [`prompts/02-capa-midjourney.md`](./prompts/02-capa-midjourney.md) no **Midjourney** e salve a imagem escolhida como `assets/cover.png`.
3. Leve o roteiro para o **ElevenLabs** seguindo [`prompts/03-voz-elevenlabs.md`](./prompts/03-voz-elevenlabs.md) para gerar as falas.
4. Edite o áudio com trilha sonora no **CapCut** e salve o arquivo final como `output/podcast_editado.mp3`.

## 👨‍💻 Autor

- **Nome:** Seu Nome Aqui
- **GitHub:** [seu-usuario](https://github.com/seu-usuario)
- **LinkedIn:** [seu-linkedin](https://www.linkedin.com/in/seu-linkedin)
