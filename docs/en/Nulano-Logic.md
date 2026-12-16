# Nulano · The Logical Core

0.9.21 · English edition R1

## 01 · What a short answer leaves open

**ti mo tu?** — What do you want?

**pine.** — Tea.

The question has a unique syntax tree. So does the reply. Even with both trees we still need to explain how “tea” supplies the object of “I want tea.”

### Three choices

Let a ask and b reply. The question leaves x open. The answer supplies a property, Tea. If context c can pick out a suitable instance, we obtain a candidate proposition.

$$
Q=\lambda x_e.\,Want(b,x)
$$

$$
p=Q(\kappa_c(Tea))=Want(b,\kappa_c(Tea))
$$

Syntax locates tu. Semantics constrains its type. Discourse determines which question the reply addresses. If someone also asked “What are you buying?”, pine alone cannot rule out that target.

### How to read the claims

Implementation refers to structures accepted or rejected by the two 0.9.21 parsers. Model refers to the finite interpreters in the source package. Analysis presents mathematical representations for derivation and comparison. The latter two are not automatically binding rules of the language.

> The claim to test is that filling and inverse lookup can be reused at several levels if types, shared positions and visibility survive. Uniqueness of recovery needs a separate argument.

## 02 · From syllables to a unique tree

### Implementation · Word boundaries

Let s be the input without layout spaces. Assume the speech front end has recognized legal consonant-vowel pairs. The forty initial syllables divide into twelve markers, seventeen short roots, five final starters, five linking starters and nu. ke enters a name state that lasts until ki.

$$
Word=Link^{*}\,Final
$$

A link requires another root. A final returns the scanner to word-initial state. After nu the extension table specifies the form and the length still required. Thus the last ko of nusuko is part of its address. Only finite state and syllable categories are needed.

### Implementation · Group boundaries use a stack

$$
Group=Op^{*}\,Item^{+}
$$

$$
Item=Word\mid Name\mid Group_{nested}
$$

ka pushes, ku closes one level and mu returns to the outer group. A sentence marker or end of input closes the remaining groups. Initial particles are accepted only before the first item. Reject empty groups, unfinished words and surplus closers.

### Proof of uniqueness

The initial state is unique. Suppose the state, pending word and stack after a prefix are unique. The next syllable permits at most one action, preserving uniqueness. By induction a successful input yields exactly one forest. Scanning and stack operations take linearly many steps.

> The parser caps nesting at 250. This proof concerns recognized syllables. Speaker intent can remain ambiguous. See src/syntax.js.

## 03 · Grouping, expansion and compilation

### Implementation · Ordering items

Let B be a group, ignoring initial particles for now. A singleton preserves its contents. Otherwise the second item occupies the relation position and the rest supply arguments in order. No test of the relation’s meaning has run yet.

$$
B[x]=x,\qquad B[x,r,y_1,\ldots,y_k]=r(x,y_1,\ldots,y_k)
$$

**mi temu ka pipi loke mi ku ti.** — I give you my book. The inner group fills the object position.

Remove ku and ti enters the inner group. An apparently missing outer role cannot move it back out.

### Implementation · Constructing meaning

$$
D_{L,p}=C_{L,p}\circ F_L\circ H\circ S
$$

S segments and groups. H unfolds row templates. F expands registered short constructions. C compiles a typed representation using lexicon L and profile p. raw preserves the source tree. full shows construction expansion. ir contains the resulting semantic trees. Some contractions are interpreted directly in C and remain unexpanded in full.

### Particle nesting

$$
[o_1,o_2]P=o_1(o_2(P))
$$

Wrap from right to left. ne usually takes a truth value and can also negate an update. na and pe produce speech acts. po must apply directly to a registered activity. A syntactically valid particle string can fail here.

> Enter through parse in src/discCore.js. A lower-level compiler call may bypass H and miss a row template.

## 04 · One syntactic item, several types

