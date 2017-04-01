Vid musklickning används totalt randomiserade vikter mellan [-1 < W < 1]



När en individ ärver sina föräldrars Decision-vikter använder jag en speciell påhittad metod.

Först väljs en förälder som "avbildas". 50%.

Vi kopierar denne förälders vikter rakt av.

Sen beräknar vi differensen mellan föräldrarnas vikter.

Alltså för varje vikt:
randomness = 1 - 2*randomFloat
delta_ij = | avbild_ij - otherParent_ij |
w_ij = avbild_ij + delta_ij*randomness


