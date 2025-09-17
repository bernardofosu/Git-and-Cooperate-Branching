🛠️ **Git Plumbing & Storage (Printable Note)**

---

## 🧱 What it really is

Git stores everything (commits, trees, blobs, tags) in a **content‑addressable object database** inside `.git/`. Objects live either as:

* **Loose objects** → individual compressed files under `.git/objects/aa/bb…`
* **Packfiles** → big containers with many objects + deltas under `.git/objects/pack/`

This design makes Git **fast, verifiable, and space‑efficient**.

---

### 🔑 Key points

* 🧾 **Content‑addressed**: object ID = hash of `type + size + content`. Any byte change → new ID.
* 📦 **Loose objects**: one zlib‑compressed file per object (`.git/objects/<2-hex>/<38-hex>`).
* 📚 **Packfiles**: `.pack` + `.idx` pair storing many objects, often as **deltas** against similar ones; speeds up storage & transfer.
* 🧮 **Delta compression**: store only *differences* from a base object (useful for similar versions of files/trees).
* ⚡ **Bitmaps & MIDX**: reachability **bitmaps** and **multi‑pack index** (MIDX) accelerate clones/fetches and lookups across multiple packs.
* 🧹 **GC (garbage collection)**: consolidates objects into packs, removes **unreachable** ones after grace periods.

---

## 🧪 Shapes of storage

### 1) Loose object layout

```
.git/
  objects/
    23/
      52c66af632f8e9eddc154fcd48cd14bcd8d045  # zlib file for object 2352c6...
```

* File contains zlib of: `"blob <size>\0<bytes>"` (or tree/commit/tag accordingly).

### 2) Packfile layout

```
.git/
  objects/
    pack/
      pack-<id>.pack   # data (bases + deltas)
      pack-<id>.idx    # index: offsets → object IDs
      pack-<id>.bitmap # optional reachability bitmap (if enabled)
```

* **Deltas** can be **ofs‑delta** (offset‑based) or **ref‑delta** (by base ID).
* Network transfers may use **thin packs** (referencing a base you already have); Git fixes these on receive.

---

## 💬 Q\&A

* **Why packs if loose works?**
  Packs reduce **disk space** and make **fetch/push/clone** faster by shipping one compact file.
* **Do packs change object IDs?**
  No. Packing changes *how* bytes are stored, not the object identity.
* **What is GC actually doing?**
  It repacks objects, prunes unreachable ones (respecting reflog/expiry), cleans cruft.
* **What keeps my old commits from vanishing?**
  **Reflog** retains references to prior states for a period; GC won’t prune objects still reachable from any ref/reflog.

---

## 🧰 Handy commands

```bash
# Count loose objects and disk usage (human readable)
git count-objects -vH

# Show how an object is stored / print raw object
git cat-file -t <id>     # type: blob/tree/commit/tag
git cat-file -s <id>     # size
git cat-file -p <id>     # pretty print (decompress)

# Pack & maintenance (be cautious on huge repos)
git gc                   # run garbage collection
git gc --aggressive      # deeper delta search (slower, sometimes smaller)
git repack -Ad           # one big pack, drop redundant packs

# Verify integrity
git fsck                 # validate object graph

# Inspect packs
ls .git/objects/pack/*.pack
git verify-pack -v .git/objects/pack/pack-<id>.pack

# Multi-pack index and bitmaps (advanced)
git multi-pack-index write
```

---

## ⚠️ Gotchas & safety

* 🧯 **Don’t manually delete** files in `.git/objects/` or `.git/objects/pack/`.
* ⏳ **Pruning risk**: `git gc --prune=now` can delete unreachable objects immediately; prefer default grace periods.
* 🪝 **Reflog expiry**: old entries expire; extend with `git reflog expire --expire=180.days --all` if you need longer history.
* 🌊 **Shallow/partial clones**: storage differs (promisor packs, shallow info); some operations may fetch on demand.
* 🔐 **Corruption detection**: hash mismatches or fsck errors indicate data issues; back up before repair.

---

## 👶 Layman explainer

Think of Git’s storage as a **warehouse**:

* **Loose objects** = individual **boxes** on shelves (simple, many items).
* **Packfiles** = **pallets** wrapping many related boxes tightly (compact, efficient shipping).
* The **index file (.idx)** is the **pallet’s catalog**, so you can find a box quickly.
* **Bitmaps** are a **map** of which pallets contain the stuff reachable from a given starting point.
* **GC** is the **warehouse cleanup**: repack pallets neatly and recycle boxes nobody points to anymore.

---

## 🧭 Lifecycle example

1. You commit a lot → many **loose objects** appear.
2. Maintenance runs (**gc**) → objects consolidated into a **pack** with deltas.
3. You fetch → server sends a **thin pack** of only what you’re missing.
4. Over time → multiple packs; write a **MIDX** and bitmaps for speed.
5. Old, unreachable objects → **pruned** after reflog expiry.

---

## 🧠 One‑liners

* **Loose vs Pack**: separate zlib files vs one compact container with deltas + index.
* **GC**: repack + prune unreachable, respecting reflog/expiry.
* **Speed & size**: content‑addressing + delta compression + bitmaps = fast, space‑efficient Git.
