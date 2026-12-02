# Prompt de setup do segundo cérebro

Template: https://github.com/leomontenegro2104/cerebro-template (público, com `LEIA-ME.md`, `CLAUDE.md` com setup de primeira sessão, skills `/ingest`, `/salvar` e `/revisao-semanal`, e Obsidian Git já configurado).

## Antes do prompt (a pessoa faz, 10 min)
1. Criar conta no GitHub com 2FA. Assinar o Claude Pro e instalar o app Claude desktop, o Obsidian e o GitHub Desktop.
2. No template, clicar em **Use this template → Create a new repository**, marcar **Private** e criar.
3. No GitHub Desktop, em *File → Clone repository*, clonar o repo novo numa pasta fácil (ex.: `Documentos/cerebro`).
4. No app Claude, aba **Code**, abrir essa pasta e colar o prompt abaixo.

## Prompt (copiar e colar)

```text
Esta pasta é o meu segundo cérebro, criado a partir do template cerebro-template. Quero deixar ele pronto para usar hoje. Siga nesta ordem e me pergunte uma coisa por vez:

1. Leia LEIA-ME.md, CLAUDE.md, MAP.md e os arquivos de me/. Confira com git status e git remote -v que a pasta é um repositório ligado ao meu GitHub e que o repo é privado. Se não for privado, pare e me avise.

2. Faça a "Primeira sessão (setup)" do CLAUDE.md:
   - pergunte meu nome e troque [NOME] em todo o vault;
   - ajuste os pronomes do CLAUDE.md (ela/ele) para os meus;
   - pergunte quais áreas da vida quero organizar (sugira trabalho, estudos, finanças, saúde, casa) e crie uma pasta kebab-case por área, cada uma com MAP.md, listada na tabela de Camadas e no MAP.md raiz.

3. Rode a entrevista de me/entrevista-identidade.md: uma pergunta por vez, no máximo 20. Eu posso responder por voz, então aceite respostas longas e bagunçadas. No fim, mostre o que vai gravar em me/user.md, me/soul.md e me/anti-slop.md e só grave depois que eu aprovar.

4. Pergunte se tenho material para carregar agora (export do Notion, do ChatGPT, Google Docs, PDFs, anotações). Se sim, me diga para colocar em inbox/import/ e rode /ingest. Se não, pule.

5. Preencha hot.md com 3 a 5 prioridades minhas do momento, tiradas da entrevista.

6. Apague a seção "Primeira sessão" do CLAUDE.md, registre tudo no log.md, faça commit e push direto na main com mensagem curta em português.

7. Termine com um resumo de 5 linhas: o que foi criado, como abrir a pasta no Obsidian (Open folder as vault, ativar plugins da comunidade e instalar o Web Clipper com destino inbox/clips) e a rotina de uso: /ingest quando salvar material, /salvar no fim de uma conversa boa, /revisao-semanal uma vez por semana.

Regras: nunca escreva senha, CPF, número de conta ou cartão em nenhum arquivo. me/ é meu, só edite com a minha aprovação. Não invente nada sobre mim: se faltar informação, pergunte ou marque com > [!question].
```

## Depois do setup
- Obsidian: *Open folder as vault* na mesma pasta, confiar no autor e ativar os plugins (o Obsidian Git faz pull ao abrir e commit/push a cada 15 min).
- Web Clipper no navegador com destino `inbox/clips`.
- Uso diário: salvou algo → `/ingest`; conversa boa → `/salvar`; semanal → `/revisao-semanal`.
