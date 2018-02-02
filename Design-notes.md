# Design notes

Here's some ideas about how I (@stedolan) want Crowbar to end up,
formed mostly from discussions with co-conspirator @yomimono and
[Hypothesis](http://hypothesis.works) author @DRMacIver, reading
Hypothesis docs and various papers (citations below), and some
spelunking in
[afl-fuzz.c](https://github.com/mirrorer/afl/blob/master/afl-fuzz.c).
I don't think any of these ideas are new, but I don't think they've
been simultaneously stolen before.

This isn't about changing the API of Crowbar. All of the stuff below
works with an unchanged `crowbar.mli` and more-or-less the same
execution model (although I think it's worthwhile to redo afl-fuzz
functionality directly in OCaml, so the exact command for running
tests will change. More on this below). In particular,
[`ppx_deriving_crowbar`](https://github.com/yomimono/ppx_deriving_crowbar)
should not need any changes.

This document consists of a list of testing algorithms, starting with
naive QuickCheck and ending with what I'd like Crowbar to do. The
`master` branch of Crowbar already does a few of these. The `hype` branch
already does a few more, and Hypothesis already does an overlapping
set of them. In back-of-the-envelope experiments, going further down
this list has found bugs faster, although I need to do more thorough
testing.

The starting point is completely naive Quickcheck:

    N times {
      let t = generate a random testcase
      if t fails {
        print t
      }
    }

The "generate a random testcase" is done according to a typed
generator that the user provides (see `crowbar.mli` for how these
work), and the test is some user-provided function. A "test failure"
is a particular testcase that makes the function raise an
exception. It's hard to tell how big `N` should be.


## Generator termination

The first problem (pointed out in the
[original QuickCheck paper](https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quick.pdf))
is that, for some reasonable-looking generators, the above algorithm
will only manage to do 1 or 2 tests. The standard problematic example
is this generator for binary trees (`type t = L | B of t * t`):

    with probability 1/3, choose L
    with probability 2/3, generate two trees x,y, and choose (B (x, y))

Unfortunately, this generator has only a 50% chance of actually
terminating. The standard solution (which the `master` branch of
Crowbar currently uses, although it's [had](#16) [some](#18)
[bugs](#21)) is to bound the depth of the recursion. 

A better solution, that Hypothesis uses and the `hype` branch of
Crowbar now uses, is to arrange generators so that when the source of
random numbers starts returning mostly `0`, the generator produces a
very small test case. In Hypothesis
[this is done manually](https://hypothesis.readthedocs.io/en/latest/data.html#hypothesis.strategies.one_of),
but the `hype` branch of Crowbar now does this automatically, by
computing an approximation of the smallest value a generator can make,
and using it to sort the arguments to `choose` (search for
`small_example_size` in `src/gen.ml`).

Either way, the algorithm is:

    N times {
      let t = generate a random smallish testcase
      if t fails {
        print t
      }
    }


[QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs, Claessen and Hughes, 2000](https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quick.pdf)

[Hypothesis documentation, David R. MacIver, 2013-2018](https://hypothesis.readthedocs.io/en/latest/data.html)


## Sampling versus random walking

The provided generator determines a particular distribution of
possible test cases, and the QuickCheck algorithm takes N independent
samples from this distribution. N will vary a lot: we might want to
run a few tests on every commit, but maybe leave the tests running
over the weekend for less frequent but more thorough testing. Here
lies the second problem with the QuickCheck algorithm, which I think
is less widely appreciated than the first: the correct distribution
depends on N.

Let's divide the possible test cases into "small" and "big" tests, and
suppose that there are only K possible small tests. There might be
infinitely many big tests. For instance, in the binary tree example
above, we could take a "small" test to be a binary tree with fewer
than 4 leaves.

Suppose that sampling the generator produces a small test with
probability p. We don't want to ignore the small tests, so p > 0. The
most likely small test has probability at least p/K, so if N > K/p we
expect that it will be tested at least once. However, if N is much
greater than K/p we expect that the small tests will be tested many,
many times. In fact, no matter how large N gets, a proportion p of the
testing budget is wasted re-testing the K smallest tests that have
already been exhaustively explored.

So, the optimal value of p depends on how large N is (among other
things). However, we don't necessarily know N in advance (a standard
value of N is "until the user gets bored and hits ctrl-C"), and it's
not obvious how best to define "small" and calculate p.

An extreme solution to this problem is to check the small cases first:
spend the first K tests exhaustively checking all of the small cases,
then only generate big cases afterward (see
[SmallCheck and the very cool Lazy Smallcheck](http://people.irisa.fr/Thomas.Genet/ACF/BiblioIsabelle/exhaustiveQuickcheck.pdf).
I don't think this is the right approach, though: sometimes there are
bugs that only show up on large examples, but show up on a decent
proportion of large examples. Waiting until you've exhausted the small
ones can be
[exponentially slower than trying some large ones early](https://people.mpi-sws.org/~fniksic/popl2018/paper.pdf).

I think that a better solution is to use a random walk instead of
independent sampling. Instead of generating each test case in the same
way, generate later test cases by mutating earlier ones. The
probability of mutating a small test case and making it large is much
greater than the probability of mutating a large test case and making
it small (because there are so many more large test cases than small
ones), so if left run for long enough this process will stop
generating small test cases entirely, as desired. To make the
distribution less fragile, there should be a collection of random
walkers, rather than just a single one, giving something like:

    q := a queue with a single small test case
    N times {
      let t = remove item from q
      M times {
        let t' = mutate t
        add t' to q
        if t' fails {
          print t
        }
      }
    }

I think there are better explanations of this idea, but they involve
statistical mechanics and expander graphs and other things I don't
understand. I'll update this once I've done some reading.

[SmallCheck and Lazy SmallCheck: automatic exhaustive testing for small values, Runciman, Naylor and Lindblad, 2008](http://people.irisa.fr/Thomas.Genet/ACF/BiblioIsabelle/exhaustiveQuickcheck.pdf)

[Why Is Random Testing Effective for Partition Tolerance Bugs?, Majumdar and Niksic, 2018](https://people.mpi-sws.org/~fniksic/popl2018/paper.pdf)

## Good mutation strategies

There are lots of ways to implement the `mutate t` step above. Short
version: what Crowbar used to do is bad, what Hypothesis does is much
better, and I think doing what Hypothesis does in an immutable style
with sharing is even better.

Both Crowbar and Hypothesis represent test cases as strings with a
compact binary format. For instance, this generator:

    type t = L of Int32.t | B of t * t
    let gen = rec (fun g -> choose [
      map [int32] (fun n -> L n);
      map [g; g] (fun x y -> B (x, y))]

can represent this tree:

        .
       / \
      .   0
     / \
    1   5

with this bitstring:

    01  01  00  00  00  00  01  00  00  00  00  05  00  00  00  00  00

To parse the test case, `choose` generators use the first byte to
select the case, while `map` generators parse each argument in
sequence.  In the `gen` generator, `00` selects leaves, and `01`
selects branches, so the testcase above parses as:

    01  01  00  00  00  00  01  00  00  00  00  05  00  00  00  00  00
     B  [B  [L  -- int32: 1 --] [L  -- int32: 5 --][ L  -- int32: 0 --]]

So, these bitstrings have a fairly simple internal structure, with
implicit boundaries between the blocks of bytes meant for one
generator and the bytes meant for another.

Crowbar (on `master`) mutates testcases by adding, removing or flipping
bits in the input bitstring. (Actually, this step is outsourced to
afl-fuzz, but that's what it does). This is done without any knowledge
of the implicit tree structure of the test case, so most changes to
the bitstring destroy the testcase (e.g. changing `B` to `L` without
deleting the rest of the branch). Often, what looks like a small
change will affect the entire rest of the test case, and might well
make it unparseable.

Hypothesis, on the other hand, generates testcases with knowledge of
block boundaries. In particular, when a part of a testcase is being
mutated, the bytes corresponding to the rest of the testcase do not
get out of sync.

Hypothesis does a much better job of mutating test cases than Crowbar,
but since its generators have an imperative-style API and are allowed
to have side-effects, it must rerun the generator for each mutation of
the test case. Crowbar's API is made of functional combinators, and
demanding that generators be pure is something I think we can get away
with in OCaml. So, if we use a data structure that explicitly stores
all the sub-parts of generated testcases, then we can efficiently
generate new testcases without having to re-build the entire
structure.

This data structure exists on the `hype` branch of Crowbar as `'a
Gen.sample`. The `Gen.mutate` algorithm picks a byte in the testcase
uniformly at random, walks down the testcase tree until it finds the
node starting at or containing that byte, and then replaces that
node. This could involve replacing the entire testcase (if it happens
to pick the first byte), but I argue that it's fast on average, at
least for reasonably balanced testcases:

If the testcase is a balanced-ish tree of size n, with about c^k nodes
(for some constant branching factor c) at depth k up to a maximum
depth d = O(log n), then a node at depth k has about c^(d-k) nodes
underneath it, so its expected size is:

      1/n Σ_(k ≤ d) c^k * c^(d-k)
    = 1/n Σ_(k ≤ d) c^d
    = 1/n c^d d
    = O(log n)

In other words, a random node of a random tree has about O(log n)
nodes underneath it. So, it should take about O(log n) time to mutate
a test case, and more importantly about O(log n) extra space to store
the mutated test case on the queue, instead of O(n) if we were storing
the testcase in their entirety.

## [below here, still being written]

## Shrinking testcases

  - once again, do what Hypothesis does

## Instrumentation and coverage information

  - hypothesis doesn't do this, so let's steal from afl-fuzz instead

  - use instrumentation info to determine which test cases to add to the queue

  - genetic algorithm, but optimising for population diversity (trying
    to make a corpus that covers everything with simple testcases)
    rather than individual fitness (trying to make a single testcase
    that covers all behaviour). see `top_rated` in `afl-fuzz.c`.

  - while fuzzing, keep track of which paths are common and which are rare

  - using this info, try to ensure that each test we do has approximately equal
probability of finding a new path (or, ensure "energy is
inversely proportional to the density of the stationary distribution")

[AFL-fuzz, Zalewski/lcamtuf, 2013-](http://lcamtuf.coredump.cx/afl/)

[Coverage-based Greybox Fuzzing as Markov Chain, Böhme, Pham, Roychoudhury, 2016](https://www.comp.nus.edu.sg/~mboehme/paper/CCS16.pdf)

## CI and code changes

so far, everything's assuming fuzzing a new bit of code, but generally
you're fuzzing a piece of code which has been previously fuzzed but
changed slightly since then.

  - reuse examples

  - target fuzzing towards recently-changed bits of code?

[Directed Greybox Fuzzing, Böhme, Pham, Nguyen and Roychoudhury, 2017](https://www.comp.nus.edu.sg/~mboehme/paper/CCS17.pdf)

