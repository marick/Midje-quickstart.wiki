## Getting started

Begin by creating a new project:

```bash
$ lein new checkers
Created new project in: /Users/marick/tmp/checkers
Look over project.clj and start coding in checkers/core.clj
$ cd checkers
```

Despite Leiningen's suggestion, we won't start coding just yet. Instead, we'll start using Midje. 
Let's see what `lein midje` does:

```bash
2487 $ lein midje
>>> Output from clojure.test tests:

FAIL in (replace-me) (core.clj:6)
No tests have been written.
expected: false
  actual: false

>>> clojure.test summary:
Ran 1 tests containing 1 assertions.
1 failures, 0 errors.
>>> Midje summary:
All claimed facts (0) have been confirmed. 
```

`lein midje` runs both Midje and `clojure.test` facts. New leiningen projects come with a test file containing a single `clojure.test` (Boo!) test that fails. Let's turn that into a Midje test that fails.

The first step is to add Midje to the `project.clj` file in the project root directory:

```clojure
(defproject checkers "0.1.0-SNAPSHOT"
  :dependencies [[org.clojure/clojure "1.3.0"]]
  :dev-dependencies [[midje "1.4.0"]])     ; <<<<====
```

Then you can ask Leiningen to download dependencies:

```bash
$ lein deps
Copying 1 file to /Users/marick/src/Midje-quickstart/checkers/lib
Copying 11 files to /Users/marick/src/Midje-quickstart/checkers/lib/dev
$ ls lib/dev/midje*
lib/dev/midje-1.4.0.jar
```

Edit the test file in `test/checkers/test/core_test.clj`. First, change the namespace declaration to `use` Midje:

```clojure
(ns checkers.test.core
  (:use [checkers.core])
  (:use [midje.sweet]))  ; Used to be (:use [clojure.test])
```

## Facts

Next, convert this unaesthetic test:

```clojure
(deftest replace-me ;; FIXME: write
  (is false "No tests have been written."))
```

... to an attractive claim about arithmetic:

```clojure
(fact "addition has a unit element"
  (+ 12345 0) => 12345)
```

When you run that, you should see the following:

```bash
$ lein midje
All claimed facts (1) have been confirmed. 
```

Knowing that what you claim is a fact really is true --- well, that's not so exciting. It's better to discover that what you *thought* was true isn't. Let's simulate that by misunderstanding arithmetic:

```clojure
(fact "addition is the same as multiplication"
  (+ 0 0) => 0
  (+ 2 2) => 4
  (+ 1 1) => 1)
```

You should see this error message:

```clojure
2504 $ lein midje

FAIL "addition is the same as multiplication" at (core.clj:9)
    Expected: 1
      Actual: 2
FAILURE: 1 fact was not confirmed. (But 2 were.)
```

## Checkers

In something like this:

```clojure
(fact "addition has a unit element"
  (+ 12345 0) => 12345)
```

You can read the `=>` token as "is", so the fact says "12345 plus zero is 12345". 

In general, Midje evaluates the left-hand side of the arrow to get a value, which it then compares to the right-hand side. It doesn't use ordinary equality (`=`), though, but a kind of extended equality that's more useful for testing. For example, you can compare a string to a regular expression:

```clojure
(fact
  "O wad some Pow'r the giftie gie us. To see oursels as ithers see us!"
  => #"giftie")
```

The string isn't *equal to* the regular expression, but it *matches* it, or "checks out" when compared to it.

Importantly, the left-hand side of an arrow can be compared to a function. That looks like this:

```clojure
(fact
  (+ 1 1) => even?)
```

Read this as "one plus one is even". Mechanically, what happens is that the left-hand side is evaluated and passed to the function on the right-hand side. If that function returns a "truthy" value (anything but `false` or `nil`) the fact checks out.

Midje comes with a collection of (checkers)[https://github.com/marick/Midje/wiki/Checkers] that are often useful for testing. For example, suppose that you want to claim that the result of a function is a collection that contains the number 5. You could write that like this:

```clojure
(defn function-that-returns-a-collection []
  [4])

(fact
  (some #{5} (function-that-returns-a-collection)) => truthy)
```

`truthy` is a checker that succeeds if the left-hand side is anything other than `false` or `nil`. In this particular case, the left-hand side will be `nil`, so `lein midje` will print this:

```bash
FAIL at (core.clj:10)
Actual result did not agree with the checking function.
        Actual result: nil
    Checking function: truthy
FAILURE: 1 fact was not confirmed. 
```

That's fine, but in the grand universe of programs that need testing, there are many many facts of the form "this result contains an *x*". Therefore, there are a number of checkers that (deal with collections)[https://github.com/marick/Midje/wiki/Checkers-for-collections-and-strings]. The previous fact would be better written like this:

```clojure

(fact
  (function-that-returns-a-collection) => (contains 5))
```

The result is a little more "chatty":

```bash

FAIL at (core.clj:10)
Actual result did not agree with the checking function.
        Actual result: [4]
    Checking function: (contains 5)
    The checker said this about the reason:
        Best match found: []
```

In this particular case, the "best match found" is not so helpful. It might be in something like this:

```clojure

(fact
  [1 2 4 5] => (just [1 2 3 4])) ; `just` requires an exact match
```

```bash
FAIL at (core.clj:10)
Actual result did not agree with the checking function.
        Actual result: [1 2 4 5]
    Checking function: (just [1 2 3 4])
    The checker said this about the reason:
        Best match found: [1 2]
FAILURE: 1 fact was not confirmed. 
```