---
title: "Antes de virar o ano, faça um backup"
date: "2026-12-23T08:00:00-03:00"
description: "Uma faxina de fim de ano com tar, sha256sum, GPG e um pequeno script em Bash para guardar o que importa e conferir se dá para recuperar."
categories:
  - linux
  - segurança
tags:
  - linux
  - bash
  - terminal
  - backup
  - GPG
  - hash
draft: false
---

Dezembro tem um costume curioso: a gente arruma gavetas.

Joga fora papel velho, separa roupa, promete que no ano que vem tudo vai ser mais organizado. E o computador fica ali, com a pasta de downloads cheia, três versões do mesmo trabalho e um arquivo chamado `final-agora-vai.odt`.

No meio dessa bagunça existe coisa que não dá para refazer: fotos, anotações, projetos e configurações ajustadas durante meses. Antes de prometer qualquer coisa para o próximo ano, vale garantir que este não se perca.

## O que vale a pena guardar

Antes de começar, é bom lembrar que nem tudo precisa entrar no backup. Programas podem ser instalados novamente, e o que foi baixado da internet muitas vezes pode ser obtido outra vez.

Uma pergunta simples ajuda a decidir: **se este arquivo sumir hoje, eu consigo recuperá-lo de outro lugar?** Se a resposta for não, ele merece um lugar no backup. Alguns exemplos:

- documentos, trabalhos e anotações;
- fotos e gravações;
- projetos, principalmente o que ainda não foi enviado para um repositório remoto;
- arquivos de configuração, como o `.bashrc` que a gente foi [personalizando]({{< relref "2026-09-06-personalizando-o-bash.md" >}}).

Nos exemplos abaixo, vou guardar `Documentos`, `Projetos` e `.bashrc`. Troque pelos nomes que existem na sua pasta pessoal.

## Juntando tudo com `tar`

Com os arquivos escolhidos, o próximo passo é reuni-los em um único pacote. É justamente o que o `tar` faz: junta vários arquivos e, com a opção `z`, também comprime o resultado.

```bash
tar -czvf backup-2026.tar.gz -C "$HOME" Documentos Projetos .bashrc
```

Cada letra tem um papel: `c` cria, `z` comprime com gzip, `v` mostra os arquivos e `f` indica o nome do arquivo gerado. O `-C "$HOME"` faz o `tar` entrar na pasta pessoal antes de começar, sem guardar o caminho completo.

Depois de criar o pacote, vale dar uma olhada no que foi incluído, sem precisar extrair os arquivos:

```bash
tar -tzf backup-2026.tar.gz
```

## Conferindo com `sha256sum`

Ter todos os arquivos reunidos é um bom começo, mas ainda falta conferir se o pacote continua íntegro depois de ser copiado. Afinal, um arquivo pode ser copiado pela metade ou se corromper em um pendrive cansado.

É aqui que entra o [hash]({{< relref "2026-09-18-hash-nao-e-criptografia.md" >}}), que funciona como uma espécie de impressão digital do arquivo:

```bash
sha256sum backup-2026.tar.gz > backup-2026.tar.gz.sha256
```

Depois de copiar os dois arquivos para outro lugar, entre nessa pasta e confira:

```bash
sha256sum -c backup-2026.tar.gz.sha256
```

Se aparecer `OK` (ou `SUCESSO`, dependendo do idioma do sistema), a cópia chegou igual. Isso detecta corrupção, mas não protege contra alguém mal-intencionado, que poderia trocar o arquivo e o hash juntos.

## Protegendo com GPG

A integridade está conferida. Mas existe outra preocupação: quem encontrar esse backup consegue abrir seu conteúdo?

Um pendrive cabe no bolso, e por isso mesmo some com facilidade. Se o backup tiver algo pessoal, ele precisa ser criptografado:

```bash
gpg --symmetric --cipher-algo AES256 backup-2026.tar.gz
```

O GPG pede uma senha e cria o arquivo `backup-2026.tar.gz.gpg`. É esse que deve ir para o pendrive ou para a nuvem. O original sem criptografia continua no disco, então apague-o quando não precisar mais.

Aqui usamos uma senha só (criptografia simétrica). No artigo sobre [GPG]({{< relref "2024-12-05-criptografia-gpg.md" >}}) aparece o outro caminho, com chave pública e privada.

Um aviso importante: **se a senha for esquecida, o backup está perdido.** Guarde-a em um gerenciador de senhas, fora do computador que está sendo copiado.

## Um script para não depender da memória

Até aqui, cada etapa foi feita separadamente. Funciona, mas repetir tudo manualmente pode acabar ficando para depois — justamente quando a correria do fim de ano já tomou conta.

Para evitar isso, podemos reunir as etapas em um pequeno script Bash. Assim, o processo fica mais fácil de repetir. Salve como `backup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077   # só o dono pode ler os arquivos criados

# Ajuste para as suas pastas (caminhos relativos à pasta pessoal)
ORIGEM=("Documentos" "Projetos" ".bashrc")

DESTINO="${1:?Uso: ./backup.sh /caminho/do/destino}"
NOME="backup-$(date +%F_%H%M).tar.gz.gpg"

export GPG_TTY="$(tty)"

# O tar entrega os dados direto ao GPG: nada fica sem criptografia no destino
tar -C "$HOME" -czf - "${ORIGEM[@]}" |
  gpg --symmetric --cipher-algo AES256 --output "$DESTINO/$NOME"

(cd "$DESTINO" && sha256sum "$NOME" > "$NOME.sha256")

echo "Backup criado em $DESTINO/$NOME"
```

Para usar, dê permissão de execução e informe o destino:

```bash
chmod +x backup.sh
./backup.sh /media/$USER/meu-pendrive
```

Como o script pede a senha, ele foi feito para ser rodado por você, e não sozinho de madrugada. Escrever a senha dentro do arquivo resolveria a automação e criaria um problema bem maior. Um lembrete mensal no calendário já ajuda.

## O teste que quase ninguém faz: restaurar

O backup foi criado, conferido e protegido. Mas será que funciona mesmo? Existe uma etapa que muita gente deixa de lado: testar a restauração.

Um backup que nunca foi restaurado é só uma esperança com nome de arquivo.

Crie uma pasta de teste e recupere o conteúdo nela, sem tocar nos originais. Troque `ARQUIVO` pelo nome gerado:

```bash
mkdir -p ~/teste-restauracao
gpg --decrypt ARQUIVO.tar.gz.gpg | tar -xzf - -C ~/teste-restauracao
```

Abra alguns arquivos. Se quiser comparar uma pasta inteira:

```bash
diff -r ~/Documentos ~/teste-restauracao/Documentos
```

Sem saída, sem diferenças (a não ser que algo tenha mudado depois do backup). No fim, apague a pasta de teste, porque ela está sem criptografia.

## Uma cópia só não basta

Depois de fazer tudo isso, ainda vale pensar em onde guardar o backup. Afinal, não adianta proteger os arquivos e deixar a única cópia junto do computador.

Existe uma regra simples, conhecida como **3-2-1**:

- **3** cópias dos dados (o original e mais duas);
- em **2** tipos de mídia diferentes;
- sendo **1** fora de casa.

Um backup guardado na mesma mochila do notebook desaparece junto com ele.

## Para começar o ano

Não precisa organizar a vida digital inteira até o dia 31. Escolha uma pasta, faça uma cópia, restaure um arquivo. Já é mais do que uma promessa.

As gavetas podem esperar até janeiro. As fotos, talvez não.
