# YourVoice — RVC Voice Conversion

YourVoice é um projeto de conversão de voz baseado na tecnologia RVC (Retrieval-based Voice Conversion), desenvolvido com uma interface própria em Gradio e execução pelo Google Colab.

O objetivo é reunir treinamento e conversão de voz em uma interface simples, organizada e acessível.

🎯 Objetivo

O YourVoice busca simplificar o processo de conversão de voz, permitindo que o usuário treine seus próprios modelos e utilize modelos já existentes.

O projeto será organizado em duas áreas principais:

- Train Models: treinamento de modelos de voz a partir de arquivos de áudio autorizados.
- Convert Voice: conversão de áudio utilizando modelos de voz previamente treinados.

⚙️ Funcionalidades planejadas

1. Train Models

Área destinada ao treinamento de modelos de voz.

- Seleção de arquivos de áudio pelo usuário.
- Declaração de autorização para utilização da voz.
- Configuração do treinamento.
- Salvamento dos modelos treinados.
- Preservação de checkpoints para possibilitar a retomada de treinamentos.

2. Convert Voice

Área destinada à conversão de áudio.

- Importação de modelos ".pth".
- Importação opcional de arquivos ".index".
- Seleção de arquivos de áudio.
- Possibilidade de gravação pelo microfone.
- Conversão e disponibilização do resultado para download.

💻 Ambiente de execução

O projeto será preparado para funcionar no Google Colab, utilizando uma interface Gradio.

A execução poderá utilizar GPU ou CPU, dependendo dos recursos disponíveis e da compatibilidade das dependências.

🔐 Uso responsável

O treinamento exige que o usuário declare possuir autorização para utilizar a voz presente no áudio enviado.

A declaração não substitui a autorização propriamente dita.

O YourVoice não deve ser utilizado para imitar pessoas sem consentimento, enganar terceiros ou produzir conteúdo fraudulento.

📌 Estado do projeto

Status: Em desenvolvimento.

As funcionalidades descritas neste documento representam os objetivos do projeto. Sua disponibilidade dependerá da implementação e dos testes correspondentes.

🧠 Tecnologia

O YourVoice utiliza a tecnologia RVC como base para conversão de voz e Gradio como estrutura para sua interface.

- "RVC — Retrieval-based Voice Conversion" (https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI)
- "Gradio" (https://www.gradio.app/)

📄 Licença

A licença do projeto será definida antes da distribuição pública.

---

YourVoice
Voice conversion made accessible.
