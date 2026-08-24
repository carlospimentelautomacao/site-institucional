# Site institucional — Carlos Pimentel Automação

Página única, estática, em `carlospimentelautomacao.com.br`.

HTML e CSS puros. **Zero JavaScript, zero biblioteca, zero fonte baixada da
internet.** Isso não é preguiça: a própria página é a amostra de trabalho que
o visitante avalia sem perceber, e cada dependência a mais é uma coisa a mais
que pode quebrar num site que fica anos no ar sem ninguém olhar.

> **Este repositório é público.** Tudo que entra aqui — código, comentário,
> README, mensagem de commit — fica visível e indexável, e continua no
> histórico do Git mesmo depois de apagado. Anotação interna, nome de cliente
> e raciocínio comercial **não** entram neste repositório: eles vivem em
> `00-marca/site/manutencao-site.md`, na pasta da marca, fora daqui.

---

## 1. Abrir no seu computador

Não precisa de servidor, não precisa instalar nada. Dê dois cliques em
`index.html` e ele abre no navegador.

Se preferir ver como fica servido de verdade — e é o que eu recomendo antes
de publicar qualquer mudança:

```
cd C:\Users\Carlos\Projetos\site-institucional
npx --yes serve .
```

Ele imprime um endereço tipo `http://localhost:3000`. Abra no navegador.

> **O que esse comando é, para você não guardar errado:** `serve` **não** faz
> parte do Node. É um pacote de terceiro, que o `npx` baixa do npm na hora e
> executa sem instalar. Ou seja: precisa de internet na primeira vez, e é
> código de outra pessoa rodando na sua máquina. Para um servidorzinho de
> teste local isso é aceitável; para qualquer coisa que vá para produção,
> não trate `npx` como se fosse ferramenta da casa.
>
> Por que servir em vez de dar clique duplo: aberto por clique duplo o
> endereço começa com `file://`, e nesse modo alguns comportamentos do
> navegador mudam. Esta página é simples o bastante para funcionar dos dois
> jeitos, mas testar do jeito mais parecido com o real é hábito barato.

**Teste no celular sempre.** A maior parte de quem abre esta página chega por
link mandado no WhatsApp. No Chrome, tecle `F12`, clique no ícone de celular
no canto da janela que abrir, e escolha um aparelho na lista.

---

## 2. Os arquivos

```
index.html      todo o conteúdo da página, um bloco embaixo do outro
estilo.css      toda a aparência
imagens/
  logo.png              logotipo para fundo claro (cabeçalho)
  logo-negativo.png     logotipo branco para fundo escuro (rodapé)
  carlos-pimentel.jpg   foto do bloco "Quem faz"
  favicon.png           ícone da aba do navegador
  icone-apple.png       ícone quando salvam o site na tela do iPhone
  og-imagem.jpg         imagem do cartão que aparece no WhatsApp
CNAME           diz ao GitHub Pages qual domínio servir. Não apague.
.nojekyll       desliga um processador do GitHub Pages que não usamos.
.gitignore      o que nunca vai para o repositório
.env.example    explica por que este projeto não tem variável de ambiente
```

São só dois arquivos que você edita: `index.html` e `estilo.css`. Os dois
estão comentados em português, na ordem em que as coisas aparecem na página.

---

## 3. Regras que não se quebram

Leia antes de editar qualquer coisa.

### 3.1 O texto desta página não é livre

A copy foi decidida fora daqui, em `00-marca/site/mensagem-site.md`, e chegou
à versão atual depois de várias rodadas de revisão. Cada frase que parecer
estranha provavelmente é o conserto de um erro que já custou uma rodada.

Três lugares em que a tentação de "melhorar" já derrubou versões anteriores:

- O bloco **"Como isso costuma aparecer"** começa **direto nos quatro itens**,
  sem parágrafo de abertura. Não acrescente abertura.
- A frase *"o prazo conta do acesso liberado, não da assinatura"* é cópia
  literal de uma cláusula contratual. Paráfrase muda o sentido. **Não
  reescreva para soar melhor.**
- O bloco "Quem faz" diz *"quem responde pelo projeto"*, e não *"quem escreve
  o código"*. A diferença é deliberada.

Se algo na copy incomodar, resolva no documento da marca — não aqui.

### 3.2 Endereço não entra. Em lugar nenhum.

