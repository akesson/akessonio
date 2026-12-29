+++
title = "How Rust signals pretend to be global"
date = 2026-08-27
description = "Tracing a signal from creation to disposal in Dioxus and Leptos: where the value lives, what the Copy handle holds, and the integer that catches stale handles."
[extra]
# Table directives below are measured by the blog-tables skill (re-run it after
# editing any table). No-ops under vanilla zola; CI builds with zola-plus, which
# renders them.
responsive_tables = true
+++

*AI assisted with writing this article. The claims were checked against the
published code of Dioxus 0.7.9 and Leptos 0.8.20, and the less obvious ones were
also tested with small programs.*

In Dioxus you can write this:

```rust
let mut count = use_signal(|| 0);
rsx! { button { onclick: move |_| count += 1, "{count}" } }
```

And in Leptos this:

```rust
let count = RwSignal::new(0);
view! { <button on:click=move |_| *count.write() += 1>{count}</button> }
```

The closure takes `count` by move, and the view still uses it afterwards. Ten
more closures could take it too, because the signal is `Copy`. It is `Copy` for
any `T`, including types that aren't even `Clone`. There is no `Rc` in sight and
no lifetime.

It works because **the signal you hold is only a small handle.** The value lives
somewhere else, and the handle says where to look. The handle also carries an
integer that tells the framework when the value it pointed to is gone. Dioxus and
Leptos both work this way. They differ in where the value lives, what happens
when a signal changes, and which threads may touch it.

