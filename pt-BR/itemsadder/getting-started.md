# Primeiros passos

[← Voltar ao índice](README.md)

## O que você precisa

- Um servidor **Paper** com **ItemsAdder** e **Geyser-Spigot**.
- Os dois arquivos do Shard, da página
  [Releases](https://github.com/SanCheipers/Shard-Wiki-Geyser-Conversor-/releases):
  - `shard-paper.jar`: o plugin;
  - `shard-geyser-extension.jar`: a extensão do Geyser.

Itens e blocos funcionam só com o pack convertido. **Móveis e tridentes arremessados** precisam do
plugin e da extensão. O `/shard export` precisa só do plugin.

## Instalar o Shard no servidor

1. Desligue o servidor.
2. Coloque `shard-paper.jar` em `plugins/`.
3. Coloque `shard-geyser-extension.jar` em `plugins/Geyser-Spigot/extensions/`.
4. Ligue o servidor. O plugin cria a pasta `plugins/Shard/`.

Troque sempre os dois jars juntos, da mesma versão.

## O que enviar para o site

**Jeito mais fácil: um zip só.** Com o plugin Shard no servidor:

1. Rode `/iazip` e espere o ItemsAdder terminar.
2. Rode `/shard export` (console ou jogador com a permissão `shard.export`, que é de OP por padrão).
3. Pegue `plugins/Shard/export/shard-export.zip` e envie só ele ao site.

O zip leva só o necessário: o `generated.zip`, a pasta `contents/` do ItemsAdder (configs de
itens e resource packs) e o `items_ids_cache.yml`. Ele **não** leva o `config.yml` de nenhum plugin,
dados de jogadores nem o resto da pasta `storage/`.

**Sem o plugin**, adicione os arquivos um por um (arrastando ou pelos botões):

| O quê | Onde fica no servidor | Precisa? |
|---|---|---|
| `generated.zip` | `plugins/ItemsAdder/output/` | Sempre. Rode `/iazip` antes para ele estar atualizado |
| Pasta `contents/` | `plugins/ItemsAdder/contents/` | Recomendado. Sem ela o Shard não sabe o material de cada item, nem quais são móveis |
| `items_ids_cache.yml` (dentro da pasta `storage/`) | `plugins/ItemsAdder/storage/` | Só se tiver lanças (spear). Veja [spear.md](spear.md) |

Depois clique em **Converter** e em **Baixar resultado (.zip)**. A conversão roda no seu
navegador, e nenhum arquivo sai do seu computador.

## Onde colocar cada arquivo do resultado

Abra o `.zip` baixado e copie:

| Arquivo do resultado | Para onde vai |
|---|---|
| `<nome do pack>.zip` | `plugins/Geyser-Spigot/packs/` |
| `custom_mappings/*.json` | `plugins/Geyser-Spigot/custom_mappings/` |
| `bundle.json` e `report.json` | `plugins/Geyser-Spigot/extensions/shard/` |
| Pasta `java_fix/` (só aparece às vezes) | Veja [Correção do pack Java](#correção-do-pack-java-pasta-java_fix) |

Depois **reinicie o servidor**. Um `/reload` não recarrega o Geyser direito.

## Mudei algo e nada mudou no Bedrock

**Por quê:** o Geyser só lê o pack, os mappings e a extensão quando o servidor liga. O cliente
Bedrock também guarda o pack antigo em cache.

**Como resolver:**
1. No ItemsAdder rode `/iazip` para gerar um `generated.zip` novo.
2. Converta de novo no site e troque **todos** os arquivos (pack, `custom_mappings/`,
   `bundle.json`, `report.json`).
3. **Reinicie o servidor.**
4. No Bedrock, saia e entre de novo. Se continuar igual, apague o cache de packs no cliente
   (Configurações → Armazenamento → dados em cache).

## Correção do pack Java (pasta `java_fix/`)

O resultado só traz a pasta `java_fix/` quando o ItemsAdder gera algo errado para o **Java**
(lanças e tridentes com modelo). Sem ela o Bedrock funciona, mas os jogadores Java veem o item
vanilla, de cabeça para baixo ou roxo.

**Como instalar:**
1. Copie o que está em `java_fix/assets/` para
   `plugins/ItemsAdder/contents/shard_java_fix/resourcepack/assets/` (crie as pastas).
2. Se `java_fix/` tiver mais coisas além de `assets/` (por exemplo `pack.mcmeta` e
   `shard_overlay_1_21_4_plus/`), copie essas coisas para `plugins/Shard/java_pack/`.
3. Só no caso do passo 2: no `plugins/ItemsAdder/config.yml`, coloque essa pasta na lista de
   packs que o ItemsAdder junta:

   ```yaml
   resource-pack:
     zip:
       merge_other_plugins_resourcepacks_folders:
       # mantenha o que já estiver na lista e acrescente:
       - Shard/java_pack
   ```

   Reinicie o servidor (ou rode `/iareload`) para o ItemsAdder ler a config nova.
4. Rode **`/iazip`**. Os jogadores Java precisam sair, entrar de novo e aceitar o pack novo.

Sempre que converter de novo, apague as pastas `shard_java_fix` e `Shard/java_pack`, copie as
novas e rode `/iazip`. **Não deixe de copiá-las:** sem elas o próximo `/iazip` gera o pack Java
sem a correção.

## Avisos do relatório

O site mostra os avisos na aba **Avisos**, e o mesmo conteúdo vai no `report.json`. Cada aviso
tem um código. Os que pedem alguma ação:

| Código | O que quer dizer | O que fazer |
|---|---|---|
| `ITEM_MODEL_MISSING` | O modelo ou a textura do item não está no pack | Confira o caminho do modelo na config do IA, rode `/iazip` e converta de novo |
| `ITEM_BASE_UNKNOWN` | O Shard não sabe o material Java do item | Envie também a pasta `contents/` |
| `ITEM_STATE_SKIPPED` | Um estado (puxar, mirar, defender…) aponta para um modelo que não existe ou não é 3D | Crie o modelo que falta ou tire o estado da config |
| `JAVA_FIX_ITEM_DEFINITION` | O resultado tem uma correção para lanças no Java | Instale a pasta [`java_fix/`](#correção-do-pack-java-pasta-java_fix) |
| `JAVA_FIX_TRIDENT_HAND` | O resultado tem uma correção para tridentes no Java | Instale a pasta [`java_fix/`](#correção-do-pack-java-pasta-java_fix) |
| `JAVA_IA_LEGACY_CONFIG` | Tridente ou lança no formato antigo `resource:`, que o IA gera errado para o Java | Mude a config: veja [trident.md](trident.md#no-java-o-tridente-fica-baixo-enterrado-no-chão-ou-com-cubo-roxo) ou [spear.md](spear.md#no-java-a-lança-tem-modelo-no-inventário-e-no-chão-mas-fica-vanilla-na-mão) |
| `PROJECTILE_CONVERTED` | O tridente arremessado vai voar com o modelo do item | Instale o plugin e a extensão Shard |
| `FURNITURE_SOLID_SERVER` | A colisão do móvel é feita pelo servidor | Veja [furniture.md](furniture.md) |
| `FURNITURE_ITEM_MISSING` | O móvel não tem modelo convertido e fica invisível no Bedrock | Veja [furniture.md](furniture.md#o-móvel-não-aparece-no-bedrock) |
| `SOUND_*` | Um som custom não foi convertido | Veja [sounds.md](sounds.md) |

Os que são só informativos (não precisa fazer nada):

| Código | O que quer dizer |
|---|---|
| `ITEM_DISPLAY_CONTEXT_HAND` | O item tem outra aparência no inventário ou no chão; só a da mão foi convertida |
| `ITEM_SPECIAL_FLIP_DROPPED` | O Shard desfez o "flip" que o IA copia do tridente vanilla, para o item não ficar de cabeça para baixo |
| `ITEM_BASE_RETARGETED` | O Shard achou o número certo da lança no `items_ids_cache.yml` |
| `ITEM_DISPLAY_CONTEXT_VANILLA_HAND` | O IA pôs o modelo vanilla na mão; o Shard usou o seu |
| `JAVA_FIX_SKIPPED` | O ItemsAdder já gera o arquivo certo sozinho; não há correção a instalar |

## Ligar o log de debug

Crie um arquivo vazio chamado `debug` (sem extensão) em `plugins/Shard/` e reinicie. O console
passa a mostrar linhas `debug: ...`, por exemplo `trident <id> carrier <id> -> projectile:...` quando
um tridente com modelo é arremessado. Se essa linha não aparecer, o item não foi reconhecido (veja
[trident.md](trident.md#a-lança-fica-invisível-quando-arremesso)). Apague o arquivo para desligar.

## O `/shard export` deu erro

**`generated.zip do ItemsAdder não encontrado`**

- **Por quê:** o ItemsAdder ainda não gerou o pack, ou ele está em outra pasta. O comando procura em
  `plugins/ItemsAdder/output/generated.zip`.
- **Como resolver:** rode `/iazip`, espere a mensagem de pronto do ItemsAdder e rode
  `/shard export` de novo.

**`Unknown command` / comando não existe**

- **Por quê:** o `shard-paper.jar` do servidor é antigo, ou o servidor não reiniciou depois de trocar
  o jar.
- **Como resolver:** atualize o `shard-paper.jar` em `plugins/` e reinicie o servidor (não use
  `/reload`).

**O site diz `Exportação na versão N, mais nova que a suportada`**

- **Por quê:** o plugin é mais novo que o site.
- **Como resolver:** recarregue o site (Ctrl+F5) para pegar a versão nova. Se continuar, envie os
  arquivos um por um, como na tabela de [O que enviar](#o-que-enviar-para-o-site).

## Atualizar o Shard

Quando sai uma versão nova, os OPs recebem um aviso no chat com o link para baixar (veja
[plugin.md](plugin.md)).

1. Baixe os dois jars novos na página
   [Releases](https://github.com/SanCheipers/Shard-Wiki-Geyser-Conversor-/releases).
2. Desligue o servidor e troque `plugins/shard-paper.jar` e
   `plugins/Geyser-Spigot/extensions/shard-geyser-extension.jar`.
3. Se as notas do release pedirem, converta de novo no site e troque os arquivos do resultado.
4. Ligue o servidor. Os seus arquivos em `plugins/Shard/` (idiomas, `config.yml`) continuam.
