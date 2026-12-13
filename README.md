# Thirty unit squares in a square

David Park · The Frontier Project · 13 December 2026

Can 30 unit squares fit in a square with side length less than six? Each square may rotate independently, and edges may touch. A grid fits at six. Our latest proposal would rule out every side length through 5.8952. The [case register](https://squaremath.org/cases/30.html) tracks the independently verified bounds.

[Project home](https://github.com/davidpark7500-code/the-frontier-project) · [Checksums](SHA256SUMS)

Materials for [Squares Project issue 1226](https://github.com/jlevy/squares/issues/1226), in response to the [request to pin both files](https://github.com/jlevy/squares/issues/1226#issuecomment-7666575484). Review reference think-kk7y.

Both unrestricted lower bounds are proposals for independent mathematical and computational review. The optimum remains open. David Park initiated and directed this investigation. ChatGPT developed methods, mathematical arguments, verification programs and drafts. See the included attribution and licensing notices for prior work.

| Archive | Proposed strict lower bound | SHA-256 |
|---|---:|---|
| Thirty-Squares-Public.zip | 5.8945 | fd80ed4ba1dc24e2024cdb5dc07bf12cc14a929d41e58da1ab8584511ecb8d7b |
| Frontier-30-58952.zip | 7369/1250 = 5.8952 | 7864ad7a0a9b37a3ed670387b8bed65f879f3082610e670c2f1d9edbbdac6f38 |

Use the full commit ID of this directory for a reproducible checkout. Compare the two archive hashes before extraction. The first matches the hash supplied in the original issue. Revision 2 uses a different certificate. These are the saved source files. A separate comparison against the GitHub user-attachment downloads has not been possible here.

## Review and replay

Use Linux with Python 3.10+ and a C++17 compiler named c++ with signed 128-bit integer support. First check the arguments in original/bound/Thirty-Squares-Note.pdf and revision2/Frontier-30-58952.pdf after extraction. The primary and alternate verifiers share mathematical assumptions. The original archive also includes supplementary restricted results in fast/.

    sha256sum -c SHA256SUMS
    python3 -m zipfile -e Thirty-Squares-Public.zip original
    python3 -m zipfile -e Frontier-30-58952.zip revision2

Review the programs and internal manifests before running them. From the same directory use

    (cd original/bound && python3 -B controls.py && python3 -B verify.py 8)
    (cd revision2 && python3 -B controls.py && python3 -B verify.py 5)
    (cd revision2 && python3 -B audit.py)
    (cd original/fast && python3 -B run_all.py)

The original primary replay expects 3,423 intervals and 34,620,199 nodes. Revision 2 expects 4,473 intervals and 47,144,767 nodes in the primary run and 4,484 intervals and 47,248,746 accepted nodes in the alternate run. See each archive's README for the individual checks and their limits.