### Analysis · Judgments

$$
\Gamma\vdash M:\tau\qquad \Gamma\vdash U:\Delta\Rightarrow\Gamma'
$$

On the left, M has type τ in variable environment Γ. On the right, update U also changes the environment available to subsequent expressions to Γ′. The environment records names and types. Assignment g determines their values.

e / t / n · Individual, truth value, natural number

w / v · World, event

Type / Act / Δ · Domain description, speech act, update

$$
\tau ::= e\mid t\mid n\mid w\mid v\mid (\sigma\to\tau)\mid Set[\tau]\mid Pair[\sigma,\tau]
$$

These are common value types. Plurals and quantities have additional types. Properties map individuals to truth values. The lexicon also records role limits and special patterns.

### Implementation · Predicates and signatures

In refMeaning.js an ordinary relation can carry a pred tag, a property type and an arity field. The relation position triggers special argument checks. Analyzing “give” as ternary does not require its lexical leaf to carry three nested function types.

$$
Give\subseteq D_e^3,\qquad Give(a,x,b):t
$$

> A content word always takes one syntactic position. The entry, arguments and construction jointly determine whether it fits the semantic position.

## 05 · From property to individual

**mi li pipi.** — Read a book selected by the situation.

**mi li ka pipi lolu.** — Read the uniquely identifiable book in the domain.

**sa mate pipi ka mi li sa.** — Assert only that I read at least one book.

### Analysis · Distinguishing the types

$$
Book:e\to t,\quad Read:e\to(e\to t)
$$

$$
Read(m,\kappa_c(Book)),\quad Read(m,\iota x.Book(x))
$$

$$
\exists x\,[Book(x)\wedge Read(m,x)]
$$

The first choice depends on context. The definite description needs uniqueness in a domain. The existential needs only a witness. Their success conditions differ.

### Model · A separating case

Books A and B both belong to the domain. Only A is visible and I read only B. The finite evaluator chooses A for κ, making the first sentence false. The second finds two books in the domain, so the description is undefined. B witnesses the third, which is true.

$$
\kappa_c(P)=x\quad\mathrm{iff}\quad Visible(c)\cap P=\{x\}
$$

> This choice policy belongs to discModel.js. The compiler inserts a context node. Strict mode disallows this implicit conversion. Neither no match nor multiple matches simply means false.

## 06 · One property from many modifiers

**pipi nusuko supi mi tefa lomi loni.** — My beautiful little black book that they gave me.

**pipi loke mi tefa lomi loni ka pa supi temu se mi.** — The same description in full.

Let m be me, h the giver and x the object described. Build the shared property B, then add transfer and possession. Past scopes over giving alone. Possession is checked at the evaluation time.

$$
B(x)=Book(x)\wedge Pretty(x)\wedge Small_{Book}(x)\wedge Black(x)
$$

$$
P=\lambda x.\,[B(x)\wedge Have(m,x)\wedge Past(Give(h,x,m))]
$$

### Why one occurrence of mi can disappear

The template puts recipient m in the first position of Have and the third of Give. se refers to the same x. Inverse matching checks both shared positions. If you hold the book now but I received it, the condition fails.

**pipi nusumu supi mi tefa lomi loni.** — No additional claim that I still hold the book.

$$
P'=\lambda x.\,[B(x)\wedge Past(Give(h,x,m))]
$$

The extension of P is a subset of that of P′. A book given to me and later passed on can satisfy P′ alone. This supplies a countermodel to equivalence.

> The display regroups conjuncts for clarity. The round-trip check retains order. Small takes the original head property Book as its comparison class.

## 07 · Sharing, scope and variable capture

### Analysis · Modify in order

Start with P. An ordinary property A shares the object. A relative clause C refers to it via local se. Former and Fake operate on the entire property constructed so far.

$$
M_A(P)=\lambda x.\,[P(x)\wedge A(x)]
$$

