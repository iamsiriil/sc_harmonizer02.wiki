## Required data

* Number of voices

Derived from chord symbol with greater number of tones. Since chords with more than seven tones are not allowed (13th chords with complete sequence of thirds, are the limit), the maximum number of voices is seven.

* Id

Takes the place of voice name and ranges from 0 to 6.

* Register

```supercollider
[40, 52] // 0 (bass)
[48, 69] // 1 (tenor 2)
[48, 69] // 2 (tenor 1)
[55, 76] // 3 (alto 2)
[55, 76] // 4 (alto 1)
[60, 81] // 5 (soprano 2)
[60, 81] // 6 (soprano 1)
```

* Valid melodic intervals

More permissive than previous harmonizer, allowing for tritones and sixths.

```supercollider
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 12] // 0
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]     // all else (1 - 6)
```
### Voice appending order

* 4 voices (bas, ten, alt, spn)
* 5 voices (bas, ten, alt, spn2, spn1)
* 6 voices (bas, ten, alt2, alt1, spn2, spn1)
* 7 voices (bas, ten2, ten1, alt2, alt1, spn2, spn1)