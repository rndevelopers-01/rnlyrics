# RN Lyrics
## Gerar o instalador para Windows
Opção 1 (GitHub): envie esta pasta a um repositório, abra Actions > Instalador RN Lyrics > Run workflow e baixe o arquivo gerado.
Opção 2 (no PC): instale Node.js 22.12+, Python e Visual Studio Build Tools (C++), e rode:
    npm install
    npm run build
    npx electron-builder --config config/building/electron-builder.yaml --win --publish never
O instalador fica na pasta dist.
