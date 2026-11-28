# Tridente / lança arremessável com modelo

[← Voltar ao índice](README.md)

No ItemsAdder, um item com `material: TRIDENT` vira uma lança arremessável. O Shard converte o
modelo na mão, o modelo voando e a pose de carregar o arremesso. Para as lanças de corpo a corpo
(`*_SPEAR`), veja [spear.md](spear.md).

Antes de tudo, confira se você enviou para o site o `generated.zip` **e** a pasta `contents/`
(veja [getting-started.md](getting-started.md#o-que-enviar-para-o-site)).

## No Bedrock

### O modelo some e aparece o tridente vanilla

**Por quê:** o arquivo de mappings ou o pack não é o da última conversão, ou o servidor não foi
reiniciado.

**Como resolver:** rode `/iazip`, converta de novo no site, troque o pack e os
`custom_mappings/` e reinicie o servidor.

### A lança fica invisível quando arremesso

O tridente acerta e dá dano, mas não se vê nada voando.

**Por quê:** o ItemsAdder controla o tridente arremessado por pacotes, e o Geyser nem fica sabendo
que ele existe. Quem desenha o modelo voando para o Bedrock são o plugin e a extensão Shard.

**Como resolver:**
1. Instale o **plugin Shard** (Paper) e a **extensão Shard** (Geyser). As duas são necessárias.
2. Coloque o `bundle.json` do resultado em `plugins/Geyser-Spigot/extensions/shard/`.
3. Confira na aba **Avisos** do site que o item tem `PROJECTILE_CONVERTED`.
4. Reinicie o servidor.
5. Se ainda não aparecer, ligue o [log de debug](getting-started.md#ligar-o-log-de-debug) e arremesse. Deve
   aparecer `trident ... carrier ... -> projectile:...`. Sem essa linha, o `bundle.json` instalado é de
   uma conversão antiga: converta de novo e troque os arquivos.

### A lança não levanta ao carregar o arremesso

**Por quê:** a pose de carregar é criada na conversão. Se o item tem um modelo de mira
(`<modelo>_throwing`) que não existe no pack, aparece o aviso `ITEM_STATE_SKIPPED` e o Shard usa o
modelo normal levantado.

**Como resolver:** se quer um modelo de mira próprio, crie o arquivo que falta (ex.:
`staff_2_throwing.json`) no ItemsAdder, rode `/iazip` e converta de novo. Se não quiser, não precisa
fazer nada.

### Só levanta em primeira pessoa (em terceira pessoa os outros não veem)

**Por quê:** é um bug do Geyser 2.12 com tridentes custom. A correção está no
[PR GeyserMC/Geyser#6759](https://github.com/GeyserMC/Geyser/pull/6759), que ainda não foi lançado.

**Como resolver:** não há nada para configurar. Quando sair uma versão do Geyser com a correção,
atualize o Geyser e vai funcionar sem converter de novo.

## No Java

Os problemas abaixo só aparecem para jogadores **Java**: o ItemsAdder gera arquivos errados para o
tridente custom. O Shard manda a correção na pasta `java_fix/` do resultado.

### No Java o tridente fica baixo, enterrado no chão ou com cubo roxo

Na mão ele fica baixo na tela, em 3ª pessoa fica enterrado no chão e, ao carregar, aparece um cubo
roxo. No Bedrock o mesmo item fica certo. Aviso `JAVA_IA_LEGACY_CONFIG`.

**Por quê:** o item está no formato antigo do ItemsAdder (`resource:` com `generate: false` e
`model_path`). Nesse formato o IA vira o modelo de cabeça para baixo e aponta a pose de carregar para
um modelo que não existe (o cubo roxo).

**Como resolver:**
1. Mude o item na config do ItemsAdder (`contents/<seu pack>/configs/...yml`). Troque o bloco
   `resource:` por `material` e `graphics`, usando o seu `model_path` no lugar de `item/staff_2`:

   Antes:
   ```yaml
   items:
     staff_2:
       display_name: Cajado
       resource:
         material: TRIDENT
         generate: false
         model_path: item/staff_2
   ```

   Depois:
   ```yaml
   items:
     staff_2:
       display_name: Cajado
       material: TRIDENT
       graphics:
         icon: shard_fix/item/staff_2_icon
         models:
           normal: shard_fix/item/staff_2
           throwing: shard_fix/item/staff_2_throwing
   ```

   Guarde uma cópia do arquivo original. Os modelos `shard_fix/...` vêm na pasta `java_fix/` do
   Shard.
2. Rode `/iazip`, envie o `generated.zip` novo e a pasta `contents/` ao site e converta.
3. Instale a pasta [`java_fix/`](getting-started.md#correção-do-pack-java-pasta-java_fix) do resultado,
   incluindo a linha `Shard/java_pack` no `config.yml` do ItemsAdder.
4. Reinicie o servidor e rode **`/iazip`** de novo.
5. Entre pelo Java, aceite o pack novo e teste em 1ª e 3ª pessoa.

Se o item já estava no formato `graphics` e fica ao contrário na mão ou roxo/preto no inventário,
o `icon` está apontando para um modelo. Use exatamente o formato do "Depois" acima.

### No Java o tridente continua 2D no chão e no inventário

**Por quê:** o ícone 3D do tridente vai na parte de `java_fix/` que fica fora de `assets/`. O
ItemsAdder só junta essa parte quando a pasta `Shard/java_pack` está na lista
`merge_other_plugins_resourcepacks_folders` do `config.yml` dele.

**Como resolver:**
1. Siga a [instalação do `java_fix/`](getting-started.md#correção-do-pack-java-pasta-java_fix), passos 2 e 3.
2. Reinicie o servidor (ou `/iareload`) e rode **`/iazip`**.
3. Para conferir, abra `plugins/ItemsAdder/output/generated.zip` e veja se:
   - existe a pasta `shard_overlay_1_21_4_plus/`;
   - o `pack.mcmeta` do zip tem uma entrada com `"directory":"shard_overlay_1_21_4_plus"`.

Se faltar algum dos dois, o ItemsAdder não juntou a pasta. Confira o caminho na lista do
`config.yml` (é relativo a `plugins/`).

### No Java o tridente lançado voa torto, crava ao contrário ou entra no bloco

**Por quê:** a pose do tridente voando vem do modelo de mão que o Shard gera em `java_fix/`. Uma
pasta `java_fix/` de uma conversão antiga traz a pose antiga.

**Como resolver:** converta de novo no site, apague as pastas `shard_java_fix` e
`Shard/java_pack`, copie as novas, rode **`/iazip`** e entre de novo pelo Java. Lance o tridente
custom e um vanilla na mesma direção: os dois devem cravar com a ponta no bloco e o resto para fora.

O Shard acha sozinho qual é a ponta fina do modelo e põe ela na frente. Se o seu modelo tem a
"ponta" na parte grossa (um machado, por exemplo), ele pode cravar ao contrário.
