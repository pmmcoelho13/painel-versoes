# Painel: versões

Pacotes de instalação automática do Painel, um programa para Windows com botões grandes e voz em português.
Este repositório só tem as versões. Cada uma está em **Releases**, assinada; o programa recusa as que não tiverem a assinatura certa.
As marcadas como TESTE usam outra chave e outro nome: os painéis normais não as aceitam.

## Componentes de terceiros

O texto completo das licenças vai dentro de cada pacote, em `LICENCAS.txt`.

**Modelo de voz: Parakeet TDT 0.6B v3**, © NVIDIA Corporation, com licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Original: [nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3).
Foi alterado: convertido para o formato do whisper.cpp e reduzido a 4 bits (q4_k) por [ggml-org](https://huggingface.co/ggml-org/parakeet-GGUF). Aqui só mudou o nome do ficheiro.
A NVIDIA não apoia nem recomenda este programa. É fornecido sem garantias.

**[whisper.cpp](https://github.com/ggml-org/whisper.cpp), ggml e parakeet-cli**: Copyright (c) 2023-2026 The ggml authors. Licença MIT.

**[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)**: Copyright (c) 2009 Kazuhiko Arase. Licença MIT.

**Microsoft WebView2 SDK**: Copyright (C) Microsoft Corporation. All rights reserved. Licença de tipo BSD, incluída no pacote.