A localização desta página é **"Maceió — AL"**, e só. Nenhum endereço de rua
entra na página, no código, neste arquivo, em comentário, em `meta tag` ou em
dado estruturado.

### 3.3 Nada de afirmação sem origem

Nenhum número de cliente, nenhum resultado em porcentagem, nenhum depoimento,
nenhuma estrela, nenhum logotipo de outra empresa, nenhum "anos de
experiência", nenhum "nós" e nenhuma "nossa equipe".

Esta é a regra 1 da casa. Não é preferência de estilo.

### 3.4 Nenhum segredo no repositório

Este projeto não usa nenhuma credencial e não deveria passar a usar. Se em
algum momento parecer que precisa de uma chave de API aqui, o desenho está
errado — pare e reveja antes de escrever a linha.

Se algum dia você commitar um segredo por acidente: **a chave precisa ser
revogada, não só apagada.** Apagar num commit seguinte não adianta — o valor
continua no histórico e o repositório é público.

---

## 4. Como editar

### Trocar um texto

Abra `index.html`, ache o bloco pelo comentário (`Bloco 3 — o que eu faço`) e
edite. Respeitando a seção 3.1.

### Trocar a foto do "Quem faz"

Substitua `imagens/carlos-pimentel.jpg` por outra, **quadrada**. Mantenha o
nome do arquivo e você não precisa mexer no HTML. Se mudar o tamanho em
pixels, ajuste também `width` e `height` na tag `<img>`.

> Por que `width` e `height` estão escritos no HTML mesmo com o CSS mandando
> no tamanho: o navegador usa esses dois números para reservar o espaço da
> imagem antes de ela terminar de baixar. Sem eles, o texto pula na tela no
> meio do carregamento. Isso tem nome — *layout shift* — e é uma das coisas
> que o Google mede.

### Trocar o número do WhatsApp

O número aparece em **cinco** lugares no `index.html`, e eles **não têm o
mesmo formato** — é aqui que dá errado.

| Onde | Como está escrito |
|---|---|
| Botão do cabeçalho | `wa.me/5582991836775` |
| Botão da primeira tela | `wa.me/5582991836775` |
| Botão da chamada final | `wa.me/5582991836775` |
| Link do rodapé | `wa.me/5582991836775` |
| **Texto visível do rodapé** | **`+55 82 99183-6775`** |

Um Localizar e Substituir (`Ctrl+H`) por `5582991836775` pega os quatro
primeiros e **deixa o quinto para trás** — porque o quinto tem espaço e traço.
O resultado é um rodapé em que o número exibido é diferente do número que o
link disca, justamente no bloco cuja função é provar que o contato bate com o
cadastro.

**Busque por `99183`.** Esse pedaço aparece nos cinco: ele está dentro de
`5582991836775` e dentro de `+55 82 99183-6775`. Uma busca só, e você
termina quando ela não achar mais nada do número antigo.

Formato do link:

```
https://wa.me/5582991836775?text=MENSAGEM%20JÁ%20ESCRITA
```

Sem `+`, sem espaço, sem parêntese: código do país (`55`), DDD (`82`), número.
O texto depois de `?text=` vem **codificado para URL** — por isso `Olá` virou
`Ol%C3%A1`. Se for trocar a mensagem, use um codificador de URL; digitar
acento cru ali quebra o link em alguns aparelhos.

### Acrescentar um bloco novo

A página foi montada para receber um bloco a mais entre "Como eu construo" e
"Quem faz" sem precisar refazer nada. Todo bloco segue a mesma forma:

```html
<section class="secao secao--cinza" aria-labelledby="titulo-novo">
  <div class="faixa">
    <h2 id="titulo-novo">Título do bloco</h2>
    <div class="prosa caso">
      <p>Texto.</p>
    </div>
  </div>
</section>
```

Três coisas para não errar:

- **Dois blocos vizinhos não podem ter o mesmo fundo**, senão eles colam e
  viram um só aos olhos. As opções são `secao` (branco), `secao--cinza`,
  `secao--escura` e `secao--azul`.

  Nessa posição específica a conta é esta: "Como eu construo" é branco e
  "Quem faz" é cinza. Entrando um bloco cinza no meio, ele cola no "Quem
  faz" — então **troque o `<section>` do "Quem faz" para `class="secao"`**.
  É uma palavra, e a alternância volta a fechar: branco, cinza, branco, azul.