$$
M_C(P)=\lambda x.\,[P(x)\wedge C[se:=x]]
$$

$$
Former(P)(x,t)=\neg P(x,t)\wedge\exists u<t.\,P(x,u)
$$

**pipi loke loni lole.** — Something modeled on a black book.

**pipi loke lole loni.** — An imitation book that is itself black.

$$
Fake(Book\cap Black)\quad\mathrm{vs.}\quad Fake(Book)\cap Black
$$

A white imitation of a black book can separate the readings. Compilation preserves the distinction. The small model interprets only a few imitation cases and cannot evaluate arbitrary prototypes.

### Implementation · Binding boundaries

Compiling loke creates a fresh internal name. A relative clause must actually refer to it. When an outer ordinary variable se would conflict, the compiler rejects the construction. With a kinship predicate, a personal modifier can supply the other participant. Rewriting every such link as Have would lose that reading.

> Sharing constrains two positions to use the same value within an interpretation. Two descriptions that happen to select the same object today do not establish that constraint.

## 08 · What reversibility guarantees

### Analysis · A constrained partial function

T is a template. The assignment ρ supplies a well-typed subtree for each named position. Freshen binders before substitution and reuse the same subtree at repeated positions. The graph relates fillings and results.

$$
Graph(T)=\{(\rho,M)\mid fill(T,\rho)\equiv_\alpha M\}
$$

$$
Inv_T(M)=\{\rho\mid(\rho,M)\in Graph(T)\}
$$

Inverse lookup can yield zero, one or many solutions. A slot that disappears without any other constraint cannot in general be reconstructed uniquely. Fixed visible paths permit reading slots back and checking repeated occurrences.

### Implementation · Accepting a candidate

