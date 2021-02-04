The `ChainDecomp.add(self, value)` method uses the peeling algorithm in a novel way if necessary: it runs the algorithm on only the elements of `self` which are not comparable to `value`. Here, I write a proof that this creates a chain to insert the new value into while maintaining minimal width if this is at all possible.

## Assumption

Running the peeling algorithm on only the elements of `self` that are not comparable to `value` only when `value` can't be inserted into any already existing chain. Later in the proof it is shown why, but for now we are going to assume that this is true. The actual method `ChainDecomp.add` checks to make sure this is true before running the peeling algorithm. If this is not true and `value` can be inserted into a chain, then `ChainDecomp.add` does this instead of running the peeling algorithm, which is why we can assume for the rest of proof that `value` cannot be inserted into any chain.

## Proof

We define three subsets: _top_, _middle_, and _bottom_. The first set, _top_, contains all the elements that are greater than `value`, the new value being inserted, the second, _middle_ contains all the elements that are not comparable to `value`, and the last, _bottom_, contains all the elements that are less than `value`. Note that `_middle_` contains at least one element from each chain. If it did not contain a non-comparable element in a particular chain, then `value` could have be inserted into that chain, because a chain is just a set of elements that are all comparable to each other. This cannot be true because it would contradict our assumption that `value` cannot be inserted into any existing chain.

Let us assume a sequence of dislodgements, _D_, exists that creates a chain that `value` can be inserted into. For each element in this dislodgement, we consider only whether it is from _top_, _bottom_, or _middle_. If we can prove that every element in this sequence _A_ is from _middle_, then we have proven our claim that the peeling algorithm need only be run on the non-comparable elements of `self`, because _middle_ is the set that contains all these elements.

Note that every element that is less than an element in _bottom_ is in _bottom_. This is because if an element (_a_), is less than an element in _bottom_ (_b_), then since _a_ < _b_ and _b_ < `value`, then transitively _a_ < `value`. Symmetrically, it is also true that every element greater than an element in _top_ is also in _top_.

Let's assume that this sequence contains an element _b_ that is an element of _bottom_. I will do casework to show that whenever this case is true, there is always a different sequence of dislodgements that created a chain that `value` can be inserted into, and this different sequence does not contain an element of _bottom_. This proof involves a lot of casework, so I'll number cases and subcases.

1. The sequence _D_ contains at least one element that is in _bottom_. Let _b_ be the leftmost element in the sequence that is in _b_.

We can break this down into two cases.

1.1. _b_ is the dislodger.

1.2. _b_ is dislodged.

Let's consider case 1.2.
1.2. _c_ is in _middle_ or _top_. _c_ dislodged _b_, so _c_ < _b_. This implies that an element in _middle_ or _top_ is less than an element in _bottom_, which we showed earlier is not possible, leading to a contradiction. Therefore, this case cannot happen.

Let's consider case 1.1. and break it into subcases. _b_'s parent (_p_), if it exists, is also a member of the sequence of dislodgements by definition. Since _p_ is to the left of _b_ in the sequence, _p_ cannot be in _bottom_.

1.1.1. _p_ does not exist and therefore _b_ is the greatest element in its chain.

1.1.2. The entire part of the sequence before _b_ is made entirely of elements of _top_ and elements of _middle_.

Let's consider case 1.1.1.
1.1.1. _p_ does not exist and _b_
 is the greatest element in its chain. In this case, since `value` is greater than _b_, `value` could simply have been inserted as the parent of _b_ in whatever chain _b_ is in. Since we assumed that `value` could not be inserted into any chain, this case would contradict our assumption, meaning this case cannot be true.

Let's consider case 1.1.2.

1.1.2. The entire part of the sequence before _b_ is made entirely of elements of _top_ and elements of _middle_. I claim that if the sequence ended before _b_, then the sequence would still create a chain that `value` can be inserted into. Since _b_ is the leftmost element in _bottom_ that appears in the sequence, this means that _b_ does not appear earlier in the sequence that where it is right now. This means that if all the links in the sequence earlier than _b_ were made, then, since _b_'s parent was dislodged in the last link, _b_ no longer has a parent. This means `value` can be inserted as the new parent of _b_. Therefore, the sequence before _b_ that only consists of elements of _top_ and elements of _middle_ creates a new chain that `value` can be inserted into: the chain that has _b_ as its top. In this case, there exists another sequence of dislodgements that does not contain any elements of _bottom_.

This concludes a proof that there always exists a sequence of dislodgements that contains no elements of _bottom_. Let's redefine _D_ to refer to this sequence. We now consider this case:

2. The sequence _D_ contains at least one element of _top_. Let _t_ be the rightmost element of _top_ in this sequence.

We tackle this case with the exact same approach as case 1. We first break it down into these subcases:

2.1. _t_ is a dislodger.

2.2. _t_ is dislodged.

Let's consider 2.1.

2.1. _t_ is a dislodger. Let _c_ be the element it dislodges. _c_ is right of _t_ and _t_ is the rightmost element of _top_ in _D_, so _c_ is not in _top_. Since _t_ dislodges _c_, this implies _t_ < _c_, which means there is an element that is greater than an element of _top_ and this element is not in _top_, which we showed earlier is not possible. Therefore, this case is not possible.

Let's consider 2.2. and break it down into subcases.

2.2.1. _t_ is the last element in the sequence.

2.2.2. The entire part of the sequence after _t_ consists of only members of _middle_.

Let's consider 2.2.1.

2.2.1. _t_ is the last element in the sequence. If this is the case, then this means _t_ is the least element in its chain, meaning `value` could have been inserted under it, contradicting our assumption that `value` cannot be inserted anywhere.

Let's consider 2.2.2.

2.2.2. The entire part of the sequence after _t_ consists of only members of _middle_. I claim that this part of the sequence creates a chain that `value` can be inserted into. If all the links in this part of the sequence are done, this leaves _t_ with no child, since it's child dislodged another element, which is its new parent. This means `value` can be inserted in _t_'s new chain as _t_'s new child. Therefore, the part of the sequence _D_ after _t_ is a sequence of dislodgements that has only elements of _middle_ and forms a new chain that `value` can be inserted into.

This concludes the proof that if there exists a sequence of dislodgements that creates a new chain that `value` can be inserted into, then there also exists a sequence of dislodgements consisting of only elements not comparable to `value` that creates a new chain that `value` can be inserted into. This implies that the peeling algorithm can be run on only the elements not comparable to `value` to find this sequence of dislodgements.

## Notes
This proof is functional, but not very clever. I'm sure there is a better proof involving the nature of peeling as an implementation of/an algorithm related to the Ford-Fulkerson algorithm, but I haven't tried to find it. If/when I do, I'll include it in this page as a less accessible but more elegant/shorter alternative proof.