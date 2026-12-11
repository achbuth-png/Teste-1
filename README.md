# Slides da loja

App de uma página para montar apresentações de slides com a identidade da loja.

- **Marca da loja:** nome, logo (e versão clara), cores principal/fundo/destaque, fonte e contatos.
- **Modelos no padrão Novacasa** (editorial: fotos sangradas, títulos grandes em Raleway Black, menu discreto no rodapé): Sobre a loja, Cliente, Briefing, Ambiente, Foto do projeto e Obrigado.
- **Fotos:** anexe por clique ou arrastando; "+ Ambiente com fotos" cria o slide de abertura do ambiente e um slide por foto.
- **Apresentar** em tela cheia (setas do teclado) e **baixar** em PDF, PowerPoint (.pptx) ou PNG.

## Como usar

Tudo está em `index.html`. Ele foi feito para rodar como artifact do Claude, que fornece o
salvamento compartilhado (`db`), o envio de imagens (`assets`) e os downloads.
Aberto direto no navegador, o app funciona salvando só no navegador (localStorage)
e o botão de baixar fica oculto.
