# The Most Uneven Chain Decomposition Can Be Searched With The Least Steps

## What Does "Uneven" Mean?

Uneven means a very specific thing in this context. I define it in terms of making the decomposition "more uneven".

So, what does it mean to make the decomposition "more uneven"? Well, we make this "more uneven" in steps. In a chain decomposition of two chains of with _n_ and _m_ elements each and where _n_ < _m_, one step of making the decomposition more uneven means creating a new chain decomposition of two chains of lengths _n_-1 and _m+1_. More generally, in a chain decomposition of more than two chains where the smallest chain has _n_ elements, it means creating a new chain decomposition where the new smallest chain has _n_-1 elements.

I refer to this as making the decomposition more uneven because the difference between the bigger and smaller chains increases. In other words, the variance in the distribution of the chain sizes is increased.

## What Does "Most Uneven" Mean?

A chain decomposition is "most uneven" when it cannot be made more uneven. In other words, the variance in the chain sizes cannot be made any larger.

## Why Does This Make Searching Take Less Steps?

This proof isn't super accessible and or satisfying, so if you don't care very much then skip over this section.

When we do a binary search of _n_ elements, the number of steps taken is log2(_n_) (plus or minus 1). We perform two binary searched on each chain when we run `ChainDecomp._search_dom_sub(self, value)`: once to find the least element in the chain greater than `value`, and once to find the greatest element less than `value`. Therefore, the total number of steps taken is the sum of 2 * log2(_l_<sub>_i_</sub>) over every chain, where _l_<sub>_i_</sub> represents the length of the _i_th chain. You may notice that the chains in a decomposition are not ordered, so "the _i_th chain" doesn't mean much, but since the sum stays the same no matter how we order the chains, we simply assume the chain lengths are in descending order for the sum. This means that the _i_th chain refers to the _i_th smallest chain.

For a certain chain decomposition, let _L_ represent the sequence of _l_<sub>_i_</sub>'s from _i_ = 1 to _i_ = _w_, where _w_ is the number of chains in the decomposition. Now think of the chain decomposition we get by making our first chain decomposition more uneven. Let _L'_ represent the sequence of lengths in this second chain decomposition. We made the chains more uneven. This means that there is some chain _a_ and another _b_ in the original decomposition where _l_<sub>_a_</sub> <ins>></ins> _l_<sub>_b_</sub>, and there are some chains in the new decomposition _a'_ and _b'_ where _l_<sub>_a'_</sub> = _l_<sub>_a_</sub> + 1 and _l_<sub>_b'_</sub> = _l_<sub>_b_</sub>-1.

We can assume that _a_ is the earliest chain in the sequence that has a length of _l_<sub>_a_</sub> in the case that there's ties. (If this isn't the case, we arrange the sequence so it is the case. This maintains the descending order of the sequence, because we only need to rearrange the chains that have length _l_<sub>_a_</sub>.) Similarly, we assume _b_ is the latest chain in the sequence that has a length of _l_<sub>_b_</sub>, and we rearrange our sequence to make this true if necessary. This makes it so that in the new chain decomposition, the chain in position _a_ now has length _l_<sub>_a_</sub> + 1 (because there is now one more chain with length _l_<sub>_a_</sub> + 1 and one less chain with length _l_<sub>_a_</sub>). Similarly, the chain in position _b_ now has length _l_<sub>_b_</sub> - 1 (one more chain length _l_<sub>_b_</sub> - 1, one less length _l_<sub>_b_</sub>).

Now for each chain, consider the partial sum up to some number k. For the original sequence, _l_, we simply write <img src="https://render.githubusercontent.com/render/math?math=\sum_{i=1}^{k}l_{i}">

These are also the only lengths in the second decomposition that are different than the lengths in the first decomposition.

`return NotImplemented`