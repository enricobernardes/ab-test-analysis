# Teste A/B: a mudança que ia custar 820 jogadores a cada 100 mil

Um jogo de celular quer mudar uma trava da fase 30 para a 40, e testou com 90.189 jogadores reais. **Lança ou não lança?** Não lança. No 7º dia a versão nova segura 0,82 ponto a menos de jogadores, e o intervalo inteiro está abaixo de zero.

![Resultado](images/hero.png)

## Antes do resultado, o sorteio
Se a divisão não foi justa, o resto não vale. Ficaram 50,44% na versão nova (p = 0,009). É um sinal amarelo, não vermelho, o alarme costuma ser 0,001. Eu seguiria, mas perguntaria a quem fez o sorteio. Nenhum jogador repetido.

## O resultado
| Voltou ao jogo | Fase 30 | Fase 40 | Diferença | Intervalo de 95% | p |
|---|---|---|---|---|---|
| No dia seguinte | 44,82% | 44,23% | −0,59 | −1,24 a +0,06 | 0,074 |
| **No 7º dia** | 19,02% | 18,20% | **−0,82** | **−1,33 a −0,31** | **0,0016** |

Com 45 mil jogadores por grupo, o teste enxerga quedas a partir de 0,73 ponto no 7º dia e 0,94 no dia seguinte. Por isso o "não significativo" da primeira linha quer dizer "pequeno demais para ver", e não "não tem efeito".

## O erro barato e o erro caro
Se a fase 40 na verdade não fizesse mal, uma diferença dessas apareceria por sorte 0,16% das vezes. E manter a fase 30 é o erro barato, porque é o que já está no ar. Lançar custaria uns **820 jogadores a cada 100 mil instalações** (entre 312 e 1.328).

## E se alguém espiou o resultado todo dia?
A base não tem data, então não dá para saber. Mas dá para medir o estrago desse hábito. Simulei 4 mil testes com **duas versões idênticas**, do tamanho deste, parando no primeiro "deu significativo":

| Olhadas | Alarme falso |
|---|---|
| 1, no fim | 5,6% |
| 5 | 13,5% |
| **Todo dia, por 2 semanas** | **21,9%** |

Mais de um em cada cinco testes "daria resultado" sem ter nada. A data de olhar precisa estar combinada antes de começar.

## O que falta para fechar a conta
Receita. Uma trava mais cedo pode vender mais, e este teste não vê isso. Retenção é um substituto.

## Dados e como rodar
Cookie Cats, base pública da Tactile Entertainment, na cópia de [ryanschaub](https://github.com/ryanschaub/Mobile-Games-A-B-Testing-with-Cookie-Cats). `ab_test_analysis.ipynb` abre no Google Colab ("Executar tudo"), com os comentários em inglês. Teste z, intervalo de confiança, bootstrap e tamanho de amostra, com SciPy e statsmodels.

---
*Construído com apoio de IA; a pergunta de negócio, as decisões e as conclusões são minhas.*
