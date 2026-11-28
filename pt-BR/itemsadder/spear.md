# Lança (spear) com modelo

[← Voltar ao índice](README.md)

No Minecraft 26.x existem as lanças (`WOODEN_SPEAR` … `NETHERITE_SPEAR`). No ItemsAdder um item com
`material: NETHERITE_SPEAR` (ou outra lança) usa essa base. Para o tridente arremessável, veja
[trident.md](trident.md).

## A lança aparece sem o meu modelo (textura vanilla)

**Por quê:** o ItemsAdder põe o modelo da lança na lista de outro item. O número que o item usa de
verdade só fica em `plugins/ItemsAdder/storage/items_ids_cache.yml`, e sem esse arquivo o Shard
não sabe qual é.

**Como resolver:**
1. No site, envie também a pasta `plugins/ItemsAdder/storage/` (ou só o arquivo
   `items_ids_cache.yml`), junto com o `generated.zip` e a pasta `contents/`.
2. Na aba **Avisos**, a lança deve aparecer com `ITEM_BASE_RETARGETED`. Sem esse aviso, o arquivo
   não foi enviado ou não tem o item: rode `/iazip` e envie o arquivo de novo.
3. Troque o pack e os `custom_mappings/` e reinicie.

## No Java a lança continua vanilla

**Por quê:** é o mesmo problema acima, só que no pack Java. O ItemsAdder não gera o arquivo que diz
ao cliente Java que aquele número usa o seu modelo. Aviso `JAVA_FIX_ITEM_DEFINITION`.

**Como resolver:**
1. Instale a pasta [`java_fix/`](getting-started.md#correção-do-pack-java-pasta-java_fix) do resultado.
2. Rode **`/iazip`**.
3. Entre de novo pelo Java e aceite o pack novo.

Se aparecer `JAVA_FIX_SKIPPED`, o seu ItemsAdder já gera esse arquivo sozinho e não há nada a
instalar.

## No Java a lança tem modelo no inventário e no chão, mas fica vanilla na mão

**Por quê:** o item está no formato antigo do ItemsAdder (`resource:` com `generate: false` e
`model_path`). Nesse formato o IA usa o seu modelo só no inventário, no chão e na moldura. Na mão
ele põe a lança vanilla. Aviso `JAVA_IA_LEGACY_CONFIG`.

**Como resolver:**
1. Mude o item na config do ItemsAdder (`contents/<seu pack>/configs/...yml`). Troque o bloco
   `resource:` por `material` e `graphics`, com o seu `model_path`:

   Antes:
   ```yaml
   items:
     minha_lanca:
       resource:
         material: NETHERITE_SPEAR
         generate: false
         model_path: item/minha_lanca
   ```

   Depois:
   ```yaml
   items:
     minha_lanca:
       material: NETHERITE_SPEAR
       graphics:
         models:
           normal: item/minha_lanca
   ```

   Guarde uma cópia do arquivo original.
2. Rode **`/iazip`**, converta de novo no site e troque os arquivos (incluindo o `java_fix/`).
3. Reinicie o servidor, entre pelo Java e aceite o pack novo.

## A lança não faz a animação no Bedrock

**Por quê:** as poses de lança do Bedrock (segurar e atacar) dependem de uma marcação que o Shard
põe no mapping de todo item com base `*_SPEAR`.

**Como resolver:** converta de novo no site e troque os `custom_mappings/`. Esse caso ainda não foi
confirmado no jogo; se a lança continuar parada, mande um print e o `report.json`.
