# Crônicas de Crisóres | Conselho Editorial

Interface web do portal editorial do RPG de mesa **Crônicas de Crisóres**.

## Proteção dos dados

Este repositório inclui somente o aplicativo (arquivo `index.html`). **Não publique nele o JSON de backup, os documentos do livro, fichas, mapas nem o Manuscrito Mestre.**

Ao abrir o site pela primeira vez:
1. Clique em **Importar meu backup JSON**.
2. Selecione o arquivo `crisores_editorial_consolidado_v06.json` que foi fornecido privadamente na conversa.
3. Edite e aprove os cards.
4. Use **Exportar JSON** regularmente. Envie o arquivo à Musa no ChatGPT para consolidar novas decisões.

As decisões ficam no armazenamento local do navegador usado. Elas **não são sincronizadas** entre navegadores, computadores ou conversas. Limpar os dados do navegador poderá apagá-las; mantenha backups.

## Hospedagem GitHub Pages

**GitHub Free:** o GitHub Pages normalmente exige que o repositório seja **público**. O GitHub Pages em repositórios privados depende de um plano compatível. Mesmo a partir de um repositório privado, sites Pages são geralmente públicos; não use Pages como controle de acesso a dados do livro.

Se optar por publicar o código:
- Em **Settings → Pages**, escolha **Deploy from a branch**, **main**, **/(root)** e **Save**.
- O endereço esperado é `https://cronicasdecrisores-netizen.github.io/Crisores-editorial/` após a implantação ser concluída.
- A implantação e a disponibilização do endereço devem ser confirmadas no próprio GitHub.

O site publica **apenas a interface vazia**. Nunca altere `index.html` para embutir seus 97 cards ou decisões privadas.

## Atualizações

Atualizações de código podem ser publicadas no mesmo `index.html`, sem necessidade de baixar novas versões do portal. Elas não alteram automaticamente os dados já armazenados no navegador. Faça backup antes de qualquer migração.
