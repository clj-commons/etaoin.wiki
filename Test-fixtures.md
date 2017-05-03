This page shows how to prepare fixtures for unit tests.

## Basic fixture

To make your test not depend on each other, you need to wrap them into a fixture
that will create a new instance of a driver and shut it down properly at the end
if each test.

Good solution might be to have a global variable (unbound by default) that will
point to the target driver during the tests.

```clojure
(ns project.test.integration
  "A module for integration tests"
  (:require [clojure.test :refer :all]
            [etaoin.api :refer :all]))

(def ^:dynamic
  "Current driver"
  *driver*)

(defn fixture-driver
  "Executes a test running a driver. Bounds a driver
   with the global *driver* variable."
  [f]
  (with-chrome {} driver
    (binding [*driver* driver]
      (f))))

(use-fixtures
  :each ;; start and stop driver for each test
  fixture-driver)

;; now declare your tests

(deftest ^:integration
  test-some-case
  (doto *driver*
    (go url-project)
    (click :some-button)
    (refresh)
    ...
    ))
```

## Multi-driver fixtures

In the example above, we examined a case when you run tests against a single
type of driver. However, you may want to test your site on multiple drivers,
say, Chrome and Firefox. In that case, your fixture may become a bit more
complex:

```clojure

(def driver-type [:firefox :chrome])

(defn fixture-drivers [f]
  (doseq [type driver-types]
    (with-driver type {} driver
      (binding [*driver* driver]
        (testing (format "Testing in %s browser" (name type))
          (f))))))
```

Now, each test will be run twice in both Firefox and Chrome browsers. Please
note the test call is prepended with `testing` macro that puts driver name into
the report. Once you've got an error, you'll easy find what driver failed the
tests exactly.

## Postmortem handler to collect artifacts

To save a screenshot and HTML dump of your page in case of exception, wrap your
fixture into `with-postmortem` handler as follows:

```clojure
(defn fixture-drivers [f]
  (doseq [type driver-types]
    (with-driver type {} driver
      (with-postmortem driver {:dir "/path/to/folder"}
        (binding [*driver* driver]
          (testing (format "Testing in %s browser" (name type))
            (f)))))))
```

If you use Circle CI, it would be great to save data into artifacts directory:

```clojure
(def pm-dir
  (or (System/getenv "CIRCLE_ARTIFACTS")
      "/some/local/path"))
```

Now pass `pm-dir` into `with-postmortem` macro:

```clojure
...
  (with-postmortem driver {:dir pm-dir}
    (binding [*driver* driver]
      ...
```

Once an error occurs, you will find a PNG image that represents your browser
page at the moment of exception and HTML dump.

## Running tests by tag

Since UI tests may take lots of time to pass, it's definitely a good practice to
pass both server and UI tests independently from each other.

First, add `^:integration` tag to all the tests that are run inder the browser
like follows:

```clojure
(deftest ^:integration
  test-password-reset-pipeline
  (doto *driver*
    (go url-password-reset)
    (click :reset-btn)
    ...
```

Then, open your `project.clj` file and add test selectors:

```clojure
:test-selectors {:default (complement :integration)
                 :integration :integration}
```

Now, once you launch `lein test` you will run all the tests except browser
ones. To run integration tests, launch `lein test :integration`.
