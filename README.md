# GrooveOrbit

[配布ZIPをダウンロード](./GrooveOrbit-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Does a repeated drum phrase keep its swing when the phrase restarts?** Compare two clocks, find the first changed hit, and bake the shortest whole-phrase loop that reproduces continuous timing. 日本語（配布ZIP内: `README.ja.md`）

A three-step kick/hat motif and a two-step delay cycle disagree at the start of the second phrase: the kick plays on tick **72** with a reset, but **78** with a continuous clock. Put the two supplied 144-tick MIDI clips over the same percussion instrument to compare. In the second example, only rests change phase: a 48-tick phrase is already enough. No accounts, audio recordings, network access or packages are needed.

## Try it
Requires Python 3.9+; on Windows substitute `py -3` for `python3`. From the extracted folder:

    python3 cli.py inspect examples/three-step.json
    python3 cli.py inspect examples/silent-swings.json
    python3 cli.py bake examples/three-step.json continuous.mid
    python3 cli.py bake examples/three-step.json reset.mid --reset

Use `--json` after an inspect command for the complete event schedule. To make a new phrase, run `python3 cli.py design mine.json`: press Enter to keep defaults and enter hits such as `0,36,100` and `2,42,78`, one per line. Finish with a blank line, then inspect or bake the saved file. Existing output files are protected. Output files are **local**. No soundfont is bundled.

### Listening in a sequencer
Load the two .mid files into separate tracks starting at the same position. Use the same drum kit, disable further quantization/grooves and set an exact loop end (144 ticks at 96 PPQN = 1½ quarter notes). Solo each track in turn. Some importers extend to bar boundaries or trim trailing silence. The SMF end-of-track includes the trailing ticks; it does not impose DAW loop points. A drum patch is a playback choice on MIDI channel 10.

### Input contract
- JSON object with exactly the seven keys in the examples. UTF-8, at most 64 KiB. Duplicate fields are rejected.
- `steps`: 1–64; `ticks_per_step`: 1–480; `ppqn`: ticks per quarter, 1–960; `bpm`: 20–360; `gate`: fixed note length in ticks, 1 through ticks_per_step.
- `groove`: 1–32 repeating nonnegative integer tick delays, at most ticks_per_step minus gate. The clock advances on all steps, including rests.
- `hits`: 1–128 distinct step/pitch pairs. A hit has zero-based `step`, MIDI `note` 0–127 and `velocity` 1–127. Multiple pitches on one step are allowed.
- Negative offsets, overlaps beyond step boundaries, all-rest inputs, jitter, audio, live capture, existing MIDI import and proprietary groove files are out of scope.

### Why it is the minimum
For a phrase of L steps and a clock of G slots, the clock returns to its starting phase after G / gcd(L,G) phrases. For each phase, look at the delay **only on steps with notes**. Test shifts of one, two, … whole phrases against the entire circular list of these hit vectors. The first shift that leaves every vector unchanged is the exact minimum under this input model. Looking only for the first repeat of the initial vector is insufficient. This is not a shortest arbitrary subphrase or a claim about subjective audibility.

Comparison and validation（配布ZIP内: `docs/evidence.md`） · [MIT license](LICENSE)
