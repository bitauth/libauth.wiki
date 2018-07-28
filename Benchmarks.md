**Last updated: July 28, 2018** [Source](https://circleci.com/gh/bitjson/bitcoin-ts/103)

For the latest benchmarks, [choose a `benchmark` job in Circle CI](https://circleci.com/gh/bitjson/bitcoin-ts/) and view the results of the `yarn run bench` task.

Results in Node.js should generally extend to the browser, but because the browser also supports the [Crypto.subtle](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/subtle) API, we run the hashing benchmarks in a browser as well (below, `HeadlessChrome/69.0.3452.0`).

- [Node Results](https://github.com/bitjson/bitcoin-ts/wiki/Benchmarks#node)
- [Browser Results](https://github.com/bitjson/bitcoin-ts/wiki/Benchmarks#browser)

# Node

## node: sha512: hash a 32-byte input

    bcoin x 626,574 ops/sec ±3.15% (80 runs sampled)
    node.js native x 207,921 ops/sec ±7.01% (73 runs sampled)
    bitcoin-ts x 192,142 ops/sec ±1.59% (86 runs sampled)
    hash.js x 103,039 ops/sec ±1.42% (89 runs sampled)

*Fastest is __bcoin__*

  ✔ sha512.bench › node: sha512: hash a 32-byte input (24.2s)
## node: sha512: hash a 100-byte input

    bcoin x 567,630 ops/sec ±3.86% (77 runs sampled)
    node.js native x 205,629 ops/sec ±6.60% (74 runs sampled)
    bitcoin-ts x 190,602 ops/sec ±1.69% (88 runs sampled)
    hash.js x 98,591 ops/sec ±1.98% (88 runs sampled)

*Fastest is __bcoin__*

  ✔ sha512.bench › node: sha512: hash a 100-byte input (24.1s)
## node: sha512: hash a 1000-byte input

    bcoin x 272,694 ops/sec ±1.35% (89 runs sampled)
    node.js native x 154,889 ops/sec ±3.69% (79 runs sampled)
    bitcoin-ts x 67,668 ops/sec ±1.95% (90 runs sampled)
    hash.js x 10,486 ops/sec ±0.97% (89 runs sampled)

*Fastest is __bcoin__*

  ✔ sha512.bench › node: sha512: hash a 1000-byte input (23.8s)
## node: sha512: hash a 10000-byte input

    bcoin x 39,446 ops/sec ±0.39% (93 runs sampled)
    node.js native x 34,902 ops/sec ±1.95% (90 runs sampled)
    bitcoin-ts x 9,258 ops/sec ±1.18% (90 runs sampled)
    hash.js x 872 ops/sec ±0.55% (90 runs sampled)

*Fastest is __bcoin__*

  ✔ sha512.bench › node: sha512: hash a 10000-byte input (23.9s)
## node: sha512: incrementally hash a 32MB input in 1MB chunks

    node.js native x 13.39 ops/sec ±0.19% (37 runs sampled)
    bitcoin-ts x 3.04 ops/sec ±0.50% (12 runs sampled)
    hash.js x 0.21 ops/sec ±0.28% (5 runs sampled)

*Fastest is __node.js native__*

  ✔ sha512.bench › node: sha512: incrementally hash a 32MB input in 1MB chunks (1m 6.3s)
## node: sha256: hash a 32-byte input

    bcoin x 767,995 ops/sec ±2.22% (83 runs sampled)
    hash.js x 358,401 ops/sec ±0.60% (91 runs sampled)
    node.js native x 238,659 ops/sec ±4.83% (79 runs sampled)
    bitcoin-ts x 227,506 ops/sec ±1.06% (87 runs sampled)

*Fastest is __bcoin__*

  ✔ sha256.bench › node: sha256: hash a 32-byte input (24s)
## node: sha256: hash a 100-byte input

    bcoin x 634,441 ops/sec ±2.31% (82 runs sampled)
    hash.js x 202,247 ops/sec ±0.43% (88 runs sampled)
    node.js native x 205,289 ops/sec ±4.74% (82 runs sampled)
    bitcoin-ts x 177,262 ops/sec ±1.25% (92 runs sampled)

*Fastest is __bcoin__*

  ✔ sha256.bench › node: sha256: hash a 100-byte input (23.8s)
## node: sha256: hash a 1000-byte input

    bcoin x 220,366 ops/sec ±1.29% (89 runs sampled)
    node.js native x 134,732 ops/sec ±3.07% (86 runs sampled)
    bitcoin-ts x 43,970 ops/sec ±2.45% (88 runs sampled)
    hash.js x 31,901 ops/sec ±0.84% (90 runs sampled)

*Fastest is __bcoin__*

  ✔ sha256.bench › node: sha256: hash a 1000-byte input (23.9s)
## node: sha256: hash a 10000-byte input

    bcoin x 29,058 ops/sec ±0.41% (87 runs sampled)
    node.js native x 26,748 ops/sec ±0.89% (93 runs sampled)
    bitcoin-ts x 5,389 ops/sec ±0.23% (92 runs sampled)
    hash.js x 3,512 ops/sec ±0.37% (90 runs sampled)

*Fastest is __bcoin__*

  ✔ sha256.bench › node: sha256: hash a 10000-byte input (23.8s)
## node: sha256: incrementally hash a 32MB input in 1MB chunks

    node.js native x 9.39 ops/sec ±0.23% (27 runs sampled)
    bitcoin-ts x 1.62 ops/sec ±6.80% (8 runs sampled)
    hash.js x 0.54 ops/sec ±0.14% (6 runs sampled)

*Fastest is __node.js native__*

  ✔ sha256.bench › node: sha256: incrementally hash a 32MB input in 1MB chunks (43.2s)
## node: sha1: hash a 32-byte input

    bcoin x 780,093 ops/sec ±2.03% (83 runs sampled)
    hash.js x 409,170 ops/sec ±0.39% (90 runs sampled)
    bitcoin-ts x 284,471 ops/sec ±0.77% (86 runs sampled)
    node.js native x 229,943 ops/sec ±4.57% (82 runs sampled)

*Fastest is __bcoin__*

  ✔ sha1.bench › node: sha1: hash a 32-byte input (24s)
## node: sha1: hash a 100-byte input

    bcoin x 683,957 ops/sec ±2.10% (79 runs sampled)
    bitcoin-ts x 223,871 ops/sec ±1.73% (89 runs sampled)
    node.js native x 202,046 ops/sec ±5.17% (79 runs sampled)
    hash.js x 172,464 ops/sec ±1.92% (84 runs sampled)

*Fastest is __bcoin__*

  ✔ sha1.bench › node: sha1: hash a 100-byte input (23.8s)
## node: sha1: hash a 1000-byte input

    bcoin x 333,088 ops/sec ±3.35% (85 runs sampled)
    node.js native x 152,501 ops/sec ±5.06% (78 runs sampled)
    bitcoin-ts x 60,750 ops/sec ±1.55% (91 runs sampled)
    hash.js x 19,958 ops/sec ±1.79% (86 runs sampled)

*Fastest is __bcoin__*

  ✔ sha1.bench › node: sha1: hash a 1000-byte input (23.7s)
## node: sha1: hash a 10000-byte input

    bcoin x 58,842 ops/sec ±2.07% (84 runs sampled)
    node.js native x 49,996 ops/sec ±1.35% (88 runs sampled)
    bitcoin-ts x 7,417 ops/sec ±1.22% (92 runs sampled)
    hash.js x 2,017 ops/sec ±1.36% (87 runs sampled)

*Fastest is __bcoin__*

  ✔ sha1.bench › node: sha1: hash a 10000-byte input (23.8s)
## node: sha1: incrementally hash a 32MB input in 1MB chunks

    node.js native x 20.70 ops/sec ±1.18% (38 runs sampled)
    bitcoin-ts x 2.40 ops/sec ±0.27% (10 runs sampled)
    hash.js x 0.41 ops/sec ±1.14% (6 runs sampled)

*Fastest is __node.js native__*

  ✔ sha1.bench › node: sha1: incrementally hash a 32MB input in 1MB chunks (48.8s)
## bench: secp256k1: verify signature Low-S, uncompressed pubkey

    secp256k1-node x 10,606 ops/sec ±0.80% (90 runs sampled)
    bitcoin-ts x 3,439 ops/sec ±1.10% (88 runs sampled)
    elliptic x 369 ops/sec ±2.57% (83 runs sampled)

*Fastest is __secp256k1-node__*

  ✔ secp256k1.bench › bench: secp256k1: verify signature Low-S, uncompressed pubkey (18.2s)
## bench: secp256k1: verify signature Low-S, compressed pubkey

    secp256k1-node x 9,909 ops/sec ±0.41% (92 runs sampled)
    bitcoin-ts x 3,309 ops/sec ±1.70% (89 runs sampled)
    elliptic x 373 ops/sec ±1.52% (85 runs sampled)

*Fastest is __secp256k1-node__*

  ✔ secp256k1.bench › bench: secp256k1: verify signature Low-S, compressed pubkey (17.8s)
## bench: secp256k1: derive compressed pubkey

    secp256k1-node x 23,482 ops/sec ±2.82% (80 runs sampled)
    bitcoin-ts x 9,660 ops/sec ±1.52% (86 runs sampled)
    elliptic x 1,104 ops/sec ±2.23% (85 runs sampled)

*Fastest is __secp256k1-node__*

  ✔ secp256k1.bench › bench: secp256k1: derive compressed pubkey (17.6s)
## bench: secp256k1: create DER Low-S signature

    secp256k1-node x 13,913 ops/sec ±1.49% (84 runs sampled)
    bitcoin-ts x 4,313 ops/sec ±2.57% (84 runs sampled)
    elliptic x 816 ops/sec ±2.55% (83 runs sampled)

*Fastest is __secp256k1-node__*

  ✔ secp256k1.bench › bench: secp256k1: create DER Low-S signature (17.8s)
## node: ripemd160: hash a 32-byte input

    bcoin x 594,632 ops/sec ±4.46% (72 runs sampled)
    bitcoin-ts x 334,298 ops/sec ±2.79% (75 runs sampled)
    hash.js x 308,796 ops/sec ±3.51% (84 runs sampled)
    node.js native x 191,317 ops/sec ±6.52% (68 runs sampled)

*Fastest is __bcoin__*

  ✔ ripemd160.bench › node: ripemd160: hash a 32-byte input (24s)
## node: ripemd160: hash a 100-byte input

    bcoin x 545,657 ops/sec ±2.28% (86 runs sampled)
    bitcoin-ts x 350,246 ops/sec ±2.96% (82 runs sampled)
    node.js native x 197,028 ops/sec ±4.65% (78 runs sampled)
    hash.js x 182,076 ops/sec ±1.31% (87 runs sampled)

*Fastest is __bcoin__*

  ✔ ripemd160.bench › node: ripemd160: hash a 100-byte input (24s)
## node: ripemd160: hash a 1000-byte input

    bcoin x 173,284 ops/sec ±1.24% (86 runs sampled)
    bitcoin-ts x 169,413 ops/sec ±0.96% (91 runs sampled)
    node.js native x 108,846 ops/sec ±3.51% (84 runs sampled)
    hash.js x 29,171 ops/sec ±0.48% (92 runs sampled)

*Fastest is __bcoin__*

  ✔ ripemd160.bench › node: ripemd160: hash a 1000-byte input (24s)
## node: ripemd160: hash a 10000-byte input

    bitcoin-ts x 25,782 ops/sec ±0.96% (89 runs sampled)
    bcoin x 21,016 ops/sec ±0.94% (85 runs sampled)
    node.js native x 19,133 ops/sec ±1.28% (87 runs sampled)
    hash.js x 2,971 ops/sec ±2.27% (87 runs sampled)

*Fastest is __bitcoin-ts__*

  ✔ ripemd160.bench › node: ripemd160: hash a 10000-byte input (23.9s)
## node: ripemd160: incrementally hash a 32MB input in 1MB chunks

    bitcoin-ts x 8.20 ops/sec ±1.37% (24 runs sampled)
    node.js native x 7.03 ops/sec ±0.30% (22 runs sampled)
    hash.js x 0.50 ops/sec ±1.90% (6 runs sampled)

*Fastest is __bitcoin-ts__*

  ✔ ripemd160.bench › node: ripemd160: incrementally hash a 32MB input in 1MB chunks (40.4s)

# Browser
## browser: sha1: hash a 32-byte input

    hash.js x 263,080 ops/sec ±2.00% (58 runs sampled)
    bitcoin-ts x 234,367 ops/sec ±2.32% (62 runs sampled)
    crypto.subtle x 13,176 ops/sec ±4.71% (47 runs sampled)

*Fastest is __hash.js__*

## browser: sha1: hash a 100-byte input

    bitcoin-ts x 240,261 ops/sec ±1.98% (61 runs sampled)
    hash.js x 154,256 ops/sec ±0.96% (63 runs sampled)
    crypto.subtle x 14,432 ops/sec ±4.06% (51 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: sha1: hash a 1000-byte input

    bitcoin-ts x 53,352 ops/sec ±1.57% (62 runs sampled)
    hash.js x 18,526 ops/sec ±1.72% (62 runs sampled)
    crypto.subtle x 12,833 ops/sec ±3.61% (51 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: sha1: hash a 10000-byte input

    crypto.subtle x 9,411 ops/sec ±2.18% (48 runs sampled)
    bitcoin-ts x 6,236 ops/sec ±0.57% (35 runs sampled)
    hash.js x 1,863 ops/sec ±1.02% (14 runs sampled)

*Fastest is __crypto.subtle__*

## browser: sha1: incrementally hash a 32MB input in 1MB chunks

    bitcoin-ts x 1.99 ops/sec ±0.86% (9 runs sampled)
    hash.js x 0.43 ops/sec ±1.17% (6 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: sha256: hash a 32-byte input

    hash.js x 260,911 ops/sec ±1.34% (61 runs sampled)
    bitcoin-ts x 251,651 ops/sec ±0.39% (63 runs sampled)
    crypto.subtle x 13,588 ops/sec ±4.53% (51 runs sampled)

*Fastest is __hash.js__*

## browser: sha256: hash a 100-byte input

    bitcoin-ts x 176,980 ops/sec ±0.35% (61 runs sampled)
    hash.js x 165,804 ops/sec ±2.18% (63 runs sampled)
    crypto.subtle x 12,883 ops/sec ±4.53% (51 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: sha256: hash a 1000-byte input

    bitcoin-ts x 38,640 ops/sec ±1.45% (63 runs sampled)
    hash.js x 26,143 ops/sec ±2.59% (60 runs sampled)
    crypto.subtle x 12,421 ops/sec ±5.43% (48 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: sha256: hash a 10000-byte input

    crypto.subtle x 7,769 ops/sec ±2.39% (54 runs sampled)
    bitcoin-ts x 4,457 ops/sec ±1.49% (27 runs sampled)
    hash.js x 3,159 ops/sec ±0.68% (63 runs sampled)

*Fastest is __crypto.subtle__*

## browser: sha256: incrementally hash a 32MB input in 1MB chunks

    bitcoin-ts x 1.44 ops/sec ±0.28% (8 runs sampled)
    hash.js x 0.63 ops/sec ±0.92% (6 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: sha512: hash a 32-byte input

    bitcoin-ts x 203,975 ops/sec ±0.40% (65 runs sampled)
    hash.js x 86,584 ops/sec ±0.36% (65 runs sampled)
    crypto.subtle x 15,373 ops/sec ±2.68% (55 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: sha512: hash a 100-byte input

    bitcoin-ts x 202,891 ops/sec ±0.33% (56 runs sampled)
    hash.js x 86,097 ops/sec ±0.40% (64 runs sampled)
    crypto.subtle x 15,970 ops/sec ±3.32% (58 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: sha512: hash a 1000-byte input

    bitcoin-ts x 63,692 ops/sec ±0.63% (61 runs sampled)
    crypto.subtle x 12,854 ops/sec ±4.43% (52 runs sampled)
    hash.js x 9,707 ops/sec ±0.25% (51 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: sha512: hash a 10000-byte input

    crypto.subtle x 8,482 ops/sec ±3.10% (44 runs sampled)
    bitcoin-ts x 8,213 ops/sec ±0.52% (58 runs sampled)
    hash.js x 809 ops/sec ±0.28% (54 runs sampled)

*Fastest is __crypto.subtle__*

## browser: sha512: incrementally hash a 32MB input in 1MB chunks

    bitcoin-ts x 2.74 ops/sec ±0.39% (11 runs sampled)
    hash.js x 0.24 ops/sec ±0.53% (5 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: ripemd160: hash a 32-byte input

    bitcoin-ts x 495,547 ops/sec ±0.46% (62 runs sampled)
    hash.js x 269,850 ops/sec ±0.88% (64 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: ripemd160: hash a 100-byte input

    bitcoin-ts x 425,667 ops/sec ±1.23% (58 runs sampled)
    hash.js x 155,667 ops/sec ±1.23% (62 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: ripemd160: hash a 1000-byte input

    bitcoin-ts x 174,667 ops/sec ±0.34% (60 runs sampled)
    hash.js x 24,841 ops/sec ±0.66% (64 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: ripemd160: hash a 10000-byte input

    bitcoin-ts x 25,193 ops/sec ±0.32% (64 runs sampled)
    hash.js x 2,714 ops/sec ±0.49% (64 runs sampled)

*Fastest is __bitcoin-ts__*

## browser: ripemd160: incrementally hash a 32MB input in 1MB chunks

    bitcoin-ts x 8.04 ops/sec ±0.36% (24 runs sampled)
    hash.js x 0.55 ops/sec ±2.08% (6 runs sampled)

*Fastest is __bitcoin-ts__*

Browser benchmark complete, closing browser.

  ✔ hash.browser.bench › # browser: HeadlessChrome/69.0.3452.0 (6m 40.2s)