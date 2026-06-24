# Onboarding: Bread CMS for developers new to Clojure

Welcome! This doc is for a developer who knows how to program but has **never
written Clojure**. By the end you should understand what Bread is, the one big
idea its architecture is built on, enough Clojure to *read* the source, and a
concrete path to your first contribution.

You do not need a Clojure course to start. You need to read about ten pages of
this doc and then open `core.cljc`.

> Heads up: Bread describes itself as a **work-in-progress "stable alpha."**
> Some features in the README are aspirational. That's normal — and it's good
> news for a new contributor, because there's real work to do.

---

## 1. What is Bread, in plain terms?

Bread is a **content management system** (think WordPress, but a Clojure
library instead of a PHP app) and, underneath that, a **toolkit for building
your own CMS**.

The problem it's solving: most CMSs hard-code a pipeline — "take a URL, look up
a page in the database, run it through a template, return HTML." If you want to
change a step (add translation, swap the database, cache differently), you're
fighting the framework.

Bread inverts that. The request/response pipeline is **just a list of small
functions you can insert into, reorder, or replace**. The "CMS" you get out of
the box is simply a particular bundle of those functions (Bread calls them
*plugins*). Throw the bundle away and you have a blank, generic web-app engine.
Keep it and you have a batteries-included CMS with i18n, posts, users, auth,
routing, and caching.

Three things Bread aims to be (from the README):

1. A **lightweight core library** for building a totally custom CMS.
2. A **set of plugins** that compose into a CMS with sensible defaults.
3. A **binary** (`clojure -M:cms ...`) that runs the default install.

Distinctive features it's reaching for: design-aware in-place editing (no
separate admin UI), first-class translation/i18n, Datalog queries via Datahike,
and static rendering at write time. The plugin API is deliberately tiny.

---

## 2. The one big idea: the app is a map, and a request is a pipeline of hooks

This is the mental model. Internalize this and the rest of the codebase reads
easily.

### The app is a value

A Bread "app" is **a plain map** (a dictionary). It holds the app's plugins,
configuration, the functions registered for each lifecycle step, and a scratch
area for data. Look at `app` in
[`src/systems/bread/alpha/core.cljc`](../src/systems/bread/alpha/core.cljc):

```clojure
{::plugins    [...]    ; the plugins to load
 ::hooks      {...}    ; map of: lifecycle-step -> [list of functions to run]
 ::expansions []       ; queries to run later
 ::config     {}       ; configuration
 ::data       {}}      ; results accumulate here
```