- O `id` do `<h2>` e o `aria-labelledby` da `<section>` precisam ser iguais.
  É o que dá nome à seção para quem usa leitor de tela.
- Use `<h2>`. Nunca pule de `<h2>` para `<h4>`.

Nenhuma linha de CSS precisa ser escrita: as classes já existem.

---

## 5. Como publicar uma mudança

Depois que o repositório já existe e o GitHub Pages já está ligado (seção 6):

```
cd C:\Users\Carlos\Projetos\site-institucional
git add .
git status
git commit -m "descreve o que mudou, em português"
git push
```

> **Olhe a lista do `git status` antes de commitar. Todas as vezes.**
> `git add .` manda **tudo** que estiver na pasta, inclusive o que você não
> lembra de ter colocado ali. Se um rascunho, um print de reunião ou uma
> anotação tiver caído aqui dentro, ele vai para o histórico público e não
> sai mais — nem apagando depois.
>
> Se aparecer algo que você não reconhece na lista, **pare**. E a regra que
> evita o problema na origem: **anotação interna não mora nesta pasta.** O
> lugar dela é `00-marca/site/manutencao-site.md`, no Dropbox.

O GitHub reconstrói o site sozinho. Leva de alguns segundos a poucos minutos.
Você acompanha em **Actions**, na página do repositório: bolinha verde é
publicado.

Se o navegador insistir em mostrar a versão antiga, force a recarga com
`Ctrl+Shift+R`.

> Mensagem de commit também é pública. Descreva a mudança técnica
> ("corrige quebra de linha do rodapé no celular"), não o contexto comercial.

---

## 6. Primeira vez — colocar no ar

Faça na ordem. Cada passo depende do anterior.

### 6.1 Instalar o Git

**O Git não está instalado neste computador.** Confirmei. Baixe em
<https://git-scm.com/download/win> e instale aceitando as opções padrão.

Feche e reabra o terminal, e confira:

```
git --version
```

### 6.2 Criar a conta no GitHub

Nome de usuário sugerido: **`carlospimentelautomacao`**.

**Confirme se o nome está livre antes de seguir.** Se estiver ocupado e você
escolher outro, o valor do `CNAME` da seção 7 muda junto — e esse erro é
silencioso, o site simplesmente não sobe.

### 6.3 Configurar quem você é

Cada commit grava nome e e-mail do autor, **para sempre e em repositório
público**. Não use o e-mail pessoal.

O GitHub te dá um endereço de proteção, no formato
`00000000+usuario@users.noreply.github.com`. Ele aparece em
**Settings → Emails**, junto da opção *Keep my email addresses private*.

```
git config --global user.name "Carlos Pimentel"
git config --global user.email "COLE-AQUI-O-NOREPLY-DO-GITHUB"
```

> Eu não tenho como saber esse endereço antes da conta existir — o número na
> frente é gerado pelo GitHub. Me mostre a tela e eu confiro com você.

### 6.4 Criar o repositório

Nome: **`site-institucional`**, visibilidade **pública**, e **sem** marcar
"Add a README" (já existe um aqui).

O endereço final fica `github.com/carlospimentelautomacao/site-institucional` —
lê-se sozinho, sem repetir o nome da marca que já está no usuário.

> Público não é escolha estética: no plano gratuito do GitHub, site publicado
> pelo Pages exige repositório público. Está na documentação oficial —
> *"If the account that owns the repository uses GitHub Free [...] the
> repository must be public."* É por isso que a seção 3 deste arquivo existe.

### 6.5 Enviar os arquivos

```
cd C:\Users\Carlos\Projetos\site-institucional
git init
git add .
git status
git commit -m "site institucional de uma pagina"
git branch -M main
git remote add origin https://github.com/carlospimentelautomacao/site-institucional.git
git push -u origin main
```

Este é o commit mais perigoso do projeto: é o que cria o histórico público.
**Leia a lista do `git status` inteira antes de seguir** — o que entrar aqui
fica.

### 6.6 Ligar o GitHub Pages

No repositório: **Settings → Pages**.

- *Source*: **Deploy from a branch**
- *Branch*: **main**, pasta **/ (root)**
- Salvar

O arquivo `CNAME` já está no repositório, então o campo de domínio próprio
deve aparecer preenchido com `carlospimentelautomacao.com.br` sozinho.

