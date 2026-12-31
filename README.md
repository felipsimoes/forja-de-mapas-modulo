# Forja de Mapas para Foundry VTT

Editor de mapas de RPG dentro do Foundry (v13 e v14): salas, portas, paredes invisíveis, luzes, baús com recompensas e notas do mestre. A cena sai pronta para jogar. Traz seis aventuras curtas. Com o módulo **Mesa 3D**, a cena também pode ser jogada em 3D.

**[Guia e editor no navegador](https://felipsimoes.github.io/forja-de-mapas-modulo/)**: exemplos de tudo o que ela faz, sem instalar nada.

## Instalar

No Foundry, abra a janela de instalar módulos e cole este endereço no campo **Manifest URL**:

```
https://github.com/felipsimoes/forja-de-mapas-modulo/releases/latest/download/module.json
```

O Foundry oferece instalar junto a **Mesa 3D**, que precisa do Foundry 14: no 13, desmarque.

Depois abra o mundo e ative **Forja de Mapas** em Gerenciar Módulos. Os botões ficam na aba **Cenas**.

Atenção, jogadores: o módulo contém os roteiros das aventuras, com todos os segredos.

## Baús e recompensas

Qualquer objeto do mapa pode guardar itens, moedas e anotações do mestre. No Foundry, dois cliques em um baú abrem a janela dele: o mestre entrega os itens e divide as moedas entre os personagens, ou mostra o baú para os jogadores pegarem.

Funciona com qualquer sistema. Em mundos de Pathfinder 2e e Starfinder 2e, o conteúdo também pode ir para a ficha de loot do próprio sistema.

O mestre também pode sortear a recompensa e tirar o que não quiser antes de guardar no baú. Em qualquer sistema, o sorteio pode usar uma tabela do Foundry. Em Pathfinder 2e, também pode seguir o nível do grupo.

[Como usar os baús](https://felipsimoes.github.io/forja-de-mapas-modulo/#recompensas)

## Andares que se enxergam

No Foundry 14, dá para ver, mirar e atacar de um andar para outro por vãos e sacadas. O piso bloqueia a visão, a luz e a passagem.

**Já tem cenas com andares?** Atualizar o módulo não muda as cenas prontas. Abra o mapa na Forja e envie de novo, com **Atualizar a cena que já existe** ligado. As fichas continuam no lugar.

[Como usar os andares](https://felipsimoes.github.io/forja-de-mapas-modulo/#andares)

## Mesa 3D

Mostra em 3D a cena aberta no Foundry, com paredes, portas, relevo, clima e fichas em pé, e volta ao mapa de cima quando você quiser. Visão, luz, névoa e movimento continuam sendo os do Foundry. Funciona com qualquer cena; as da Forja ganham também móveis e telhados.

Com o botão do lápis, o mestre edita a cena sem sair do 3D: move, gira, esconde e apaga móveis, ajusta luzes e cria ou muda paredes, portas e janelas. Ctrl+Z desfaz, e as mudanças valem também no mapa em 2D.

Está em teste e só funciona no Foundry 14, então comece por um mundo de teste. Para instalar só ela, sem a Forja, cole este endereço no campo **Manifest URL**:

```
https://github.com/felipsimoes/forja-de-mapas-modulo/releases/latest/download/mesa-3d.json
```

Quem instalou a Mesa 3D antes da versão 0.18.0 precisa instalar uma vez por esse endereço para passar a receber os avisos de versão nova.

[Como usar a Mesa 3D](https://felipsimoes.github.io/forja-de-mapas-modulo/#mesa3d)