(`::plugins` is shorthand for a fully-qualified keyword — more on the `::` in
the Clojure primer below. For now: it's just a namespaced dictionary key.)

### A request threads through that map

When an HTTP request comes in, Bread **merges the request into the app map** and
pushes it through a fixed sequence of lifecycle steps. The whole thing is the
`handle` function at the bottom of `core.cljc` — this is the heart of the
system, and it's short:

```clojure
(defn handle [app req]
  (-> app
      (merge req)
      (hook ::request)
      (hook ::route)       ; figure out which "dispatcher" handles this URL
      (hook ::dispatch)    ; turn the dispatcher into queries + data + effects
      (hook ::expand)      ; run the queries, filling in ::data
      (hook ::effects!)    ; run side effects (db writes, etc.)
      (hook ::render)      ; turn data into a response body (HTML)
      (hook ::response)))  ; finalize standard Ring response keys
```

Read that top to bottom: **route → dispatch → expand → effects → render →
response.** Each `(hook ::something ...)` runs every function that any plugin
registered for that step, in priority order, passing the app map through. Plugins
extend Bread by **adding functions to these hook points** — they never edit this
pipeline.

That's the whole architecture. A CMS is a value (a map) transformed by a
sequence of pure-ish steps, where every step is an extension point.

### The vocabulary

You'll see four related concepts. They're all "things plugins register":

| Term | What it is | Where it runs |
|------|-----------|---------------|
| **Hook** | A named lifecycle point (`::route`, `::render`, …) | `handle` |
| **Action** | A function registered to a hook. Receives the app, returns a modified app | via the `action` multimethod in `core.cljc` |
| **Expansion** | A declarative query ("fetch this data") run during `::expand` | the `expand` multimethod |
| **Effect** | A deferred side effect (e.g. a DB write) run during `::effects!` | the `effect` multimethod |

Actions, expansions, and effects are all dispatched by **multimethods** (Clojure's
open polymorphism — explained below). That's *why* the system is so hackable:
adding a new behavior is adding a new `defmethod`, not modifying existing code.

---

## 3. A Clojure primer — only what you'll meet in this repo

Don't try to learn all of Clojure. Learn these eight things and you can read
Bread.

### 3.1 S-expressions: the function comes first

Clojure puts the operator inside the parens, first:

```clojure
(+ 1 2)            ; => 3        ... "1 + 2"
(format "%s!" x)   ; => "x!"     ... format(x)
(get m :key)       ; => value    ... m[:key] / m.get("key")
```

`(f a b)` means "call `f` with `a` and `b`." That's it. Code is just nested lists
of these. When you see deeply nested parens, read **inside-out**: the innermost
call runs first.

### 3.2 Keywords, and namespaced keywords

A **keyword** starts with a colon: `:slug`, `:title`. Think of it as an
interned string used as a map key or an enum value. They're everywhere.

A **namespaced keyword** has a slash: `:post/slug`, `:dispatcher/type`,
`:field/content`. The part before the slash is just a namespace to avoid
collisions — `:post/slug` and `:menu/slug` are different keys. Read `:post/slug`
as "the slug of a post."

`::foo` is shorthand for "a keyword namespaced to *the current file's*
namespace." Inside `core.cljc`, `::data` literally means
`:systems.bread.alpha.core/data`. When you see `::bread/data` in another file,
that's the same key, reached via the `bread` alias. **`::` just saves typing.**

### 3.3 Maps, and immutability

Maps are the workhorse data structure:

```clojure
{:post/slug "hello" :post/status :published}
```

Everything in Bread is a map: the app, a request, a component's metadata, a
plugin, a database entity. There are no classes to learn — just maps with
agreed-upon keys.

Clojure values are **immutable**. `(assoc m :k v)` doesn't change `m`; it returns
a *new* map with `:k` added. This is why the pipeline works: each step takes the
app map and returns a new, slightly-modified app map. Nothing is mutated in
place. You'll see `assoc` (add key), `update` (apply a function to a key),
`get`/`get-in` (read), `merge` (combine maps) constantly.

### 3.4 Functions, and `defn`

```clojure
(defn response
  "Docstring goes here."     ; optional docstring
  [req raw]                  ; parameter list, in a vector
  (merge raw ...))           ; body; last expression is the return value
```

No `return` keyword — the last expression is the result. `defn-` (with a dash)
means a private function.

`fn` makes an anonymous function: `(fn [x] (* x x))`. The shorthand `#(* % %)`
is the same thing, where `%` is the argument.

### 3.5 Destructuring: pulling keys out of a map argument

This looks alien at first but is everywhere in Bread. When a function takes a
map, you can name the keys you want right in the parameter list:

```clojure
(defn greet [{:keys [greeting to]}]   ; pull :greeting and :to out of the arg map
  (format "%s, %s!" greeting to))
```

The **namespaced** version pulls namespaced keys:

```clojure
[{:post/keys [slug fields]}]   ; binds `slug` to :post/slug, `fields` to :post/fields
[{::bread/keys [data dispatcher]}]  ; binds `data` to ::bread/data, etc.
```

So when you see a component like:

```clojure
(defc article-component
  [{:keys [i18n lang] {:post/keys [slug fields]} :article}]
  ...)
```

it means: the argument is a map; bind `i18n` and `lang` from it; and from its
`:article` sub-map, bind `slug` and `fields`. Once you can read this, you can
read the components.

### 3.6 The threading macros `->` and `->>`

`->` ("thread-first") removes nested-paren soup. These two are identical:

```clojure
(hook (hook (merge app req) ::request) ::route)
(-> app (merge req) (hook ::request) (hook ::route))
```

`->` takes the value on the left and **inserts it as the first argument** of each
following form. Read it top-to-bottom as a pipeline: "take `app`, merge `req`
into it, run the `::request` hook, run the `::route` hook." The README's
`(-> app-config defaults/app bread/load bread/handler)` reads the same way.
`->>` is the same but inserts as the *last* argument (used with sequence
functions like `map`/`filter`).

### 3.7 Multimethods: how Bread stays open to extension

This is the single most important Clojure feature for understanding Bread.

A **multimethod** is a function whose implementation is chosen at runtime by a
"dispatch function." You declare it once with `defmulti`, then add cases
anywhere with `defmethod`:

```clojure
;; in core.cljc — "dispatch on the :dispatcher/type value"
(defmulti dispatch (fn [req] (get-in req [::dispatcher :dispatcher/type])))

;; in post.cljc — "here's the case for type ::post=>"
(defmethod dispatch ::post=> [req] ...)

;; in taxon.cljc — "here's the case for type ::taxon"
(defmethod dispatch ::taxon [req] ...)
```

When `dispatch` is called, Clojure looks at `:dispatcher/type` and runs the
matching `defmethod`. The crucial part: **a new file can add a new case without
touching the original.** That's the entire plugin mechanism. The core multimethods,
all defined in `core.cljc`, are:

- `action`  — the function run at a hook point
- `dispatch` — turns a dispatcher into queries/data/effects
- `expand`  — runs one query
- `effect`  — performs one side effect
- `infer-param` — fills in route params

If you want to add a behavior to Bread, you are almost always writing a new
`defmethod` for one of these.

### 3.8 `.cljc`, `.clj`, `.cljs`, and hiccup

- `.clj` = Clojure (runs on the JVM).
- `.cljs` = ClojureScript (compiles to JavaScript, runs in the browser).
- `.cljc` = **cross-platform**; compiles to both. Most of Bread is `.cljc` so the
  same code can run server-side and client-side. You'll occasionally see
  `#?(:clj ... :cljs ...)` reader conditionals choosing platform-specific code.

**Hiccup**: HTML is written as Clojure vectors, not strings.

```clojure
[:p "Hello"]                      ; => <p>Hello</p>
[:a {:href "/x"} "link"]          ; => <a href="/x">link</a>
[:div.card [:h2 "Title"]]         ; => <div class="card"><h2>Title</h2></div>
```

`[:tag {attrs} & children]`. Components return hiccup.

That's the whole primer. Re-skim it once after you've read some source; it'll
click on the second pass.

---

## 4. Guided tour: read the files in this order

Open these in sequence. Don't try to understand everything — aim to recognize
the shapes from the primer.

1. **`README.md`** — the two runnable examples ("hello" and "simple blog") show
   the public API end-to-end. Skim now; revisit after the tour.

2. **`src/systems/bread/alpha/core.cljc`** — *the* file. Read in this order:
   - `app` — the app-map shape.
   - `handle` and `handler` (bottom of file) — the lifecycle pipeline (§2).
   - `hook` — how a lifecycle step runs every registered action in order.
   - the `action`, `expand`, `effect`, `dispatch` multimethod declarations.
   - `load-plugin` / `::load-plugins` — how a plugin's hooks/expansions/effects
     get folded into the app map.
   If you understand this one file, you understand Bread.

3. **`src/systems/bread/alpha/component.cljc`** — the `defc` macro and component
   model. A component is a **function with metadata**. The metadata map can carry:
   - `:query` — a Datalog pull spec: what data this component needs.
   - `:key` — where in `::bread/data` this component's data lands.
   - `:extends` — a parent component to nest inside (layouts).
   - `:content-path` — where in the parent's data the child's content is injected
     (defaults to `[:content]`).
   See `render`, `render-parent`, `query-key`, `component-parent`.

4. **`src/systems/bread/alpha/dispatcher.cljc`** — the bridge between routing and
   components. A **dispatcher** is a map saying "render *this* component, and it
   needs *this* query." The `::dispatch` action (here) calls the `dispatch`
   multimethod, which produces the expansions (queries), data, and effects for
   the request. Note the special case at the top: if the dispatcher is a plain
   function, it short-circuits the whole lifecycle.

5. **`src/systems/bread/alpha/expansion.clj`** — runs the queries the dispatcher
   produced and places results into `::bread/data` (`populate-in`, `get-at`,
   `assoc-at`). This is the `::expand` step.

6. **`src/systems/bread/alpha/route.cljc`** — the `::route` step and the `Router`
   protocol. Maps a URL to a dispatcher; computes params and URI helpers. The
   concrete router lives in a plugin (reitit or bidi).

7. **`src/systems/bread/alpha/post.cljc`** and **`thing.cljc`** — the content
   model. A **Thing** is the generic entity (it has a slug, can have ancestors/
   children — a tree). A **Post** is a Thing specialized for content (type,
   status, translatable fields). These define the `::post=>`, `::page=>`,
   `::by-slug*=>` dispatcher methods.

8. **`src/systems/bread/alpha/i18n.cljc`** — translation. Strings and fields carry
   a `:lang`; the i18n layer filters queries by the request's language. This is a
   first-class concern, not an add-on, so it's worth seeing early.

9. **`src/systems/bread/alpha/defaults.cljc`** — `plugins` / `site-plugin`. This is
   the "batteries" bundle: it wires together db, i18n, routes, posts, users,
   components, etc. into the default CMS. Reading it shows you how all the pieces
   compose.

10. **`plugins/`** — concrete implementations of the abstractions:
    - `plugins/datahike/` — the `TemporalDatabase` protocol from `database.cljc`,
      implemented on Datahike (a Datalog database with history/time-travel).
    - `plugins/reitit/` (and `bidi/`) — the `Router` protocol implemented.
    - `plugins/rum/` — renders hiccup to an HTML string (`::render`).
    - `plugins/markdown/` — load posts from markdown files instead of the db.
    - `plugins/auth/` — sessions, password hashing (buddy), OTP/2FA, signup,
      invitations, password reset.
    - `plugins/email/` — transactional email via postal.

11. **`NOTES.md`** — the maintainers' working notes: native-image build status,
    the HTML cache invalidation design (txs → attributes → routes → sitemap), and
    Marx (the in-browser editing layer) plans. Useful for "why is this here?"

12. **`cms/core/src/systems/bread/alpha/cms/main.cljc`** — the actual runnable
    binary: an Integrant system that reads config, connects the db, and starts an
    http-kit server. The rich `(comment ...)` block near the bottom is the
    maintainers' REPL playground — it's the fastest way to see how the system is
    started and poked at.

---

## 5. Running it locally

You need the **Clojure CLI** (`clojure` / `clj`) and a JDK. (The repo also has a
`flake.nix` if you use Nix, and a `bb.edn` for [Babashka](https://babashka.org/)
tasks.)

The aliases live in `deps.edn`; the comments there are authoritative. The two you
care about:

### Run the test suite

```bash
clojure -M:test:cms -m kaocha.runner
```

Tests use `clojure.test` and the **Kaocha** runner. They live under
`test/core/...` and `test/cms/...`, one `*_test.clj` per namespace (e.g.
`component_test.clj`, `dispatcher_test.clj`). Start here — running the tests
confirms your toolchain works, and the tests are some of the clearest
documentation of how each piece behaves.

### Run the full CMS binary

```bash
clojure -M:cms -m systems.bread.alpha.cms.main
```

This starts the default install (http-kit server, Datahike db, reitit routes,
auth, etc.). Note the dev config in `dev/main.edn` expects an `AUTH_SECRET_KEY`
environment variable (and SMTP_* vars if you exercise email), so the cleanest
first run is the REPL workflow below, where you control config.

### The REPL is the real workflow (this is the Clojure way)

Clojure development is **interactive**: you start a long-lived REPL, load
namespaces, and evaluate expressions against a live system instead of restarting
a process. Start one with the CMS deps on the classpath:

```bash
clojure -M:cms       # or :test:cms to also have the test deps loaded
```

Then, from your editor's REPL or the prompt, the dev cycle (taken straight from
the `(comment ...)` block in `cms/main.cljc`) is:

```clojure
(require '[systems.bread.alpha.cms.main :as main])
(require '[aero.core :as aero])

;; start/restart the whole system from the dev config:
(main/restart! (aero/read-config "dev/main.edn"))

;; inspect the running system:
(deref main/system)

;; stop it:
(main/stop!)
```

You'll need `AUTH_SECRET_KEY` set in the environment first. If you just want to
explore the *library* (no server), skip all this and play with the README's
"hello" example in the REPL — it needs only an in-memory Datahike db.

> Tip for newcomers: editor REPL integration (Calva for VS Code, CIDER for Emacs,
> Cursive for IntelliJ) makes this dramatically nicer than the bare terminal —
> you evaluate a form with a keystroke and see the result inline.

---

## 6. Making your first contribution

### How to go from "I want to change X" to the right file

Use the lifecycle as your map. Ask *which step* your change belongs to:

| I want to change… | Lifecycle step | Start in… |
|-------------------|----------------|-----------|
| How a URL maps to content | `::route` | `route.cljc` + `plugins/reitit/` |
| Which component renders, or what it queries | `::dispatch` | `dispatcher.cljc`, `post.cljc`, `thing.cljc`, `taxon.cljc` |
| What HTML a page produces | `::render` | the relevant `defc` component; `plugins/rum/` |
| How data is fetched/shaped | `::expand` | `expansion.clj`, `internal/query_inference.cljc` |
| Translation behavior | `::expand` | `i18n.cljc` |
| Login / sessions / signup | (auth hooks) | `plugins/auth/` |
| Database engine behavior | (protocol impl) | `database.cljc` + `plugins/datahike/` |
| What the default install includes | (plugin wiring) | `defaults.cljc` |

Then find the relevant `defmethod` (for `action`/`dispatch`/`expand`/`effect`) or
`defc` and read its neighbors. The corresponding `*_test.clj` shows you the
expected inputs and outputs — read it before and after you change anything.

### Good first issues

- **The README is partly aspirational.** Pick one small example from it, run it,
  and fix it (or fix the README) where reality diverges. High value, low risk,
  and it forces you to learn the public API.
- **Tests as documentation.** Add a test that pins down behavior you had to
  reverse-engineer while reading. Easy to get right, genuinely useful.
- **Grep the codebase for `TODO`** (`bb todo` runs exactly this) and pick a small
  one near code you've already read.
- **A new dispatcher or expansion.** Once `dispatcher.cljc` makes sense, adding a
  new `defmethod dispatch ::your-type=>` (with a test) is a self-contained,
  well-scoped change that doesn't touch existing code.

### Workflow

1. Branch off the default branch.
2. Make the change; keep the diff small.
3. `clojure -M:test:cms -m kaocha.runner` until green.
4. Follow the surrounding code's style — match the existing naming, the
   `::namespaced` keyword conventions, and comment density. Bread leans on
   namespaced keywords heavily; mirror that.

---

## 7. The mental model, one more time

- A Bread **app is a map.**
- A **request threads through a fixed pipeline** of lifecycle steps
  (`route → dispatch → expand → effects! → render → response`), each step
  returning a new app map.
- **Plugins extend Bread by registering functions** (actions / expansions /
  effects) at those steps, almost always as a new `defmethod` on one of the core
  multimethods — never by editing the pipeline.
- **Components** are functions-with-metadata that declare their data needs
  (`:query`) and return **hiccup** HTML.
- **Multimethods + immutable maps** are what make the whole thing open and
  hackable.

Read `core.cljc`, run the tests, poke the README examples in a REPL, and you're
oriented. Welcome aboard.