> **Não sei como está a tela do GitHub Pages hoje** — ela muda de tempos em
> tempos. Se o que você vir não bater com o que está escrito aqui, me mostre
> a tela em vez de tentar adivinhar.

### 6.7 Apontar o DNS — seção 7

### 6.8 Ligar o HTTPS

De volta em **Settings → Pages**, marque **Enforce HTTPS**.

A documentação do GitHub avisa que essa opção **pode levar até 24 horas para
ficar disponível**, porque o certificado só é emitido depois que o DNS já está
apontando certo. Se estiver cinza, não é erro — é cedo. Volte no dia seguinte.

---

## 7. DNS no registro.br — site e e-mail na mesma configuração

**Objetivo:** com o domínio `carlospimentelautomacao.com.br` e um painel só,
fazer duas coisas diferentes funcionarem ao mesmo tempo:

- **o site** carregar do GitHub Pages;
- **o e-mail** `contato@carlospimentelautomacao.com.br` entregar no Zoho Mail.

Os dois moram na mesma zona de DNS e **não brigam** — a seção 7.4 explica por
quê. É por isso que o DNS fica no próprio registro.br, em vez de ser movido
para outro serviço.

> **Leia a seção 7.5 antes de abrir o painel.** Ela explica o que é um
> registro `MX` e por que acrescentar registro é diferente de trocar
> nameserver. Você vai fazer isso em todo projeto de cliente daqui para
> frente, e é o tipo de coisa que dá errado em silêncio.

### 7.1 Antes de abrir o painel do registro.br

Dois valores **não existem** até você criar as contas — eles são gerados e só
aparecem dentro dos painéis. Junte os dois antes de começar, senão você vai
ter que voltar no meio:

| Valor | Onde ele aparece |
|---|---|
| Seu usuário do GitHub | você escolhe ao criar a conta (seção 6.2) |
| **Código de verificação do Zoho** (o `zb...`) | só dentro do Admin Console do Zoho, depois de adicionar o domínio |

**Me mostre a tela do Zoho quando chegar nesse ponto.** O código de
verificação é único por domínio — o Zoho diz literalmente que *"o código ZB de
um domínio não funciona quando adicionado ao DNS de um domínio diferente"*.
Não tem como eu adivinhar o seu, e não vou inventar.

Entre no registro.br com a conta do CNPJ, abra o domínio e vá na área de
edição de zona / registros DNS.

### 7.2 Os registros do site — GitHub Pages

**Quatro registros `A`, todos no domínio raiz** (o campo de nome fica **vazio**
ou com `@`, conforme o painel):

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

**Quatro registros `AAAA`, também no domínio raiz** (é o mesmo destino, em
IPv6; sem eles, quem estiver em rede só-IPv6 não abre o site):