I care about this because I built
[reactive-signals](https://github.com/akesson/reactive-signals), an experimental
reactive core. Leptos at the time had five reactivity constructs, `signal`,
`memo`, `effect`, `resource` and `selector`, and I kept having to read the
runtime code to understand how each one worked. I came away thinking that
everything lives in a `thread_local!` runtime. When I went back to check that
against today's frameworks, half of it had moved.

## Dioxus: leaked slots and a generation counter

### Birth

`use_signal(|| 0)` creates the signal on the first render. The value is wrapped
together with its list of subscribers:

```rust
pub struct SignalData<T> {
    pub(crate) subscribers: Arc<Mutex<HashSet<ReactiveContext>>>,
    pub(crate) value: T,
}
```

Dioxus stores this in a slot, and there is no central map of slots. Each one is a
separate heap allocation that is **leaked** on purpose, so that a `&'static`
reference to it is always valid:

```rust
// generational-box: take a recycled slot, or leak a new one
None => {
    let storage: &'static Self = &*Box::leak(Box::new(Self { .. }));
    ...
}
```

Recycled slots come from a `thread_local!` free list. A signal uses two slots. One
holds the data, and the other holds a reference to it. The indirection lets Dioxus
point an existing signal at different data later.

The handle is a pointer to the reference slot plus the guard integer:

```rust
pub struct GenerationalPointer<S = UnsyncStorage> {
    storage: &'static S,                 // which slot
    location: GenerationalLocation,      // { generation: NonZeroU64 }
}
```

A `Signal` also remembers the ID of the scope that created it. All of these are
`Copy`, whatever `T` is, so the signal is too.

The slot stores its own generation number, and a read only succeeds if the two
numbers match.

<figure>
<svg viewBox="0 0 720 330" role="img" aria-label="Two panels. Left: a live Dioxus signal handle with generation 7 points at a leaked reference slot whose generation is also 7, which points at the data slot, so the borrow succeeds. Right: after the owning scope died, the reference slot has generation 8 and is back on the free list. The old handle still carries 7, so the read fails with ValueDroppedError." style="display:block;margin:0 auto;width:100%;height:auto;max-width:720px;font-family:inherit">
<title>The generation counter turning use-after-free into an error</title>
<defs><marker id="sg-arrow" markerWidth="8" markerHeight="8" refX="5" refY="3" orient="auto"><path d="M0 0 L6 3 L0 6 z" fill="currentColor" fill-opacity="0.6"/></marker></defs>
<text x="20" y="24" fill="currentColor" font-size="13" opacity="0.6">while the scope is alive</text>
<text x="380" y="24" fill="currentColor" font-size="13" opacity="0.6">after the scope died</text>
<g stroke="currentColor" stroke-opacity="0.12" stroke-width="1"><line x1="360" y1="12" x2="360" y2="318"/></g>
<!-- left panel: handle -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="20" y="48" width="150" height="66" rx="6" fill="currentColor" fill-opacity="0.07"/>
</g>
<text x="95" y="70" fill="currentColor" font-size="13" text-anchor="middle">Signal (Copy)</text>
<text x="95" y="92" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">ptr · gen: 7</text>
<!-- left panel: slot -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="60" y="150" width="230" height="56" rx="6" fill="currentColor" fill-opacity="0.05"/>
<rect x="60" y="250" width="230" height="60" rx="6" fill="currentColor" fill-opacity="0.05"/>
</g>
<text x="175" y="172" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">reference slot (leaked)</text>
<text x="175" y="194" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">gen: 7</text>
<text x="175" y="274" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">data slot (leaked)</text>
<text x="175" y="296" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">SignalData { value, subs }</text>
<line x1="175" y1="206" x2="175" y2="247" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" marker-end="url(#sg-arrow)"/>
<line x1="95" y1="114" x2="125" y2="147" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" marker-end="url(#sg-arrow)"/>
<text x="150" y="136" fill="var(--accent,#91bce6)" font-size="13">7 == 7 → borrow ok</text>
<!-- right panel: handle -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="390" y="48" width="150" height="66" rx="6" fill="currentColor" fill-opacity="0.07"/>
</g>
<text x="465" y="70" fill="currentColor" font-size="13" text-anchor="middle">stale Signal copy</text>
<text x="465" y="92" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">ptr · gen: 7</text>
<!-- right panel: slot -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="430" y="150" width="230" height="56" rx="6" fill="currentColor" fill-opacity="0.05"/>
<rect x="430" y="250" width="230" height="60" rx="6" fill="currentColor" fill-opacity="0.05"/>
</g>
<text x="545" y="172" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">same slot, back on the free list</text>
<text x="545" y="194" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">gen: 8</text>
<text x="545" y="274" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">data slot, also recycled</text>
<text x="545" y="296" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">value dropped</text>
<line x1="465" y1="114" x2="495" y2="147" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#sg-arrow)"/>
<text x="520" y="136" fill="currentColor" font-size="13">7 ≠ 8 → ValueDroppedError</text>
</svg>
<figcaption>The Dioxus guard is one <code>NonZeroU64</code> in the handle and one in the slot. The slot's number goes up when the signal dies, so every old copy of the handle gets an error instead of another signal's value.</figcaption>
</figure>

### Reads and subscriptions

`count()` and `count.read()` do two things. First they borrow the value, which
means following the pointer and comparing generations. If the generations differ,
`try_read()` returns an error and `read()` panics. In a debug build the error
names the line that created the signal.

Then the read subscribes whoever is asking:

```rust
if let Some(reactive_context) = ReactiveContext::current() {
    reactive_context.subscribe(inner.subscribers.clone());
}
```

`ReactiveContext::current()` looks at the top of a `thread_local!` **stack**.
Before Dioxus renders a component, or runs a `use_effect` or `use_memo` closure,
it pushes that closure's context onto the stack. Any read inside registers the
context with the signal and the signal with the context. That is how Dioxus
knows what to run again. `peek()` is the same read without the subscribe step.

<figure>
<svg viewBox="0 0 720 290" role="img" aria-label="Three boxes. Left: the thread-local stack holding the currently running reactive context, pushed there before the closure runs. Middle: the tracked closure calling count(). Right: the signal's slot with its value and subscriber set. Arrow one shows the context being installed before the run, arrow two shows the read reaching the slot, and a pair of arrows underneath shows step three: the context and the signal each record the other." style="display:block;margin:0 auto;width:100%;height:auto;max-width:720px;font-family:inherit">
<title>Auto-subscription: a thread-local observer plus one read</title>
<defs><marker id="ob-arrow" markerWidth="8" markerHeight="8" refX="5" refY="3" orient="auto"><path d="M0 0 L6 3 L0 6 z" fill="currentColor" fill-opacity="0.6"/></marker></defs>
<!-- box A: thread_local stack -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="20" y="70" width="190" height="96" rx="6" fill="currentColor" fill-opacity="0.05"/>
</g>
<text x="115" y="94" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">thread_local! stack</text>
<rect x="40" y="108" width="150" height="30" fill="var(--accent,#91bce6)" fill-opacity="0.18" stroke="var(--accent,#91bce6)"/>
<text x="115" y="128" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">effect ctx</text>
<text x="115" y="156" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">current observer</text>
<!-- box B: closure -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="280" y="70" width="180" height="96" rx="6" fill="currentColor" fill-opacity="0.07"/>
</g>
<text x="370" y="100" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">the tracked closure</text>
<text x="370" y="128" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">move || count() + 1</text>
<!-- box C: signal slot -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="530" y="70" width="170" height="96" rx="6" fill="currentColor" fill-opacity="0.05"/>
</g>
<text x="615" y="94" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">count's slot</text>
<text x="615" y="122" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">value</text>
<text x="615" y="146" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">subscribers</text>
<!-- arrows 1 and 2 -->
<line x1="210" y1="112" x2="278" y2="112" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" marker-end="url(#ob-arrow)"/>
<text x="244" y="60" fill="var(--accent,#91bce6)" font-size="12" text-anchor="middle">1 · pushed</text>
<text x="244" y="76" fill="var(--accent,#91bce6)" font-size="12" text-anchor="middle">before the run</text>
<line x1="460" y1="112" x2="528" y2="112" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" marker-end="url(#ob-arrow)"/>
<text x="494" y="60" fill="var(--accent,#91bce6)" font-size="12" text-anchor="middle">2 · count()</text>
<text x="494" y="76" fill="var(--accent,#91bce6)" font-size="12" text-anchor="middle">reads the slot</text>
<!-- arrows 3: bidirectional registration -->
<path d="M 600 166 Q 360 260 130 172" fill="none" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" marker-end="url(#ob-arrow)"/>
<path d="M 145 182 Q 375 274 610 176" fill="none" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" marker-end="url(#ob-arrow)"/>
<text x="370" y="252" fill="var(--accent,#91bce6)" font-size="12" text-anchor="middle">3 · each records the other:</text>
<text x="370" y="268" fill="var(--accent,#91bce6)" font-size="12" text-anchor="middle">ctx into subscribers · signal into the ctx's sources</text>
</svg>
<figcaption>Dependency tracking in both frameworks. Put an observer in a <code>thread_local!</code>, run the closure, and let every read register both ways. Leptos holds a single observer instead of a stack.</figcaption>
</figure>

Two things follow. A read outside any reactive context subscribes nothing, and
Dioxus doesn't tell you. Subscriptions are also rebuilt on every run, because the
context clears its old ones first. So `if a() { b() }` only depends on `b` after
runs where `a` was true.

### Writes and death

`count += 1` takes a write guard. When the guard is dropped it releases the
borrow and then notifies the subscribers. For a component, that means it is
queued to render again, parents before children. Effects and memos have contexts
of their own, so they can run again without their component. A memo compares its
new result with the old one and only notifies its readers if they differ.

When the component unmounts, its hooks are dropped in reverse order. Then its
`Owner` goes through every signal it holds, bumps the generation and puts the
slots back on the free list. The value is dropped and its memory is freed. The
empty slots stay until the process exits, so their number never goes down.

You can still create a stale handle, by passing a signal up to a parent that
outlives the component that created it. Dioxus logs a warning when it sees a
signal used outside its owner's part of the tree.

## Leptos: an `Arc` in a global map

### Birth

Leptos 0.8 builds its handle from different parts. The underlying signal is
reference counted and thread-safe:

```rust
pub struct ArcRwSignal<T> {
    pub(crate) value: Arc<RwLock<T>>,
    pub(crate) inner: Arc<RwLock<SubscriberSet>>,
}
```

`ArcRwSignal` holds two `Arc`s, so it is `Clone` but not `Copy`. To get a `Copy`
version, Leptos puts the whole `ArcRwSignal` in an arena:

```rust
pub type ArenaMap = SlotMap<NodeId, Box<dyn Any + Send + Sync>>;

static MAP: OnceLock<RwLock<ArenaMap>> = OnceLock::new();
```

This is where my old picture was wrong. The arena is a **static for the whole
process**, not a `thread_local!`. Every thread shares one map behind one `RwLock`.
The handle is a key into that map:

```rust
pub struct RwSignal<T, S = SyncStorage> {
    inner: ArenaItem<ArcRwSignal<T>, S>,  // wraps a NodeId
}
```

The guard integer is here too, inside the key. Slotmap keys have a version. When
an entry is removed and its place is reused, the new key gets a new version, and
the old `NodeId` no longer matches.

<figure>
<svg viewBox="0 0 720 320" role="img" aria-label="A Leptos read has two layers. The Copy handle holds a versioned NodeId. Step one locks the process-global static map and looks the key up in the slotmap, which is also where a disposed signal is detected. Step two clones the ArcRwSignal found there and locks its own RwLock to reach the value. The subscriber set hangs off the same Arc pair." style="display:block;margin:0 auto;width:100%;height:auto;max-width:720px;font-family:inherit">
<title>How Leptos reads a signal</title>
<defs><marker id="lp-arrow" markerWidth="8" markerHeight="8" refX="5" refY="3" orient="auto"><path d="M0 0 L6 3 L0 6 z" fill="currentColor" fill-opacity="0.6"/></marker></defs>
<!-- handle -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="20" y="120" width="170" height="70" rx="6" fill="currentColor" fill-opacity="0.07"/>
</g>
<text x="105" y="144" fill="currentColor" font-size="13" text-anchor="middle">RwSignal (Copy)</text>
<text x="105" y="168" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">NodeId k5 v3</text>
<!-- arena -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="250" y="60" width="220" height="200" rx="6" fill="currentColor" fill-opacity="0.04"/>
</g>
<text x="360" y="84" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">static MAP, one per process</text>
<text x="360" y="102" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle" font-family="monospace">RwLock&lt;SlotMap&gt;</text>
<g font-family="monospace" font-size="12">
<rect x="270" y="116" width="180" height="26" fill="currentColor" fill-opacity="0.05" stroke="currentColor" stroke-opacity="0.3"/>
<text x="280" y="134" fill="currentColor" opacity="0.55">k2 v1 · Box&lt;dyn Any&gt;</text>
<rect x="270" y="148" width="180" height="26" fill="var(--accent,#91bce6)" fill-opacity="0.18" stroke="var(--accent,#91bce6)"/>
<text x="280" y="166" fill="currentColor">k5 v3 · ArcRwSignal</text>
<rect x="270" y="180" width="180" height="26" fill="currentColor" fill-opacity="0.05" stroke="currentColor" stroke-opacity="0.3"/>
<text x="280" y="198" fill="currentColor" opacity="0.55">k9 v1 · Box&lt;dyn Any&gt;</text>
</g>
<text x="360" y="242" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">missing / wrong version = disposed</text>
<!-- arcs -->
<g stroke="currentColor" stroke-opacity="0.6" fill="none">
<rect x="530" y="90" width="170" height="60" rx="6" fill="currentColor" fill-opacity="0.07"/>
<rect x="530" y="180" width="170" height="60" rx="6" fill="currentColor" fill-opacity="0.07"/>
</g>
<text x="615" y="114" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">Arc&lt;RwLock&lt;T&gt;&gt;</text>
<text x="615" y="134" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">the value</text>
<text x="615" y="204" fill="currentColor" font-size="13" text-anchor="middle" font-family="monospace">Arc&lt;RwLock&lt;Subs&gt;&gt;</text>
<text x="615" y="224" fill="currentColor" font-size="12" opacity="0.6" text-anchor="middle">the graph edges</text>
<!-- arrows -->
<line x1="190" y1="155" x2="248" y2="160" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" marker-end="url(#lp-arrow)"/>
<line x1="470" y1="150" x2="528" y2="122" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" marker-end="url(#lp-arrow)"/>
<line x1="470" y1="172" x2="528" y2="204" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5" marker-end="url(#lp-arrow)"/>
<text x="105" y="108" text-anchor="middle" fill="var(--accent,#91bce6)" font-size="12">1 · lock, look up</text>
<text x="615" y="78" text-anchor="middle" fill="var(--accent,#91bce6)" font-size="12">2 · clone Arc, lock</text>
</svg>
<figcaption>An untracked Leptos read. The lookup in the global map also tells Leptos if the signal was disposed. After that it takes the signal's own lock. The version in the key is the guard integer.</figcaption>
</figure>

### Reads

`count.get()` does the same two things as Dioxus, but it subscribes first.
`track()` checks a `thread_local!` slot for the current observer, meaning the
effect or memo that is running. If there is one, the signal goes into the
observer's list of sources and the observer goes into the signal's set of
subscribers. Leptos puts the previous observer back when a run ends, even if it
panics. `get_untracked()` skips this step.

Dioxus and Leptos differ when there is no observer. Dioxus says nothing. A Leptos
debug build in the browser logs a warning that names the line and suggests the
usual cause, a value in `view!` that should have been a closure.

Then comes the value. Leptos locks the global map for reading, looks up the
`NodeId`, clones the `ArcRwSignal` it finds and locks that signal's own `RwLock`.
If the signal has been disposed, the lookup finds nothing.

That makes two locks for an untracked read. Subscribing costs more. When I
counted, one `get()` inside a memo locked the global map four times, because each
step looks the signal up again. They are read locks, so readers don't block each
other.

In return, signals can cross threads as long as the value is `Send + Sync`. For
values that aren't, `signal_local` gives you a handle that you can still send to
another thread, but reading it there panics. The default Dioxus `Signal` can't be
sent at all, and `SyncSignal` is the version that can.

### Writes and death

A Leptos write also notifies when its guard is dropped, after the lock is
released. What happens next is different. Leptos walks its dependency graph and
marks direct subscribers `Dirty` and the ones further away `Check`. No memo
recomputes yet. It happens when an effect wakes up or something reads the memo.
A `Check` node then asks its sources whether they changed. If a memo recomputes
and gets an equal value, it answers no, and the effects behind it don't run.

Signals die with their `Owner`. Owners form a tree, and disposing of one removes
its signals from the global map. The value is freed when the last `Arc` to it is
gone. As in Dioxus, the emptied slot stays in the map to be reused. After that,
`try_get()` on an old handle returns `None`, and `get()` panics. A debug build
names the line that created the signal.

### Creating a signal without an owner

Both frameworks find the owner through a `thread_local!`, so there may not be one.
They handle that differently.

In Dioxus the owner is the current component scope, and it comes from the current
runtime. If there is no runtime, `Signal::new` panics. In Leptos the signal is
created anyway. No owner will ever clean it up, so it stays in the global map
unless you call `dispose()` yourself.

## What is still thread-local

My old picture did fit the Leptos I first read, version 0.2. It had a
`thread_local!` `Runtime` that held slotmaps of everything, and a handle was a
`(RuntimeId, NodeId)` pair. Those were plain IDs, so the compiler let you send
them to another thread. On the server, using one there panicked, because that
thread didn't have the runtime.

Leptos 0.7 replaced that storage. This is what each framework keeps where today:

<!-- reflow: 37rem width 48rem -->

| | Dioxus 0.7 | Leptos 0.8 |
| --- | --- | --- |
| values | leaked slots, with a free list per thread | one locked map for the whole process |
| who is reading | `thread_local!` stack of contexts | `thread_local!` observer |
| current owner | `thread_local!` runtime, panics if missing | `thread_local!` owner, leaks if missing |
| guard integer | generation, stored in the slot | version, part of the map key |

Both keep the observer and the owner thread-local. The storage is where they
split. A Dioxus `Signal` contains a reference to a slot built on `RefCell`, so
sending it to another thread is a compile error. Leptos allows it, and pays with
locks on every read.

Leptos has an opt-in feature for servers, `sandboxed-arenas`, that brings some
thread-locality back. Each request can then have its own arena, and Leptos
installs the right one before polling the request's future.

## What I take from this

Both frameworks make the same four choices:

1. The handle only says where to look, which is why it can be `Copy`. Every
   access pays for the lookup.
2. An integer in the handle turns a use-after-free into a clean error.
3. A thread-local observer makes dependency tracking automatic. The price is that
   a read in the wrong place subscribes nothing.
4. A tree of owners decides when signals die.

They disagree on two things. In Dioxus a signal read in a component makes that
whole component render again, while Leptos updates only the effects that read it.
And Dioxus keeps signals on one thread at compile time, while Leptos uses locks.

My own reactive-signals is closer to Leptos 0.2 than to either of these. Its
storage is thread-local, and you pass the scope yourself, as Leptos 0.2 made you
do with `cx`. That is more to type, but you can't create a signal without an
owner. What it does differently is equality. In Dioxus and Leptos, memos stop an
unchanged value from spreading. In reactive-signals every signal does that if its
type implements `PartialEq`.

It also lacks the guard integer this article is about. Its handles are plain
indexes, so this can happen:

```rust
let stale = signal!(scope_a, 111);
scope_a.discard();
let other = signal!(scope_b, 222); // scope_b reuses scope_a's place
stale.get();                       // 222
```

The types match, so nothing complains and you read someone else's signal. Dioxus
and Leptos both turn that into an error. reactive-signals is an experiment, so
don't put it in production.

---

*Versions read: Dioxus 0.7.9 (`dioxus-signals`, `dioxus-core` and
`generational-box`), Leptos 0.8.20 (`reactive_graph` 0.2.14) and
`leptos_reactive` 0.2.5 for old Leptos. Struct definitions are shortened, without
debug-only fields. Release builds leave out the line that created a signal. To
keep it, enable both `debug_ownership` and `debug_borrows` on `generational-box`
for Dioxus, or build Leptos with `--cfg leptos_debuginfo`.*
