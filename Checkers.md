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

