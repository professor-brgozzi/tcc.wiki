# Passo a passo no Codespaces

## Como funciona

Você cria uma página do seu site assim: coloca o layout (PNG) na pasta `docs/modelos`, ajusta um prompt com o nome da página e pede ao Copilot para gerar o HTML e o CSS. Tudo acontece no navegador, pelo Codespaces — não precisa instalar nada.

**Fluxo de cada página:** layout PNG → prompt → Copilot gera → você revisa → salva e publica.

**O que você precisa ter:**

- Conta no GitHub (com seu login)
- Navegador Chrome ou Edge
- O layout de cada página exportado em PNG

## Etapa 1 — Criar a sua cópia do projeto

Cada aluno trabalha no **seu próprio repositório**, nunca no do professor.

1. Entre no GitHub com o seu login.
2. Abra [github.com/professor-brgozzi/tcc](https://github.com/professor-brgozzi/tcc).
3. Clique no botão verde **Use this template** → **Create a new repository**.
4. Em **Repository name**, use o padrão `tcc-``n``o``m``e``_``d``o``_``p``r``ojeto` (ex.: `tcc-``s``i``te``-``c``a``s``a``s``-``p``er``n``a``b``uca``n``a``s`). Sem acentos e sem espaços.
5. Deixe como **Public** (necessário para publicar no GitHub Pages grátis).
6. Clique em **Create repository**.

Pronto: agora existe `github.com/SEU-USUARIO/``tcc-nome_do_projeto`. É nele que você vai trabalhar até o fim.

## Etapa 2 — Abrir no Codespaces

O Codespaces é o VS Code rodando no navegador, já com o seu projeto aberto.

1. No **seu** repositório, clique no botão verde **Code**.
2. Aba **Codespaces** → **Create codespace on main**.
3. Espere carregar (1 a 2 minutos na primeira vez).
4. Clique no ícone do **Copilot** (topo da tela ou barra lateral) e faça login se pedir.
5. No chat do Copilot, mude o modo para **Agent** (seletor embaixo da caixa de texto). Só no modo Agent ele cria e edita arquivos.

**Para voltar depois:** Code → Codespaces → clique no codespace que já existe. Não crie um novo a cada aula.

## Etapa 3 — Colocar o layout na pasta de modelos

O nome do PNG define o nome da página. Por exemplo: o layout `contato.``p``n``g` vira `contato.html` e `contato.css`.

1. No painel da esquerda (**Explorer**), abra `docs/modelos`.
2. Arraste o PNG do seu computador para dentro dessa pasta.
3. Confira o nome: **minúsculo, sem acento, sem espaço**. Use hífen se precisar (ex.: `sobre-nos.jpg`).
4. Um PNG por página. Comece sempre pela `index.``P``N``G` (página inicial), porque é nela que nascem o cabeçalho e o rodapé das outras páginas.

**Dica:** exporte o layout com largura de 1440 px e no máximo 1 MB. Imagem muito grande deixa a IA mais lenta e pesa no repositório.

## Etapa 4 — Editar e rodar o prompt

**Preparar o prompt (uma vez por página):**

1. Abra a pasta `.github/prompts`.
2. Clique com o botão direito em `grid.prompt.md` → **Copy**, depois clique na pasta → **Paste**.
3. Renomeie a cópia com o nome da sua página:  (Por exemplo: `contato.prompt.md``)`.
4. Abra o arquivo e use **Ctrl+H** (localizar e substituir):
   - troque `grid` por `contato`` ``(``o``u`` ``o`` ``n``o``m``e`` ``que voc``ê`` ``de``u para`` ``a`` ``p``agina``)`
5. Ajuste o **Objetivo** com uma frase sobre a página (ex.: "Criar a página de contato com formulário e mapa").
6. Salve (**Ctrl+S**).

**Rodar:**

1. Com o arquivo do prompt aberto, clique no botão **▷ (play)** no canto superior direito do editor. Outra forma: no chat, digite `/contato`.
2. **Arraste o PNG** de `docs/modelos` para dentro da caixa do chat. Assim você garante que a IA está vendo o layout.
3. Confira se o modo é **Agent** e envie.
4. Se o Copilot fizer perguntas, responda. Ele foi instruído a perguntar quando tiver dúvida.
5. Ao terminar, ele mostra os arquivos alterados. Clique em **Keep** (Manter) para aceitar ou **Undo** (Desfazer) para descartar.

**Regra de ouro:** uma página por vez. Não peça todas as páginas de uma vez.

## Etapa 5 — Ver o site e revisar

1. Abra o terminal: menu ☰ → **Terminal** → **New Terminal**.
2. Digite e dê Enter:

```bash
cd src
python3 -m http.server 8000
```

3. Vai aparecer um aviso no canto da tela: clique em **Open in Browser**. Se o aviso sumir, abra a aba **Ports** e clique no ícone de globo da porta 8000.
4. Para parar o servidor: clique no terminal e aperte **Ctrl+C**.

**Revise antes de aceitar a página como pronta:**

- [ ] Está parecida com o layout PNG?
- [ ] Funciona no celular? (F12 → ícone de celular, teste 375 px)
- [ ] Todos os links do menu e do rodapé abrem a página certa?
- [ ] Imagens têm texto alternativo (`alt`)?
- [ ] O cabeçalho e o rodapé são iguais aos da `index.html`?

**Para corrigir**, peça no chat de forma específica. Ruim: "arruma a página". Bom: "Na contato.html, o botão Enviar está cinza; no layout ele é verde e arredondado. Corrija só isso no contato.css."

Quando todas as páginas existirem, rode o prompt `ajustar-navegacao` para conectar os links entre elas.

## Etapa 6 — Salvar (commit) e publicar - Fazer com auxilio do professor

O Codespaces não é o seu repositório, ou seja, se você não der o comando de salvar na nuvem (commit + sync), o trabalho não chega ao GitHub.

**Salvar no GitHub (toda aula, no final):**

1. Clique no ícone **Source Control** (terceiro ícone da barra lateral esquerda, parece um galho).
2. Escreva uma mensagem curta do que fez. Ex.: `cria pagina contato`.
3. Clique em **Commit**. Se perguntar sobre "stage", clique em **Yes/Always**.
4. Clique em **Sync Changes**.

**Ativar o site (só uma vez):**

1. No seu repositório no GitHub: **Settings** → **Pages**.
2. Em **Source**, escolha **GitHub Actions**.
3. Faça qualquer commit + sync. Acompanhe na aba **Actions**: quando ficar verde, o site está no ar.

Endereço do site: `https://SEU-USUARIO.github.io/``tcc-nome_do_projeto``/`. É esse link que você entrega ao professor.

## Problemas comuns

| Problema | O que fazer |
| --- | --- |
| O prompt não aparece quando digito `/` | Confira se o arquivo está em `.github/prompts/` e termina em `.prompt.md` |
| O Copilot respondeu mas não criou arquivos | Mude o chat para o modo **Agent** e rode de novo |
| A página ficou diferente do layout | Arraste o JPG para o chat e peça correções específicas, uma por vez |
| Mensagem de limite do Copilot | Você gastou a cota do mês. Evite repetir o prompt inteiro: peça só ajustes pontuais |
| "Codespace usage limit" | Sua cota de horas acabou. Apague codespaces antigos e avise o professor |
| O site não atualizou | Veja se fez **Sync Changes** e se a aba **Actions** ficou verde |

## Cuidados com a cota gratuita

A conta grátis do GitHub dá 120 horas-núcleo por mês (cerca de 60 horas na máquina padrão de 2 núcleos) e 15 GB de armazenamento. Estudante verificado no GitHub Education ganha 180.

- Ao terminar a aula, pare o codespace: ☰ → **Codespaces: Stop Current Codespace**. Ele também para sozinho depois de 30 min parado.
- Tenha **um** codespace só. Apague os extras em [github.com/codespaces](https://github.com/codespaces).
- Use sempre a máquina de **2 cores**.
