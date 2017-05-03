
### Working with multiple elements

Most of the functions work with a term that return first single element. For
example, `(click driver {:tag :div})` will click on the first `div` tag found on
the page. Therefore it's better to operate on element's IDs rather then classes
to prevent strange behaviour.

In case your really need to get multiple elements and process them in batch, use
`query-all` function with other ones that names end with `-el`. These functions
are to work with machine wise elements represented by long driver-specific
string values.

Here is a example of how to get all the links from the page:

```clojure
(def driver (firefox))
(go driver "http://wikipedia.org")
(let [els (query-all driver {:tag :a})
      ;; els is vector of strings smth like "280abeaf-27ec-5544-8634-b2cfe86a58a6"
      get-link #(get-element-attr-el driver % :href)]
  (mapv get-link els))
;; returns ["//ru.wikipedia.org/" "//en.wikipedia.org/" etc ... ]
```

### Auto-save screenshots in case of exception

Sometimes, it might be difficult to discover what went wrong during the last UI
tests session. To keep some postmortem evident on your disk, wrap the code
block with `with-postmortem` macros:

```clojure
(def driver (firefox))
(with-postmortem driver {:dir "/Users/ivan/artifacts"}
  (click driver :non-existing-element))
```

An exception will rise, but in `/Users/ivan/artifacts` there will be two files:

- `firefox-127.0.0.1-4444-2017-03-26-02-45-07.png`: an actual screenshot of the
  browser's page;

- `firefox-127.0.0.1-4444-2017-03-26-02-45-07.html`: an actual browser's HTML
  content.

The filename template is `<browser>-<host>-<port>-<datetime>.ext`.

### Be patient

The main difference between a program and a human is that the first one
operates very fast. It means so fast, that sometimes a browser cannot render new
HTML in time. So after each action you need to put `wait-<something>` function
that just polls a browser checking for a predicate. O just `(wait <seconds>)` if
you don't care about optimization.