```
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

**Um registro `CNAME` para o `www`:**

```
nome:    www
destino: <SEU-USUARIO-DO-GITHUB>.github.io
```

Se o usuário for mesmo `carlospimentelautomacao`, o destino fica
`carlospimentelautomacao.github.io`. **Confirme o usuário que você realmente
criou** (seção 6.2) antes de digitar — errar aqui não dá mensagem de erro,
só não funciona.

> Esses valores **não** foram escritos de memória. Vieram da documentação
> oficial do GitHub Pages, consultada em **19/08/2026**:
> <https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site>
>
> Confira lá antes de digitar. Endereço de IP de serviço muda com o tempo, e
> quatro números errados derrubam o site sem dar nenhum aviso.

O `CNAME` do `www` faz o GitHub redirecionar
`www.carlospimentelautomacao.com.br` para o domínio sem `www`, que é o
endereço oficial da página.

**Por que quatro endereços e não um:** são quatro servidores diferentes
atendendo o mesmo site. Se um cair, o navegador tenta o seguinte. Cadastrar só
um funciona no teste de hoje e vira um site fora do ar num dia em que você nem
estará olhando.

**Por que `A` na raiz e `CNAME` só no `www`:** regra do DNS, não do GitHub. O
domínio raiz não aceita `CNAME`, porque um `CNAME` diz "para este nome, ignore
tudo e vá para lá" — e apagaria junto os outros registros obrigatórios da
raiz, **inclusive o `MX` do e-mail**. Subdomínio como `www` aceita, porque ali
não há mais nada. Guarde isso: é exatamente a razão de o site e o e-mail
poderem conviver.

### 7.3 Os registros do e-mail — Zoho Mail

São quatro coisas, nesta ordem: **verificar o domínio**, **`MX`**, **`SPF`** e
**`DKIM`**.

#### a) Verificação do domínio — um `TXT`

```
tipo:  TXT
nome:  vazio (ou @)
valor: zoho-verification=zb********.zmverify.zoho.***
```

**Os asteriscos são o código que só o seu painel mostra.** Copie da tela do
Zoho, não daqui. O Zoho também oferece verificar por `CNAME` ou por arquivo
HTML — **não use o arquivo HTML**: ele teria que ser publicado dentro deste
repositório, que é público, e ainda depende do site já estar no ar, o que
inverte a ordem das coisas.

#### b) `MX` — para onde vai o e-mail que chega

Os valores padrão documentados pelo Zoho:

```
tipo: MX   nome: vazio (ou @)   valor: mx.zoho.com    prioridade: 10
tipo: MX   nome: vazio (ou @)   valor: mx2.zoho.com   prioridade: 20
tipo: MX   nome: vazio (ou @)   valor: mx3.zoho.com   prioridade: 50
```

> **Confirme na sua tela antes de digitar.** O Zoho avisa que *"dependendo do
> data center, os valores do registro MX do seu domínio serão diferentes"*, e
> que *"os registros MX corretos para o seu domínio estarão disponíveis na
> seção Tools & Settings no Admin Console"*. Você vai criar a conta a partir do
> Brasil e eu **não sei** em qual data center ela vai cair. Me mostre a tela.

**A prioridade é a ordem de tentativa: menor número, primeira escolha.** Se o
`mx.zoho.com` não responder, quem envia tenta o `20`, depois o `50`. Não é
"importância", é fila.

#### c) `SPF` — quem tem permissão de enviar em nome do domínio

```
tipo:  TXT
nome:  vazio (ou @)
valor: v=spf1 include:zoho.com -all
```

O Zoho documenta esse valor e também a variante `v=spf1 include:one.zoho.com
-all`. **Use a que o seu Admin Console mostrar.**

> **Regra que vale para o resto da sua vida de dev: só pode existir UM registro
> SPF por domínio.** O Zoho é explícito — *"ter vários registros SPF interrompe
> a verificação SPF"*, e o resultado é o seu e-mail cair no spam. No dia em que
> outro serviço também precisar enviar por este domínio (um sistema de
> cobrança, um formulário), **você não cria um segundo SPF: você acrescenta o
> `include` dele dentro do que já existe.** É o erro mais comum de quem está
> começando, e ele não dá mensagem de erro — só faz o e-mail sumir.

#### d) `DKIM` — a assinatura que prova que o e-mail é seu

```
tipo:  TXT
nome:  <seletor>._domainkey      (ex.: zoho._domainkey)
valor: a chave pública, gerada no painel
```

**O seletor você escolhe** (o exemplo do próprio Zoho é `zoho`) e **a chave é
gerada pelo Admin Console** — ela só existe depois que você cria o seletor lá
dentro. O Zoho diz: *"o seletor será adicionado e um registro TXT será gerado
e exibido no seletor adicionado. Você pode copiar o texto no campo valor TXT"*.

Atenção a uma pegadinha de painel: alguns provedores já acrescentam o nome do
domínio sozinhos, e aí você digita só `zoho._domainkey` em vez do nome
completo. **Se o registro.br fizer isso, me mostre** — digitar o nome completo
onde o painel já completa gera `zoho._domainkey.carlospimentelautomacao.com.br.carlospimentelautomacao.com.br`,
que não resolve e não avisa.

> Fontes, todas consultadas em **19/08/2026**:
> [entrega de e-mail e `MX`](https://www.zoho.com/mail/help/adminconsole/configure-email-delivery.html) ·
> [verificação de domínio](https://www.zoho.com/mail/help/adminconsole/domain-verification.html) ·
> [SPF](https://www.zoho.com/mail/help/adminconsole/spf-configuration.html) ·
> [DKIM](https://www.zoho.com/mail/help/adminconsole/dkim-configuration.html)

### 7.4 Por que o site e o e-mail não brigam

Esta é a pergunta que sustentou a decisão de deixar o DNS no registro.br, e a
resposta é simples quando você vê o mecanismo.

**Um registro de DNS responde a uma pergunta específica, não "sobre o
domínio".** Cada tipo responde uma coisa diferente:

| Tipo | Pergunta que ele responde | Quem usa |
|---|---|---|
| `A` / `AAAA` | "qual o endereço do servidor deste site?" | navegador |
| `MX` | "para qual servidor eu entrego o e-mail deste domínio?" | servidor de e-mail de quem te escreve |
| `TXT` | "que informações em texto este domínio declara?" | verificação, SPF, DKIM |
| `CNAME` | "este nome é apelido de qual outro nome?" | subdomínio |

Um navegador **nunca** pergunta pelo `MX`. Um servidor de e-mail **nunca**
pergunta pelo `A`. Eles convivem na mesma zona porque nem se olham.

**A única coisa que quebraria isso é um `CNAME` na raiz** — e é justamente o
que o GitHub Pages não pede (por isso os quatro `A`). Se um dia você apontar a
raiz de um domínio para algum serviço via `CNAME`, **o e-mail daquele domínio
para de funcionar na hora**, e ninguém te avisa. Guarde essa.

O único conflito real neste conjunto é **SPF com SPF** — dois registros SPF na
mesma zona. Ver o aviso na seção 7.3c.

### 7.5 O que é `MX`, e por que isto não é "trocar de servidor"

**`MX` quer dizer *Mail eXchanger*.** Ele não guarda e-mail nenhum: ele é uma
placa de sinalização. Quando alguém manda mensagem para
`contato@carlospimentelautomacao.com.br`, o servidor de e-mail de quem enviou
pergunta ao DNS *"quem recebe e-mail deste domínio?"*, lê o `MX`, e entrega no
endereço que ele apontar. Trocar o `MX` é trocar a placa — o e-mail passa a
ser entregue em outro lugar, e nada mais no domínio muda.

**E aqui vem a distinção que confunde todo mundo no começo:**

|  | Acrescentar registro | Trocar nameserver |
|---|---|---|
| O que você muda | **uma linha** dentro da zona | **quem responde pela zona inteira** |
| Escopo do estrago se errar | aquele serviço só | site, e-mail e tudo mais, de uma vez |
| Onde a zona passa a viver | continua no registro.br | passa para o outro provedor |
| Voltar atrás | apagar a linha | reapontar e esperar propagar de novo |

Nameserver é o servidor que **responde** por todos os registros do domínio.
Trocar o nameserver é dizer "não pergunte mais ao registro.br, pergunte àquele
outro" — e aí **todos** os registros precisam existir do outro lado, inclusive
os que você esqueceu que existiam.

Foi por isso que aqui a escolha foi **acrescentar registros** e manter o
nameserver do registro.br. O custo de errar cai de "o domínio inteiro" para
"uma linha".

### 7.6 Ordem de execução

**Pode ser feito em paralelo** (não dependem um do outro):

- criar a conta no GitHub, subir o repositório e ligar o Pages (seção 6);
- criar a conta no Zoho e adicionar o domínio, até ele te dar o código `zb...`.

**Depois, no painel do registro.br, cadastre tudo de uma sentada só:**

1. os quatro `A` e os quatro `AAAA` na raiz — site;
2. o `CNAME` do `www` — site;
3. o `TXT` de verificação do Zoho — e-mail;
4. os três `MX` — e-mail;
5. o `TXT` do SPF — e-mail.

Cadastrar tudo junto é de propósito: **cada visita ao painel reinicia a espera
de propagação.** Fazer em duas idas custa dois dias em vez de um.

**Só depois que propagar:**

6. no Zoho, clicar em verificar o domínio, e então **criar a caixa
   `contato@`** — só dá para criar usuário depois que o domínio está
   verificado;
7. no Zoho, gerar o seletor de DKIM e voltar ao registro.br para cadastrar
   **um** `TXT` a mais (seção 7.3d);
8. no GitHub, marcar **Enforce HTTPS** (seção 6.8).

O DKIM fica por último de propósito: ele é o único registro que **não existe**
antes de o domínio estar verificado.

### 7.7 Quanto tempo demora — e de onde vêm esses prazos

| O quê | Prazo declarado | Fonte |
|---|---|---|
| Propagação de DNS em geral | *"até 24 horas"* | GitHub |
| `Enforce HTTPS` ficar disponível | *"até 24 horas"* depois do DNS certo | GitHub |
| Mudança de DNS surtir efeito | *"12 a 24 horas, conforme o TTL"* | Zoho |
| Começar a receber e-mail depois do `MX` verificado | *"cerca de uma ou duas horas"* | Zoho |
| Propagação de SPF e DKIM | *"4 a 48 horas"* | Zoho |

Nenhum desses números saiu da minha cabeça. GitHub:
<https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site>.
Zoho:
<https://www.zoho.com/mail/help/adminconsole/configure-email-delivery.html>.
Ambos consultados em 19/08/2026.

**O que governa de verdade é o `TTL`** — o tempo que cada servidor da internet
guarda a resposta antiga antes de perguntar de novo. Se o painel deixar você
escolher, use o menor valor disponível **enquanto estiver configurando**, e
suba depois. TTL baixo custa mais consultas; TTL alto custa mais espera quando
algo dá errado.

**Não fique mexendo nos registros nesse período.** Cada alteração reinicia a
contagem, e você perde a única forma de saber se o que fez antes funcionou.

### 7.8 Como conferir que deu certo

Critério objetivo para cada um. Se o critério não bateu, **ainda não terminou**
— não é para "achar que já vai".

**Site:**

```
nslookup carlospimentelautomacao.com.br
```

✅ Aparecem os quatro endereços `185.199.*`. Depois disso, o site abre no
navegador em `https://` sem aviso de certificado, e o cadeado fecha.

