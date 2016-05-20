## Saúde

Sendo _Deadly Wish_ um jogo de batalha em arenas, a saúde e vida dos personagens que os jogadores controlam é um elemento importante para a jogabilidade. Neste capítulo será abordado os aspectos gerais relacionados a saúde, bem como estados especiais que influenciam o personagem além de condições de morte e de game-over para um jogador.

### Aspectos Gerais:

    A saúde do personagem não é demonstrada diretamente na HUD do jogo, pois o jogo foi feito de modo que os jogadores realmente não soubessem se eles estão com muita ou pouca vida, trazendo isso como um elemento de desafio no jogo.

    A saúde não pode ser recuperada, apenas quando o jogador morre e volta novamente para o jogo, onde este volta com a vida completa. Mas vale ressaltar que é possível pegar power-ups que aumentem a quantidade máxima de vida, que é explicado no capítulo Power-Ups deste documento (GDD).

### Estados Anormais:

    A seguir temos a lista de estados anormais que um personagem poderá estar sujeito além de seus efeitos colaterais.

* Envenenado: A classe Infiltrador possui uma Skill que tem como efeito deixar o inimigo envenenado. Quando envenenado, o inimigo passará a perder vida por segundo, somando um total de 50 podendo morrer, além de ter sua velocidade diminuída em 1.5x
* Congelado: A classe Conjurador possui uma Skill que tem como efeito deixar os inimigos congelados, onde estes passaram a ficar parados nos locais em que foram acertados pela habilidade durante 3 segundos.
* Atordoado: A classe Pesadão possui uma Skill que tem como efeito atordoar os inimigos, onde estes ficarão parados no local onde receberam a skill durante 2.
* Sangrando: A classe Guerreiro possui uma Skill que tem como efeito deixar seus oponentes sangrando, onde estes irão perder vida por segundo somando um total de 100, podendo morrer.

### Vidas e _Game Over_:
    Em _Deadly Wish_ o jogador pode morrer quantas vezes quiser que ele não sofrerá um _Game-Over_, ele apenas irá ficar um tempo de 10 segundos fora da arena renascendo após o tempo passar. 
    Para sofrer um _Game-Over_, o _Orb_ do personagem deverá ser destruído. Uma vez destruído o jogador perde a partida da arena ficando apenas assistindo os demais jogadores até que apenas um sobre e este seja o vencedor. Não tem como um jogador reparar o seu _Orb_.


