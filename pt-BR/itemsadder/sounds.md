# Sons

[← Voltar ao índice](README.md)

## O som custom não toca no Bedrock

**Por quê:** o Geyser manda o som com o nome do Java (`meu_ns:evento`). Se o pack Bedrock não tem um
som com esse nome, o jogador não ouve nada.

**Como resolver:**
1. Converta de novo no site, troque o pack e reinicie.
2. Na aba **Avisos**, procure os avisos `SOUND_*`:
   - `SOUND_FILE_MISSING`: o `.ogg` não está no resource pack. Confira se ele está em
     `assets/<ns>/sounds/`.
   - `SOUND_EVENT_REFERENCE`: a entrada aponta para outro evento (`type: "event"`), e isso não é
     convertido. Aponte direto para o arquivo.
   - `SOUND_VANILLA_OVERRIDE`: trocar um som vanilla (`assets/minecraft/sounds.json`) não funciona
     no Bedrock, que usa outros nomes.
3. Teste no jogo com `/playsound <ns>:<evento> master <jogador Bedrock>`.

## O som toca com volume ou alcance diferente do Java

**Por quê:** no Java o alcance é por arquivo (`attenuation_distance`); no Bedrock é por evento. O
Shard usa o maior alcance do evento. No Bedrock o volume segue o controle "Criaturas amigáveis".

**Como resolver:** no `sounds.json` do Java, use o mesmo `attenuation_distance` em todos os arquivos
do evento.
