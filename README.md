# Atividade de Inteligência Artificial - Teachable Machine

Este projeto é uma aplicação web simples que integra um modelo de classificação de imagens treinado no **Google Teachable Machine**. O objetivo é demonstrar a utilização de IA no navegador para tomar decisões em tempo real com base na entrada da webcam.

🔗 **Acesse o projeto rodando aqui:** [https://anthonygabrielaa.github.io/Atividade-IA/](https://anthonygabrielaa.github.io/Atividade-IA/)

## 📋 Funcionalidades
A aplicação atende aos requisitos da atividade da seguinte forma:
1.  **Integração de Modelo:** Carrega um modelo de `TensorFlow.js` treinado para diferenciar entre duas classes visuais (Ex: Presença detectada vs. Fundo vazio).
2.  **Tomada de Decisão no Fluxo:** O código monitora as probabilidades em tempo real.
    * Se a **Classe 1** (Presença) tiver > 85% de certeza, o fundo da tela fica **VERDE** e o status muda para "Acesso Permitido".
    * Se a **Classe 2** (Fundo/Outro) for predominante, a tela fica **CINZA** e aguarda detecção.

## 🛠 Tecnologias Utilizadas
* HTML5 / CSS3
* JavaScript (ES6)
* [TensorFlow.js](https://www.tensorflow.org/js)
* [Teachable Machine Image Model](https://teachablemachine.withgoogle.com/)

## 🚀 Como testar
1.  Acesse o link do GitHub Pages acima.
2.  Permita o acesso à câmera quando o navegador solicitar.
3.  O modelo começará a classificar os frames da webcam automaticamente.
4.  Posicione-se frente à câmera (ou mostre o objeto treinado) para ver a reação da interface.

---
Desenvolvido para a disciplina de Inteligência Artificial.
