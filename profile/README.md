<h1 align="center">🐎 Bitcoin Derby</h1>

<p align="center">
  <b>A crypto horse-racing game where the horses are Bitcoin Ordinals — and the races are provably fair on Starknet.</b>
</p>

<p align="center">
  <a href="https://bitcoinderby.world">Website</a> ·
  <a href="https://play.bitcoinderby.world">Play</a> ·
  <a href="https://bitcoinderby.github.io/provably-fair-races-starknet/verifier/">Live on-chain verifier</a>
</p>

---

**Equinals** are the racehorses — NFTs inscribed on Bitcoin as Ordinals, each with its own speed, stamina,
and agility. They race in a real-time 3D game, and the outcomes are settled on **Starknet** so anyone can
check that a result wasn't rigged.

### How a race is provably fair

The operator **commits** to a secret seed before entries open (only `poseidon(seed)` goes on-chain).
Players enter their Equinals. The operator then **reveals** the seed; a Cairo contract checks it against
the commit and runs a **fully deterministic** simulation — every "random" value is a salted Poseidon hash
of the seed, no block hashes or oracles. Because the result is recomputable from public data, **anyone can
re-verify every finish time in their own browser**, and the settlement is ultimately STARK-proven on Ethereum.

### Open source

| Repo | What it is |
|------|------------|
| **[provably-fair-races-starknet](https://github.com/bitcoinderby/provably-fair-races-starknet)** | The race engine: Cairo + Dojo contracts, a standalone in-browser verifier, and a write-up of the commit→reveal→re-verify pattern. MIT-licensed. |

▶ **Try the verifier:** <https://bitcoinderby.github.io/provably-fair-races-starknet/verifier/> — it reads real
races straight off Starknet Sepolia and recomputes each one locally, trusting no server.

---

<p align="center"><sub>Built with Cairo · Dojo · Starknet · Bitcoin Ordinals</sub></p>
