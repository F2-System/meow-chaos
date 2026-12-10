# MEOW.exe — Cat Chaos

Um mini-site interativo: cada clique em **MEOW** aumenta o caos felino. São cinco níveis, miados gerados no próprio navegador (Web Audio API), gatos em ASCII, flashes e efeitos visuais.

## Publicar no GitHub Pages

1. Extraia o ZIP.
2. Crie um repositório no GitHub (por exemplo `meow-chaos`).
3. Envie **os quatro arquivos** (`index.html`, `style.css`, `script.js`, `README.md`) para a raiz do repositório.
4. No repositório, abra **Settings → Pages**.
5. Em **Build and deployment**, escolha **Deploy from a branch**.
6. Selecione a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
7. Aguarde alguns minutos. O GitHub mostrará o endereço público do site na mesma página.

## Personalização

- `script.js`: textos, quantidade de gatos por nível e som sintetizado.
- `style.css`: cores, animações e layout.
- `index.html`: textos e estrutura.

Não precisa de servidor, banco de dados ou chave de API. O som começa após o primeiro clique porque navegadores bloqueiam áudio automático antes de uma interação do usuário.