$$
D_{L,p}(s')\equiv_\alpha D_{L,p}(s)
$$

Test a proposed short form both with spaces and with all spaces removed. Local binders may be consistently renamed. A name exported by maso is accessible later, so it cannot be renamed at will.

### Original wording is not guaranteed

$$
D(G(M))\equiv_\alpha M\quad\not\Rightarrow\quad G(D(s))=s
$$

The generator G may choose another wording. Structural matching also does not decide arbitrary logical equivalence. Classical double negation may disappear in logic while the two nodes remain in the tree.

> This guarantee applies to candidates actually read back. The program neither enumerates every expression nor guarantees a shortest one. See src/frames.js and ease20.js.

## 09 · Quantifier order and units of counting

**pini mapa pipi mate li.** — Every student reads at least one book.

**pipi mate pini mapa nusulo li.** — There is a book every student reads.

$$
\forall x\,[S(x)\to\exists y\,(B(y)\wedge R(x,y))]
$$

$$
\exists y\,[B(y)\wedge\forall x\,(S(x)\to R(x,y))]
$$

S means student, B book and R read. In the first, witness y may depend on x. In the second it is fixed before any x is considered. Two students reading different books exclusively make the first true and the second false. With neither students nor books, the first is vacuously true and the second still false.

### Analysis · Quantifiers as set tests

$$
A=\{x\in D\mid P(x)\},\quad H=\{x\in A\mid Q(x)\}
$$

$$
mapa:H=A,\qquad mate: H\ne\varnothing
$$

$$
temi_k:|H|=k,\qquad lopi:2|H|>|A|
$$

**sa temi pifi pini ka si mate pipi ka sa li si.** — Exactly two students each read at least one book.

Count each person in H once. One person reading two books yields two reader-book pairs but does not satisfy the count. lotu returns the sole member when H is a singleton. That value differs in type from a truth judgment of uniqueness.

> Reordering can change witness dependence. Compression must preserve the nesting of restriction and body as well as the direction of reading.

## 10 · From truth to discourse updates

### Analysis · One input, several successors

Let g be a partial assignment of objects to variables. U(g) contains the possible assignments after U. Lift a static proposition into a test, retaining g on success and returning no output on failure. R denotes a restriction.

$$
Test(P)(g)=\{g\mid P(g)\}
$$

$$
New_x(R,U)(g)=\bigcup_{d\in R(g)} U(g[x\mapsto d])
$$

$$
(U\,;\,V)(g)=\bigcup_{h\in U(g)} V(h)
$$

**sa maso pipi ka mi li sa. mi temu sa ti.** — There is a book I read. I give it to you.

If I read A and B, the first sentence supplies two rows. If I give you only A, treating the second sentence as a subsequent test retains only A’s row. Its “I” and “you” come from the utterance anchors.

### Implementation · Determine accessible names

The body of maso sees the new name. The right side of mame sees the left side’s exports and can export its results. A variable introduced by mate is local to the quantifier body. Replace maso with mate and the second sentence fails to compile.

$$
\Gamma\vdash U:\Delta\Rightarrow\Gamma_1,\quad \Gamma_1\vdash V:\Delta\Rightarrow\Gamma_2
$$

> Sets describe reachable assignments here, ignoring order and multiplicity. The model enumerates arrays. A variable table alone says nothing about which book anyone saw.

## 11 · Dynamic conditionals and donkey readings

### Model · What reaches the outer scope?

$$
Deny(U)(g)=\{g\mid U(g)=\varnothing\}
$$

$$
Cond(U,V)(g)=\{g\mid\forall h\in U(g),\ V(h)\ne\varnothing\}
$$

$$
Choice(U,V)(g)=\{g\mid U(g)\cup V(g)\ne\varnothing\}
$$

All three return just the input g when successful. The consequent sees antecedent names. Dynamic choice tests whether at least one branch can succeed. It does not return the union of new bindings.

**pipu nusuma pino teko pipo.** — Strong. Check every farmer-donkey pair.

**pipu nusune pino teko pipo.** — Weak. Each owner feeds at least one donkey of their own.

Let F contain farmers and D(x) the donkeys owned by x. Compare success of the strong update with the truth of the weak proposition.

$$
\forall x\in F\ \forall y\in D(x).\ Feed(x,y)
$$

$$
\forall x\in F.\ D(x)\ne\varnothing\to\exists y\in D(x).\ Feed(x,y)
$$

A farmer who owns two donkeys and feeds just one satisfies the second condition but fails the first. A farmer with none cannot falsify either.

> The strong form produces Δ and the weak form t. Bring both to the same level of judgment before comparing entailment. The translation alone can hide the type difference.

## 12 · Events, tense and negation

**so mata ka mi le ta ku ka so losa.** — My trip to this destination was fast.

### Analysis · Open an event position

$$
\exists v\,[Go(v,m,a)\wedge Fast(v)]
$$

Here v ranges over events. Treating Go solely as a binary truth relation between traveler and destination would leave no argument for Fast. The compiler requires a registered activity in the middle before introducing so as an event variable in the final group. Static classification does not automatically supply an action.

### Model · A tense supplies an evaluation time

**pa ne mi li ta.** — At some past time I was not reading this.

**ne pa mi li ta.** — There is no relevant past time when I read this.

$$
\exists u<t.\,\neg Read(m,a,u)
$$

$$
\neg\exists u<t.\,Read(m,a,u)
$$

With two past observation times, reading at one but not the other makes the first true and the second false. Without past times in the window the first is false and the second true. Specify the observation window with the model.

### Progress and completion

The interval model checks progress against start and end, and completion against a goal time. An activity may stop without achieving its goal. pa alone cannot entail completion. If records are absent, first check whether the model supports that activity.

> The parser retains separate nodes for past, progress and completion. Finite windows and event tables belong to the evaluator. The variables here are not calendar dates.

## 13 · Intensions, belief and identity across worlds

**mi mana ka sa mate pipi ka mi li sa.** — I believe I read some book.

**sa mate pipi ka mi mana ka mi li sa.** — There is a book I believe I read.

Let A(m,w) list the worlds compatible with m’s beliefs at w. Use a common domain to track individuals across worlds. Subscripts on B and R identify the world of evaluation.

$$
\forall u\in A(m,w).\ \exists x\,[B_u(x)\wedge R_u(m,x)]
$$

$$
\exists x\,[B_w(x)\wedge\forall u\in A(m,w).\ R_u(m,x)]
$$

Both A and B are books in both worlds. In one I read only A and in the other only B. Each world has a witness but none works in both. The second formula checks the book restriction at the actual evaluation world. If classification varies, that too matters.

### Intensions as values

$$
Int(M)=\lambda u_w.\,[M]_u,\qquad Force(Int(M),w)=[M]_w
$$

teno returns a function on worlds and tenu applies it. tene evaluates a proposition at a specified world. fisateno retains canonical structure, distinguishing P from its double negation even when their two-valued intensions coincide.

> The basic small model uses all listed worlds for masu and mati and personal alternatives for belief. Distinguish missing data from a known empty set. See the separate 0.9.10 experiment for nested cognitive graphs.

## 14 · Higher-order functions, sets and plurals

### Analysis · A property as parameter

$$
\frac{\Gamma,x:\sigma\vdash M:\tau}{\Gamma\vdash\lambda x.M:\sigma\to\tau}
$$

$$
\frac{\Gamma\vdash f:\sigma\to\tau\quad \Gamma\vdash a:\sigma}{\Gamma\vdash f(a):\tau}
$$

**ka sa matu manu ka mi sa ku ku mape ni.** — Supply “human” to “I have this property.”

$$
(\lambda P_{e\to t}.P(m))(Human)\longrightarrow Human(m)
$$

matu requires an explicit type domain. The function returns an ordinary value and cannot silently export a discourse name. mape checks type compatibility. The small model enumerates supported finite domains only.

### Different operations on the same members

**mi masa ka mi mafu ti.** — I am in the set formed by you and me.

**ka mi mapo ti ku male la.** — Check each of us separately.

**ka mi mapo ti ku mafe ta.** — We carry it together.

$$
Dist(P,G)=\forall x\in members(G).\ P(x)
$$

The model can store the members of both sets and plurals in sets while the intermediate types Set[e] and pl remain distinct. Collective carrying takes the group as a whole. Two people can lift a box together even when neither can lift it alone.

> The compiler limits abstraction. The rules illustrate type derivations without equating the system with an unrestricted higher-order theorem prover.

## 15 · Questions, focus and speech acts

### Analysis · Retaining answer positions

**tu temu tu mi?** — Who gives me what?

$$
Q=\lambda x.\lambda y.\,Give(x,y,m)
$$

$$
Ans(Q)=\{(a,b)\in D_e^2\mid Give(a,b,m)\}
$$

This enumerates true answers in a model. Conversations also contain partial replies, mistakes and corrections. Supplying one individual in the first or second position leaves different questions. The common type e cannot resolve that choice.

### Implementation · Reusing a question in focus

**mi sufa ni ka tu li ta.** — Among people, only I read this.

$$
H=\{x\mid Human(x)\wedge Read(x,a)\},\qquad H=\{m\}
$$

Restricted question forms replace the single tu with a fresh variable, construct a set of satisfiers and pass it to a focus operator. The formula gives the truth conditions of “only.” With “also” another satisfier is needed. An ordinary question retains open positions and produces Act.

### Implementation limits

Order slots by their traversal IDs after expansion. Automatic listing covers two or three individual slots. One slot may also ask for a number, color or taste. na already turns a proposition into a yes/no question. An unbound tu cannot escape that act.

> Asking about ability can serve as a request. The conversation determines that purpose.

## 16 · Row templates and dimensional checks

**tepi nusumi ka se tepu se ku pife pifi pifo.** — Multiply each value by itself and add the three products.

$$
T(x)=x\times x,\qquad (T(1)+T(2))+T(3)=14
$$

The two occurrences of se take the same column. Replace one with nusese and two columns are needed, supplied row by row. A left fold fixes the parentheses even when the operator is not associative.

### Implementation · Substitute before arithmetic

Supply complete rows, normally two to 32. mane takes exactly two rows. Cells cannot be variables. Reserved slots cannot be binders. Substitution has a 4,096-node visit budget. Operator types are checked on the resulting tree.

**ka fifepifi fikilopa ku tete ka pifo fulilopa.** — With units enabled, twelve meters divided by three seconds.

$$
dim(q)=(l,t),\quad dim(q_1/q_2)=dim(q_1)-dim(q_2)
$$

$$
(1,0)-(0,1)=(1,-1)
$$

The experiment tracks length and time exponents and optional quantity-kind labels. Multiplying untagged quantities adds exponents. Addition and equality check dimensions and, when present, quantity kinds. Here the value is four meters per second.

> Numbers and quantities have different evaluation conditions. The parser can report dimensions without computing a value. This plugin covers only part of SI.

## 17 · One representation for expressions and updates

### Analysis · Named columns preserve dependence

Each position i has a domain. An open structure is a set of permissible joint assignments. Rows may carry inputs alone or both inputs and outputs. Intermediate columns must satisfy every shared constraint before hiding.

$$
R(X)\subseteq\prod_{i\in X}D_i
$$

$$
R\bowtie S=\{g\mid g|_X\in R,\ g|_Y\in S,\ dom(g)=X\cup Y\}
$$

$$
\pi_A R=\{g|_A\mid g\in R\},\qquad A\subseteq X
$$

A join checks agreement of type and value on shared columns. Projection keeps selected columns. Difference requires identical schemas. No rows means failure. With zero columns there are still two cases, no rows for failure or one empty assignment for success.

### Represent an update by its graph

$$
R_U(g,h)\quad\Leftrightarrow\quad h\in U(g)
$$

$$
R_{U;V}(g,k)\quad\Leftrightarrow\quad\exists h.\ R_U(g,h)\wedge R_V(h,k)
$$

Freshen private columns before joining so that only the intermediate state h is shared. Fix g for forward evaluation or k for inverse lookup. If two inputs reach k, both are candidates. Undoing a particular update also needs provenance and history.

> This represents updates as relations. A pure property can be a test. Directional updates need not have inverse functions.

## 18 · Why projection sometimes has to wait

### Counterexample · Splitting columns invents pairs

A owns only the red book and B only the blue one. Let a and b denote people, r and s the books. With the full relation, looking up red returns A alone. Recombining the separate projections destroys the pairing constraint.

$$
R=\{(a,r),(b,s)\}
$$

$$
\pi_{person}R\times\pi_{book}R=R\cup\{(a,s),(b,r)\}
$$

The same issue affects donkey sentences and answers. Preserve ownership until you group by farmer. Keep a question ID while tracking an answer.

### Derivation · Restricted universals by difference

Let C contain inputs, Q the requirements for each row and H the successful witnesses. X lists columns of C and Y columns of N. Find requirements with no witness, then remove the inputs they disqualify.

$$
N=C\bowtie Q,\qquad F=N\setminus\pi_Y(N\bowtie H)
$$

$$
All=C\setminus\pi_X F
$$

$$
All_{nonempty}=\pi_X N\setminus\pi_X F
$$

The first universal is vacuously true when no requirements apply. The other requires at least one relevant object. Both assume adequate alternative data. Unknown data cannot serve as a known empty table.

> The reduction in core10.js assumes finite domains, equality relations and fresh columns. Join, projection and difference express these checks. They do not provide vocabulary, evidence or world knowledge.

## 19 · Contexts as first-class values

### Experiment · What is captured?

A context c records a speaker, demonstrative, day, cognitive node and constraints on evidence. Store proposition M, the captured assignment of its free variables and the context together as q. FV lists the variables that need values from the environment.

$$
q=\langle M,g|_{FV(M)},c\rangle
$$

$$
Replay(q)=Eval(M,g|_{FV(M)},c)
$$

$$
Reanchor(q,c')=Eval(M,g|_{FV(M)},c')
$$

Replay uses the captured context. Reanchoring keeps bound objects but recalculates pronouns, demonstratives and relative dates. If A said “I read that” yesterday, replay by B today still concerns A. Reanchoring to B can shift “I” to B.

### Experiment · Adding and forgetting constraints

$$
Restrict(C,P)=C\cap\{g\mid P(g)\}
$$

$$
Forget_A(C)=\pi_{X\setminus A} C
$$

The first operation filters candidates. The second hides columns. If a later interface needs the old schema, extend the hidden columns over permitted domains. This cannot automatically restore pairings. Forgetting in 0.9.11 handles a specific completion-date dependency only.

> This is a relational account. syntax11.js exposes context operations via a separate extension backed by evidence graphs and archive constraints. The two standalone parsers do not load it by default. Snapshots retain no original audio.

## 20 · A unique answer to the wrong question

**ti li tu?** — Question one. What do you read?

**ti temu tu mi?** — Question two. What are you giving me?

**numipipi.** — Reply. My book.

### Analysis · Recover the question ID too

Let K be the listener’s remembered questions, each with slot constraints. Align the actual participants in A’s question and B’s reply, then fill with y. We suppress the two fixed utterance contexts.

$$
A_K(y)=\{(i,M)\mid i\in K,\ M\in Fill(Q_i,y)\}
$$

$$
A_K(y)=\{(i^*,M^*)\}
$$

The second equation expresses exact recovery relative to the intended target. Merely requiring a singleton fails when the listener forgets the first question. The second then creates a false sense of certainty. Include versions when two revisions of the same record matter.

### Experiment · When may we omit material?

Let B be the memory states the speaker considers possible for the listener. A conservative rule requires the intended result in every state, then minimizes pronunciation cost among acceptable candidates.

$$
\min_s cost(s)\quad\mathrm{subject\ to}\quad\forall K\in B.\ A_K(s)=\{(i^*,M^*)\}
$$

If one state lacks the target question, no fragment may qualify. State the content independently. To reply to a specific record, cite it explicitly if needed.

> This is an analytical criterion. reply21.js enumerates given records without access to actual listener memory. The 83 conflicts in 210 ordered combinations of fifteen exchanges are not an estimate of conversational error rates.

## 21 · Testing the commitments

### Minimal reproducible checks

Try each input separately. Everyday mode is the semantic default in the standalone page. Toggle strict mode to compare. Inspect raw grouping before expansion and typing. The formula display does not replace the typed JSON.

mi pa li ta. · Particle inside a group. Syntax fails.

pipi loke ka ti li ta. · Legal tree, missing se. Semantics fails.

mi li pipi. · Everyday mode inserts κ. Strict mode rejects it.

sa mate pipi ka mi li sa. sa la. · Local name escapes. The second sentence fails.

sa maso pipi ka mi li sa. sa la. · The update exports a name. Both compile.

### Report three checks separately

Does removing spaces preserve the group tree? Do long and short forms agree after structural normalization? Can changing the model or the listener’s record change reference, truth or attachment? Passing the first two checks cannot settle the third.

### Source map

src/syntax.js handles form. src/discCore.js and src/frames.js expand constructions. src/refMeaning.js checks types and scope. src/discModel.js supplies partial finite evaluation. relation.js and core10.js implement relational queries. reply21.js runs the short-answer experiment.

> This account covers version 0.9.21 and the specified finite examples. It supplies no global consistency proof, expressive completeness theorem or decision procedure for infinite models.
