# Móveis (furniture do ItemsAdder)

[← Voltar ao índice](README.md)

Os móveis do ItemsAdder (`behaviours: furniture`) aparecem no Bedrock como entidades com o modelo
3D. Para isso você precisa:
- enviar a pasta `contents/` ao site (é dela que o Shard lê quais itens são móveis);
- ter o **plugin Shard** e a **extensão Shard** instalados, com o `bundle.json` do resultado em
  `plugins/Geyser-Spigot/extensions/shard/`.

## O móvel não aparece no Bedrock

**Por quê:** falta uma das peças acima, ou o modelo do móvel não foi convertido (aviso
`FURNITURE_ITEM_MISSING` ou `FURNITURE_NO_TEXTURE`).

**Como resolver:**
1. Confira se o plugin e a extensão Shard estão instalados e se o `bundle.json` é da última
   conversão.
2. Na aba **Avisos** do site, procure o móvel. Com `FURNITURE_ITEM_MISSING`, o modelo não está no
   `generated.zip`: confira o caminho do modelo na config e rode `/iazip`.
3. Converta de novo, troque os arquivos e reinicie.

## Por que meu móvel não tem colisão?

Dá para atravessar a mesa ou a cadeira andando, no Bedrock e normalmente no Java também.

**Por quê:** quem faz a colisão é o **servidor**, não o pack. O ItemsAdder só coloca blocos de
barreira em volta do móvel quando a config tem `solid: true`. O `hitbox` sozinho serve para clicar
e quebrar, e **não** tem colisão. Aviso `FURNITURE_SOLID_SERVER`.

**Como resolver:** ative `solid` no móvel, na config do ItemsAdder:

```yaml
items:
  minha_mesa:
    behaviours:
      furniture:
        entity: item_display
        solid: true          # coloca barreiras: o móvel passa a ter colisão
        hitbox:              # área para clicar/quebrar
          length: 1
          width: 1
          height: 1
```

Depois rode `/iazip`, converta de novo e reinicie. O Geyser traduz as barreiras para o Bedrock
sozinho. Confira os nomes das chaves do `hitbox` na documentação do ItemsAdder da sua versão.

## Não consigo quebrar ou interagir pelo Bedrock

**Por quê:** a quebra e o clique vêm do `hitbox` do ItemsAdder. Sem `hitbox`, o jogador Bedrock não
tem em que bater.

**Como resolver:** adicione um `hitbox` ao móvel (exemplo acima), rode `/iazip` e converta de novo.

## O móvel pisca ou some partes dele

**Por quê:** o pack é de uma versão antiga do Shard.

**Como resolver:** converta de novo no site, troque os arquivos e reinicie.

## O móvel na parede aparece como ícone

**Por quê:** móveis em moldura (`item_frame`) só viram modelo 3D no Bedrock quando a moldura está no
chão. Na parede ou no teto o Geyser mostra a moldura com o ícone do item. Aviso
`FURNITURE_ITEM_FRAME_WALL`.

**Como resolver:** se o móvel precisa ficar na parede, use `entity: item_display` na config.

## A textura animada do móvel fica parada

**Por quê:** no Bedrock, entidades de móvel mostram só o primeiro quadro da textura. Aviso
`FURNITURE_TEXTURE_ANIMATION_STATIC`.

**Como resolver:** não há como configurar isso hoje.
