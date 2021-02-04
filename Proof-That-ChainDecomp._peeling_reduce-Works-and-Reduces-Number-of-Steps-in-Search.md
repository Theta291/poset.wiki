`ChainDecomp._peeling_reduce` is a method that can be used in place of `ChainDecomp._peeling` by setting the keyword argument `reduce` to `True` when instantiating the `ChainDecomp` object. It makes the most "uneven" chains, which potentially reduces the number of steps in the search. (More accurately, it never increases the number of steps in the search. Also, in this context, "search" refers the method `ChainDecomp._search_dom_sub`).

## What `ChainDecomp._peeling_reduce` Does And Why

`ChainDecomp._peeling_reduce` constructs the most uneven chain decomposition of a poset.

### What Does "Uneven" Mean?

Uneven means a very specific thing in this context. I define it in terms of making the decomposition "more uneven".

So, what does it mean to make the decomposition "more uneven"? Well, we make this "more uneven" in steps. In a chain decomposition of two chains of with _n_ and _m_ elements each and where _n_ < _m_, one step of making the decomposition more uneven means creating a new chain decomposition of two chains of lengths _n_-1 and _m+1_. More generally, in a chain decomposition of more than two chains where the smallest chain has _n_ elements, it means creating a new chain decomposition where the new smallest chain has _n_-1 elements.

I refer to this as making the decomposition more uneven because the difference between the bigger and smaller chains increases. In other words, the variance in the distribution of the chain sizes is increased.

### What Does "Most Uneven" Mean?

A chain decomposition is "most uneven" when it cannot be made more uneven. In other words, the variance in the chain sizes cannot be made any larger.

### Why Does This Make Searching Take Less Steps?

In a regular run of `ChainDecomp._search_dom_sub(self, value)`, we run two searches per chain: one to find the least element of the chain that dominates `value`, and another to find the greatest element of the chain that is dominated by `value`. Each of these is a binary search of the chain, so if the chain has length _n_, then the search takes log2(_n_) steps (plus or minus 1). This means that the total search time is the sum of 2 * log2(_n\_i_) for all chains _i_, where _n\_i_ represents the size of the _i_th chain. I claim that making the chain decomposition more uneven reduces the value of the sum of log2(_n\_i). We will ignore the * 2 in the beginning because it doesn't impact our reasoning (this reasoning works regardless of what number the sum is multiplied by).

Consider the search steps when there are two chains of lengths _n_ and _m_, where _n_ < _m_. The number of steps taken is log2(n) + log2(m). If we were to make a more even chain decomposition where the two lengths are _n_+1 and _m_-1, the number of steps taken would be log2(_n_+1) + log2(_m_-1). How does this compare to our original sum? Well, since _n_ <ins><</ins> _m_-1, we also get log2(_n_) <ins><</ins> log2(_m_-1). And, similarly, since _n_+1 <ins><</ins> _m_, log2(_n_+1) <ins><</ins> log2(_m_). Overall this means that 

`return NotImplemented`