**E-mail — os quatro, na ordem:**

```
nslookup -type=MX carlospimentelautomacao.com.br
nslookup -type=TXT carlospimentelautomacao.com.br
```

1. **Verificação:** no Admin Console do Zoho, o domínio aparece como
   **verificado**. É o próprio painel que diz — não deduza pelo `nslookup`.
2. **`MX`:** o comando acima devolve `mx.zoho.com`, `mx2` e `mx3` com as
   prioridades certas. **E o teste que vale de verdade: mande um e-mail de
   outra conta para `contato@carlospimentelautomacao.com.br` e veja chegar no
   webmail do Zoho.** DNS certo com caixa não criada não recebe nada.
3. **SPF:** o `nslookup -type=TXT` mostra **uma** linha `v=spf1 ...` — se
   mostrar duas, apague uma antes de seguir.
4. **DKIM:** o Admin Console do Zoho tem a própria verificação do seletor.
   Use a dele.

**O teste final, que junta tudo:** mande o link do site para você mesmo no
WhatsApp (seção 8) e mande um e-mail para o `contato@`. Se o cartão montar e o
e-mail chegar, os dois lados estão de pé.

### 7.9 O que eu não sei sobre o painel do registro.br

**Não conheço a tela atual do registro.br** e não vou inventar nome de botão
nem de campo. Os *valores* e os *tipos* de registro acima estão confirmados na
documentação oficial dos dois serviços; o *caminho até o formulário* não.

