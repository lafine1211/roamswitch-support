# Ransomware detection: measuring different encryption shapes (2026-09-26)

Ransomware does not always encrypt a whole file. Some encrypt only part of it, and some convert the output to another
encoding. The Linux detection works on statistics of the content written. Before widening the rules to cover partial
encryption as well as full encryption, we measured whether they would raise false positives on legitimate files.

## Method

- Legitimate files: about 20,000 files picked at random from `/usr`, `/System/Library`, `/Applications`, `/Library` and `~/Dev` on a Mac.
  Only the start of each file was read and only statistics were computed (no content is output).
- Simulated encryption: 300 legitimate text files were rewritten in six different encryption shapes.
- For each new rule, we compared the detection rate on the simulation with the number of false positives on legitimate files.

## Results and what was enabled

- A rule with very few false positives and a high simulated detection rate was enabled (it can freeze the process).
- A rule that raised more false positives runs in shadow mode. It counts and logs writes, but does not count as a
  detection and does not freeze anything. Real-world data will decide whether to enable it. Photos, video and compressed
  files are hard to tell from encrypted files by content alone, so the decision also uses the kind of writing program
  and the behaviour of many consecutive writes.

## Check on a real kernel (Ubuntu 24.04 aarch64, real fanotify)

The simulation (`test/realhost/ransom_sim.pl`, 40 files) was run against a daemon with this change. Detection and
process freezing were confirmed for full and partial encryption. For shapes outside detection, neither a detection nor a
shadow record appeared, as intended.

## Limits

Detection may not work depending on how and where files are written. Some shapes cannot be judged from content statistics
alone. The simulation uses random bytes in place of ciphertext and has not been measured against real ransomware.
Keep backups in a place separate from what is protected.

## Reproduce

`test/realhost/ransom_shape_measure.py` (writes features of legitimate files to `legit.json`) and `ransom_shape_eval.py` (prints detections and false positives per rule). Change the sample directories with `roots` in `measure.py`.
