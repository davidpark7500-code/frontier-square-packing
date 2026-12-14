# Thirty unit squares in a square

[The Frontier Project](https://thefrontierproject.org/) · [How the proof works](https://thefrontierproject.org/square-packing/) · [Try the grid](https://thefrontierproject.org/#research)

David William Park · The Frontier Project · 13 December 2026

Can 30 unit squares fit in a square with side length less than six? Each square may rotate independently, and edges may touch. A grid fits at six. **The Squares Project confirmed that the side length must exceed 5.8952.** The exact minimum remains open.

[Confirmed result T-394](https://squaremath.org/cases/30.html) · [Independent review](https://github.com/jlevy/squares/blob/2fd815a43c14283e21611a7ca05f268ae6b578a8/docs/project/reviews/review-2026-12-13-park-1226-n30-lower.md) · [Confirmation on issue 1226](https://github.com/jlevy/squares/issues/1226#issuecomment-7682247224)

Revision 2 raises the verified lower bound from 5.89339001 to 7369/1250 = 5.8952, building on Hiroaki Hosono and Joost de Winter. The Squares Project confirmed both submissions on 13 December 2026. Its independent checker verified all 4,473 angle intervals in Revision 2. The archives retain their original pre-review wording and checksums.

[Project home](https://github.com/davidpark7500-code/the-frontier-project) · [Checksums](SHA256SUMS)

David William Park initiated and directed this investigation. ChatGPT developed methods, mathematical arguments, verification programs and drafts. See the included attribution and licensing notices for prior work.

| Archive | Verified strict lower bound | SHA-256 |
|---|---:|---|
| Thirty-Squares-Public.zip | 5.8945 | fd80ed4ba1dc24e2024cdb5dc07bf12cc14a929d41e58da1ab8584511ecb8d7b |
| Frontier-30-58952.zip | 7369/1250 = 5.8952 | 7864ad7a0a9b37a3ed670387b8bed65f879f3082610e670c2f1d9edbbdac6f38 |

[Original files at commit 52a0b8d](https://github.com/davidpark7500-code/frontier-square-packing/tree/52a0b8df4945cc674db7264ab1a7dd12ae225230). Both archive hashes match the independent review.

## License

David William Park licenses his original contributions in both `Thirty-Squares-Public.zip` and `Frontier-30-58952.zip` under the [MIT License](LICENSE). This includes his original code, documentation and certificate files in those archives, to the extent he holds rights in them. Third-party materials retain their original licenses and attribution notices. The reviewed ZIP files are unchanged.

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