Três coisas que só a sua tela responde, e que eu preciso ver:

- onde o registro.br põe o campo de **prioridade** do `MX`;
- se ele **completa o nome do domínio sozinho** nos campos de nome (muda como
  se digita o DKIM — ver 7.3d);
- o **código `zb...`** do Zoho e os **`MX` do seu data center**.

Me mande print quando chegar lá.

> **Enquanto não propaga é normal** ver o site abrindo para você e não para
> outra pessoa, erro de certificado, a página padrão do GitHub, ou e-mail
> voltando. Nada disso é sinal de que você errou — só de que ainda não chegou.

---

## 8. Preview do link no WhatsApp

Quando você manda `carlospimentelautomacao.com.br` para alguém, o WhatsApp
deve mostrar um cartão com o logotipo, o título e a descrição. Isso vem das
tags `og:` no `<head>` do `index.html`.

Se aparecer link cru, é porque uma destas coisas falhou:

1. **A imagem precisa de endereço absoluto.** `og:image` tem que começar com
   `https://carlospimentelautomacao.com.br/...`, nunca `imagens/...`.
2. **O site precisa estar no ar com HTTPS válido.** Antes disso o cartão não
   monta.
3. **Cache.** O WhatsApp guarda o cartão de cada link por um tempo. Se você
   trocar a imagem depois de já ter mandado o link para alguém, o cartão
   antigo continua aparecendo. O contorno é mandar o link com algo no fim
   (`.../?v=2`), que o WhatsApp trata como endereço novo.

