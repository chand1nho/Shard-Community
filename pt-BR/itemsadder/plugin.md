# Plugin Shard: idiomas e aviso de versão nova

[← Voltar ao índice](README.md)

O plugin `shard-paper.jar` fala no chat no idioma do jogo de quem recebe: inglês, português ou
espanhol. Ele também avisa os OPs quando sai uma versão nova na página
[Releases](https://github.com/SanCheipers/Shard-Wiki-Geyser-Conversor-/releases).

## Onde ficam os arquivos

| Arquivo | Para que serve |
|---|---|
| `plugins/Shard/config.yml` | Idioma padrão e configuração do aviso de versão |
| `plugins/Shard/language/en_US.yml` | Mensagens em inglês |
| `plugins/Shard/language/pt_BR.yml` | Mensagens em português |
| `plugins/Shard/language/es_ES.yml` | Mensagens em espanhol |

Os arquivos são criados na primeira vez que o servidor liga com o plugin.

```yaml
# config.yml
default-language: en_US        # console e jogadores com outro idioma
update-checker:
  enabled: true                # false desliga o aviso
  repository: SanCheipers/Shard-Wiki-Geyser-Conversor-
  interval-hours: 6
```

## Como editar ou traduzir uma mensagem

1. Abra o arquivo do idioma em `plugins/Shard/language/`.
2. Mude o texto entre aspas. As cores e o negrito usam o formato
   [MiniMessage](https://docs.advntr.dev/minimessage/format.html): `<green>`, `<bold>`, `<u>`...
3. **Mantenha as palavras entre sinais que o plugin preenche**, como `<file>`, `<size>`,
   `<current>`, `<latest>` e `<download>`.
4. Reinicie o servidor (não use `/reload`).

Para voltar aos textos originais, apague o arquivo e reinicie. O plugin cria de novo.

## O aviso de versão nova não aparece

- **Por quê:**
  - a versão instalada já é a mais nova;
  - o jogador não é OP e não tem a permissão `shard.update.notify`;
  - `update-checker.enabled` está `false`, ou o `repository` foi mudado (o console avisa
    `update-checker.repository must be owner/name`);
  - o servidor não acessa a internet, ou o GitHub limitou as consultas (o console mostra
    `update check got HTTP 403` ou `update check failed`).
- **Como resolver:** compare `/version Shard` com o último release, confira a permissão do jogador
  e o `config.yml`. O plugin tenta de novo sozinho a cada 6 horas.

## As mensagens saem em inglês mesmo com o jogo em português

- **Por quê:** o idioma vem do jogo do jogador. Só português, espanhol e inglês têm arquivo. Qualquer
  outro idioma, e o console, usam o `default-language` do `config.yml`, que vem como `en_US`. Logo ao
  entrar, o jogo pode ainda não ter mandado o idioma ao servidor.
- **Como resolver:** confira o idioma em Opções → Idioma. Para mudar o padrão, ponha
  `default-language: pt_BR` no `config.yml` e reinicie.

## Uma mensagem aparece com o nome da chave (ex.: `export.done`)

- **Por quê:** a chave não existe no arquivo do idioma nem no jar. Isso acontece com um jar antigo
  ou um arquivo com a indentação quebrada.
- **Como resolver:** atualize o `shard-paper.jar`. Se o console mostrar erro de YAML ao ligar,
  apague o arquivo de idioma e reinicie para recriar.

## A mensagem aparece com `<file>` ou `<green>` escritos no chat

- **Por quê:** uma tag ficou sem fechar ou com o nome errado no arquivo editado.
- **Como resolver:** compare com o arquivo original (apague e reinicie para ver o padrão) e corrija
  a tag.
