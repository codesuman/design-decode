The “64-bit ID” you keep seeing (for example in Snowflake ID used by Twitter) is not arbitrary, but it’s also not a strict rule. It’s a practical engineering sweet spot.

Let’s break down why 64 bits became popular.

---

## 1. First: What does “64-bit ID” actually mean?

A 64-bit number simply means:

```
2^64 possible values
```

That equals:

```
18,446,744,073,709,551,616
≈ 18 quintillion
```

So a 64-bit ID gives **18 quintillion unique numbers**.

For most systems, that’s effectively infinite.

## 2. Why not 32 bits?

Because it’s far too small.

```
2^32 = 4,294,967,296
≈ 4 billion
```

That sounds big, but for modern systems it’s tiny.

Examples:

* large websites generate billions of IDs
* logs
* transactions
* messages
* events

A busy system can burn through 4B IDs surprisingly fast.

So 32-bit IDs are usually not future-proof.

## 3. Why not 128 bits then?

We actually do have 128-bit IDs.

Example:

Universally Unique Identifier

UUID size:

```
2^128
≈ 340 undecillion
```

Ridiculously large.

But there are downsides.

Storage overhead

| ID Type | Size |
|---------|------|
| 32-bit | 4 bytes |
| 64-bit | 8 bytes |
| 128-bit | 16 bytes |

If you store billions of rows:

8 bytes vs 16 bytes matters

especially in indexes

Indexes grow faster and cache efficiency drops.

## 4. 64-bit fits perfectly in CPUs

Modern processors are 64-bit architectures.

Meaning:

* registers are 64 bits
* arithmetic is optimized for 64-bit integers
* databases index them efficiently

So 64-bit integers are basically the native fast path for computers.

That’s a big reason.

## 5. It allows nice structured ID designs

Systems like Snowflake divide 64 bits into sections.

Example layout:

```
| timestamp | machine id | sequence |
```

Typical split:

```
41 bits  timestamp
10 bits  machine id
12 bits  sequence
```

This allows:

* chronological ordering
* distributed generation
* no collisions

All inside one **64-bit integer.**

That’s elegant engineering.

## 6. Why 64 bits works beautifully with Base62

If you encode a 64-bit number into Base62:

```
62^11 ≈ 5.2e19
```

So a 64-bit number fits within about 11 Base62 characters.

That gives URLs like:

```
https://sho.rt/aZ91kLxPq
```

Short enough, globally unique.

Perfect for URL shorteners.

## 7. The real answer: It’s a trade-off sweet spot

64-bit hits a very good balance:

| Factor | Result |
|--------|--------|
| Space | Extremely large |
| Storage | Small (8 bytes) |
| CPU efficiency | Native |
| Index performance | Good |
| Distributed ID design | Easy |

That’s why it became the industry default.

Important Insight

There is no law that says IDs must be 64 bits.

You can use:

48 bits

96 bits

128 bits

even 256 bits

But engineers choose sizes that balance:

storage

performance

future capacity

implementation simplicity

64 bits happens to sit right in that sweet spot.

A Question to Push Your System Design Thinking

Suppose you run a global URL shortener generating:

100 million URLs per day

How many years would it take to exhaust a 64-bit ID space?

Do the rough math. The answer gives great intuition about why engineers feel comfortable with 64-bit IDs.


## Base64 v/s MD5 v/s SHA-256

| Feature           | Base64   | MD5             | SHA-256         |
| ----------------- | -------- | --------------- | --------------- |
| Type              | Encoding | Hash            | Hash            |
| Reversible        | ✅ Yes    | ❌ No            | ❌ No            |
| Output length     | Variable | Fixed (128-bit) | Fixed (256-bit) |
| Collision risk    | N/A      | High            | Very low        |
| Security          | ❌ None   | ❌ Broken        | ✅ Strong        |
| URL shortener fit | ❌ No     | ⚠️ Risky        | ⚠️ Overkill     |
