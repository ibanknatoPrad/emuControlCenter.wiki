Welcome to the emuControlCenter wiki!

html links

https://github.com/PhoenixInteractiveNL/emuControlCenter/search?l=html

svg links

https://github.com/PhoenixInteractiveNL/emuControlCenter/search?l=SVG

https://ibanknatoprad.github.io/emuControlCenter/ecc-docs/Home.htm

Unix

https://github.com/imatyas/ADAC/wiki#current-adac

wiki

https://github.com/ibanknatoPrad/emuControlCenter-wiki

https://github.com/PhoenixInteractiveNL/emuDownloadCenter/wiki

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

2.3 Structural Hashing
Structural hashing (strashing) of AIGs introduces partial
canonicity into the AIG structure. When a new AND-gate is added
to the graph, several logic levels of the fanin AND-gates are
mapped into a canonical form. Although the resulting AIG is not
canonical, it contains sub-graphs, which are canonical as long as
they have less than the given number of logic levels.
No strashing: When an AIG is constructed without strashing,
AND-gates are added one at a time without checking whether an
AND-gate with the same fanins already exists in the graph.
One-level strashing: When a new AND-gate is added, checks is
performed for a node with the same fanins (up to permutation).
Two-level strashing: In the pre-computation phase, all two-level
AND-INV combinations are enumerated and, for each Boolean
function realizable by a two-level AIG, one representation is
selected as the representative one. In the AIG construction phase,
when adding a new AND-gate, the canonical form of the two-level
AIG rooted in this gate is constructed, which may require building
new AND-gates for the fanins. 


................................................................................................................................................

HTML-ссылки

https://github.com/PhoenixInteractiveNL/emuControlCenter/search?l=html

svg-ссылки

https://github.com/PhoenixInteractiveNL/emuControlCenter/search?l=SVG

Юникс

https://github.com/imatyas/ADAC/wiki#current-adac

вики

[https://github.com/ibanknatoPrad/emuControlCenter-вики](https://github.com/ibanknatoPrad/emuControlCenter-wiki)

Определение. Функция узла AIG n, обозначаемая fn(x), представляет собой логическую функцию логического конуса с корнем в узле n и выражается через PI-переменные x, присвоенные концам AIG. Определение. Функционально редуцированная АИГ (ФРАИГ) — это АИГ, в котором для любых двух n1 и n2 1 2 () () nnfx fx ≠ и 1 2 () () nnfx fx ≠ . 2.2 Построение AIG AIG для булевых функций могут быть построены исходя из различных функциональных представлений: SOP: Имея SOP-представление функции, ее можно факторизовать [3], а факторизованную форму можно преобразовать в AIG. Каждый вентиль ИЛИ с двумя входами преобразуется в вентиль И с двумя входами с использованием правила ДеМоргана. Цепь: Учитывая схемное представление (многовыходной) логической функции, (многовыходная) AIG строится восходящим образом, вызовом процедуры рекурсивного построения для каждого PO схемы. При вызове для узла PI процедура возвращает элементарную переменную AIG. В противном случае он сначала вызывает сам себя для fanins узла, а затем строит AIG для узла, используя факторизованную форму узла. Когда AIG строится из схемы, количество узлов AIG не превышает количества литералов в факторизованных формах. Когда AIG создается из BDD, количество узлов AIG не превышает трехкратного количества BDD, поскольку каждый мультиплексор может быть представлен с использованием трех И. Отсюда следует, что размер AIG пропорционален размеру схемы или BDD.

http://people.eecs.berkeley.edu/~alanmi/publications/2005/tech05_fraigs.pdf

2.3 Структурное хеширование Структурное хэширование (разметка) AIG вводит частичную каноничность в структуру AIG. При добавлении в граф нового элемента И несколько логических уровней веерных элементов И преобразуются в каноническую форму. Хотя результирующий AIG не является каноническим, он содержит подграфы, которые являются каноническими, если они имеют меньше заданного числа логических уровней. Без стирания: когда AIG строится без стирания, элементы И добавляются по одному без проверки того, существует ли уже в графе элемент И с теми же веерами. Одноуровневое стирание: при добавлении нового вентиля И выполняются проверки для узла с теми же фанинами (вплоть до перестановки). Двухуровневое стирание: на этапе предварительного вычисления все двухуровневые комбинации И-ОБР перечисляются и для каждой логической функции, реализуемой двухуровневой AIG, одно представление выбирается в качестве репрезентативного. На этапе построения AIG при добавлении нового элемента И конструируется каноническая форма двухуровневого AIG, укорененного в этом элементе, что может потребовать построения новых элементов И для фанинов.

https://people.eecs.berkeley.edu/~alanmi/abc/abc.htm

people.eecs.berkeley.edu = იბეY ელ ე კრედ $© = dc ეეე₾ რŒრ (!) вераятно нынче исчезнувшА_Я ©ивилиза©$ион считала₽, когда ₽е_шат э_ту формэл wire на деревях ... дежА. а мне так грустно что моя фав@рДитА никагда не держалЯ® вруках, что другая удивлялась, делали замеры и хотели показать падруга чтоб им тоже стало радостно прочувствовав сама и подтвердив правильность дележа мвА. 

If we should sleep together, we should wake up in one wreality (2+1)= 5 <3 formel1.

https://web.mit.edu/Saltzer/www/publications/patent/4438520.html

EkA'$ ბარ©ე₾ი მამ©ყჸuრებია (©kamჶem). 

₽$ აღარ გაიხადო თავი, daia მე ეგეთი ფუმფულაც მაწყობს!