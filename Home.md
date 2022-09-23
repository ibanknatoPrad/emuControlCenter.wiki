Welcome to the emuControlCenter wiki!

html links

https://github.com/PhoenixInteractiveNL/emuControlCenter/search?l=html

svg links

https://github.com/PhoenixInteractiveNL/emuControlCenter/search?l=SVG

Unix

https://github.com/imatyas/ADAC/wiki#current-adac

wiki

https://github.com/ibanknatoPrad/emuControlCenter-wiki

Definition. The function of an AIG node n, denoted fn(x), is a
Boolean function of the logic cone rooted in node n and expressed
in terms of the PI variables x assigned to the leaves of the AIG.
Definition. A functionally reduced AIG (FRAIG) is an AIG, in
which, for any two n1 and n2, 1 2
() () n n f x fx ≠ and 1 2
() () n n f x fx ≠ .
2.2 AIG Construction
AIGs for Boolean functions can be constructed starting from
different functional representation:
SOP: Given an SOP representation of a function, it can be
factored [3] and the factored form can be converted into the AIGs.
Each two-input OR-gate is converted into a two-input AND-gate
using the DeMorgan rule.
Circuit: Given a circuit representation of a (multi-output)
Boolean function, the (multi-output) AIG is constructed in a
bottom-up fashion, by calling a recursive construction procedure
for each PO of the circuit. When called for a PI node, the
procedure returns the elementary AIG variable. Otherwise, it first
calls itself for the fanins of a node and then builds the AIG for the
node using the factored form of the node.
When an AIG is constructed from a circuit, the number of AIG
nodes does not exceed the number of literals in the factored forms.
When the AIG is constructed from a BDD, the number of AIG
nodes does not exceed three times the BDD number since each
MUX can be represented using three ANDs. It follows that the size
of the AIG is proportional to the size of the circuit or BDD.
Quantifications performed on AIGs have an exponential
complexity in the number of quantified variables because
quantifying each variable is done by ORing the cofactors and can
potentially duplicate the graph size.

http://people.eecs.berkeley.edu/~alanmi/publications/2005/tech05_fraigs.pdf