**Teste antes de mandar para qualquer pessoa:** mande o link para você mesmo,
na conversa "Mensagens com você mesmo" do próprio WhatsApp.

---

## 9. Como as imagens foram feitas

Os originais da marca, em `00-marca/`, têm moldura transparente em volta e
pesam megabytes — não servem para web como estão.

| Arquivo | Receita |
|---|---|
| `logo.png` e `logo-negativo.png` | Cortada a moldura transparente do original: de `1080x472` para `512x143`. Nada mais foi alterado |
| `carlos-pimentel.jpg` | Da foto de perfil `2048x2048`, recortado o quadrado de `1560x1560` a partir de `x=244, y=150` (fecha em cabeça e ombros), reduzido para `900x900`, JPEG qualidade 84. De **4,9 MB** para **~73 KB** |
| `favicon.png` | `512x512`. Fundo sólido `#0055FF`, e a marca (só o símbolo, versão branca) centralizada ocupando 66% do lado |
| `icone-apple.png` | O mesmo favicon reduzido para `180x180` |
| `og-imagem.jpg` | **Peça montada, não existe original.** `1200x630`, fundo `#282828`. Logotipo branco centralizado com 46% da largura, centro vertical em 42% da altura. Abaixo, `carlospimentelautomacao.com.br` em Segoe UI 25px, branco a 78% de opacidade, centro vertical em 60%. Faixa `#0055FF` de 14px colada na base. JPEG qualidade 88 |

> A linha do `og-imagem.jpg` está detalhada de propósito: é a única imagem que
> não dá para reconstruir a partir dos arquivos da marca, e é a mais vista de
> todas — é ela que aparece no WhatsApp de quem recebe o link. Se precisar
> refazer, a receita acima é suficiente.
>
> **Um cuidado na receita: Segoe UI é fonte do Windows.** Refazendo em Mac ou
> Linux ela não existe, e o programa troca por outra sem avisar — o texto sai
> com largura e peso diferentes, e pode até estourar a largura do cartão. Se
> for refazer fora do Windows, use uma sem serifa de largura parecida (Inter,
> Roboto, Helvetica) e **confira o resultado com o olho** antes de publicar,
> em vez de confiar no número 25px.

**As duas cores da marca são `#0055FF` e `#282828`.** Elas não foram escolhidas
no olho: foram medidas dos pixels do próprio arquivo do logotipo.

---

## 10. O que estudar a partir deste projeto

Quatro assuntos, na ordem em que vão te render mais. Não são links de tutorial
— são conceitos que você vai reencontrar em todo projeto de front daqui para
frente.

1. **Cascata, herança e variáveis CSS.** Por que `--cor-foco` definida no
   `:root` muda sozinha dentro do bloco escuro, e por que isso é melhor do que
   escrever a cor do foco em cinco lugares. É o mesmo raciocínio de escopo que
   você já usa em código — só que aplicado a estilo. Domine isto e metade da
   bagunça de CSS que você vai ver por aí deixa de acontecer.

2. **Layout com Grid e o método mobile-first.** Repare que o `estilo.css` tem
   **uma única** `@media`, e que ela só acrescenta. O caminho é sempre escrever
   primeiro o caso estreito e depois soltar. O contrário — desenhar no monitor
   e ir espremendo — é o que gera vinte regras de exceção.

3. **Contraste e navegação por teclado.** Acessibilidade não é lista de boas
   intenções, é conta: a razão de contraste entre duas cores tem fórmula, e o
   azul da marca **reprova** sobre o grafite (2,6:1) enquanto passa sobre o
   branco (5,6:1). Foi essa conta que criou a variável `--azul-claro`.
   Aprenda a fazer a conta e você para de discutir cor no achismo. Junto disso:
   navegue este site inteiro só de `Tab`, e entenda por que `:focus-visible`
   não é o mesmo que `:focus`.

4. **Como DNS e HTTPS realmente funcionam.** Registro `A` contra `CNAME`, por
   que a raiz do domínio não aceita `CNAME`, o que é `TTL`, e por que o
   certificado só é emitido depois que o DNS aponta. Você vai configurar
   domínio de cliente muitas vezes, e é o tipo de coisa em que errar é
   silencioso: parece que funcionou, e quebra três dias depois para uma
   pessoa só.
