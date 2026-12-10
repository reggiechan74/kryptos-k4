# Combined 14 × 31 reconstruction: a third clockwise turn contradicts the K3 prefix

**Disposition: conditional contradiction of one registered reconstruction.** Under the stipulated 14 × 31 registration, one 90° clockwise turn of the combined sheet would put **E** at output position **4**, where the carved K3 ciphertext requires **Y**. The discrepancy does not depend on the 97-symbol suffix. No K4 ciphertext, plaintext hypothesis, crib, or target test is involved.

## Source and fixed interpretation

Steps 5–6 of [The Kryptos Project’s chart reconstruction](https://www.thekryptosproject.com/kryptos/charts/method.php) motivated the additional turn. The [chart index](https://www.thekryptosproject.com/kryptos/charts/all.php) identifies the combined sheet as a recreation from NOVA footage. This is a solver’s reconstruction, not an authenticated original worksheet. April 23, 2014 is the commentator’s page modification date, not a sheet date. The [pinned worksheet review](https://github.com/reggiechan74/kryptos-k4/blob/c8d15005386ae0534d76eba9dbc066ebf4f6aec4/docs/k3-worksheet-verification.md) distinguishes the reproducible K3 permutation from partial photographic evidence. [A separate chart catalogue](https://kryptools.com.about.ag/Sheets/sheets.htm) describes the reconstructed dimensions but does not provide an independently legible view of the upper-left K3 prefix. The assumptions below register the proposed transport; they are not established physical facts.

1. Fill the 14-row × 31-column input row by row from its top left, using the 336 canonical K3 ciphertext letters, then the displayed literal question mark, then 97 unconstrained symbols. The K3 Q is a letter in the 336; the question mark is a delimiter, not part of K3’s permutation. All 434 cells are occupied.
2. Turn the entire rectangle 90° clockwise once to obtain 31 rows × 14 columns. Read row by row from the rotated top left; do not shift, mirror, pad, drop cells, change symbols, interleave, or apply a compensating transform.
3. Require the same 336-letter K3 prefix and question mark at the output. Do not constrain the remaining 97 symbols. Compare only positions at which both the original and destination labels are known.

The K3 ciphertext and displayed separator are pinned in [the repository controls fixture at commit e2f4a1e24acdc8bcd319f01b68fd51afbc924ce3](https://github.com/reggiechan74/kryptos-k4/blob/e2f4a1e24acdc8bcd319f01b68fd51afbc924ce3/data/controls.json), blob `febb203e66482da1ccd0aae2ed3a6ec79764cb71`, raw SHA-256 `54f19ff0ecd1e058a6b84c6ddb4ad75a297e4181edb45803647ed208d8fc011b`. Only the `k3.ciphertext` and `k3.displayed_separator` fields supply symbols for the test.

## Certificate and controls

For zero-based output linear index j, the input linear index is `31 * (13 - j % 14) + j // 14`. The literal matrix traversal agreed with that formula for all 434 positions. The first three output positions depend on unknown input positions 404, 373, and 342 (one-based), so they supply no comparison. Output position 4, rotated row 1 column 4, draws from original row 11 column 1, which is input position 311. The pinned ciphertext has E there, while its fourth letter is Y. Because the known source and required destination labels disagree, none of the suffix assignments can rescue this transport.

The recorded controls passed: the identity preserved the registered prefix; a homogeneous 337-symbol synthetic prefix was not rejected when unknown suffix positions were left unconstrained; and changing synthetic input position 311 from A to B created the expected rejection at output position 4. A separate JavaScript readback verified the pinned K3 length and separator and reconstructed the same mismatch using literal reversed-column traversal. The independent readback did not claim a second execution of the full control set.

## Reproduce the comparison

Run the following with Python 3, supplying the unmodified pinned `data/controls.json` bytes as its single argument. The SHA-256 check binds that file; after parsing the file, only the two K3 fields enter the comparison. The 97 unknowns are represented by `None`, and no suffix input is needed. The Python listing below was also executed once against the pinned fixture for this report, reproducing the recorded mismatch and all three controls. The earlier independent readback used a separate implementation.

```python
import hashlib
import json
import sys
from pathlib import Path

raw = Path(sys.argv[1]).read_bytes()
assert hashlib.sha256(raw).hexdigest() == (
    "54f19ff0ecd1e058a6b84c6ddb4ad75a297e4181edb45803647ed208d8fc011b"
), "controls fixture does not match the pinned bytes"
k3 = json.loads(raw)["k3"]
letters, separator = k3["ciphertext"], k3["displayed_separator"]
assert len(letters) == 336 and all("A" <= c <= "Z" for c in letters)
assert separator == "?"
prefix = letters + separator

rows, cols = 14, 31
grid = [list(range(r * cols, (r + 1) * cols)) for r in range(rows)]
cw = [grid[r][c] for c in range(cols) for r in range(rows - 1, -1, -1)]
assert cw == [cols * (rows - 1 - j % rows) + j // rows
              for j in range(rows * cols)]
assert cw[:4] == [403, 372, 341, 310]

def first_mismatch(expected, indexes):
    sheet = list(expected) + [None] * 97
    assert len(sheet) == rows * cols
    for output_index, input_index in enumerate(indexes[:len(expected)]):
        actual = sheet[input_index]
        if actual is not None and actual != expected[output_index]:
            return output_index + 1, input_index + 1, expected[output_index], actual
    return None

assert first_mismatch(prefix, list(range(rows * cols))) is None
uniform = "A" * 337
assert first_mismatch(uniform, cw) is None
assert first_mismatch(uniform[:310] + "B" + uniform[311:], cw) == (4, 311, "A", "B")
mismatch = first_mismatch(prefix, cw)
assert mismatch == (4, 311, "Y", "E")
print("output position, input position, expected, actual:", mismatch)
```

## What would justify reopening it

This result rejects the stated extra turn under the fixed input/output registration. It does not reject ordinary copying from a chart that already holds the final ciphertext, a K4-only step, a different intermediate K3 arrangement, a different registered boundary, or a compensating operation. The most informative new evidence would be an authenticated creator working proof for the combined transfer, retaining the physical margins, section boundary and a source-to-destination orientation or indexing mark. That could distinguish an operative transfer sheet from a display reconstruction and specify a separate interpretation to review. The current result does not admit a variant sweep or change the K4 target-test tally.
