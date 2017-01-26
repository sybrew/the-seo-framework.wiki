When input, the output should always be a one-liner, without JS alerts, displayed as-input. It may be texturized, i.e. e.g.:

`'' [2x single] => ” [1x curly-double]`

`... [3x dot] => … [1x U+2026]`

`'&nbsp;- -%c2%a0' => ‘ - - ‘`

`\\ [2x bsol] => \\ [2x &#92;]`

`[two spaces] => [1 space]`

**The testing string:**
```
0 --- a -- b - c ' d " e '' f / g \ h | i \\ j
1 <script>javascript:alert('XSS ISSUE: JS ran!')</script>
2 \r\n"CRLF"\n"LF"\t"TAB"\t"ENDTAB"
3 has&nbsp;space? 
4 A გთხოვთ B Σὲ γνωρίζω ἀπὸ τὴν κόψη C แผ่นดินฮั่นเสื่อมโทรมแสนสังเวช D ⡌⠁⠧⠑ ⠼⠁⠒  ⡍⠜⠇⠑⠹⠰⠎ ⡣⠕⠌
5 ∀∂∈ℝ∧∪≡∞ ↑↗↨↻⇣ ┐┼╔╘░►☺♀ ﬁ��⑀₂ἠḂӥẄɐː⍎אԱა // U+FFFD is output twice on purpose
6 Hello world, Καλημέρα κόσμε, コンニチハ
7 ∮ E⋅da = Q,  n → ∞, ∑ f(i) = ∏ g(i), ∀x∈ℝ: ⌈x⌉ = −⌊−x⌋, α ∧ ¬β = ¬(¬α ∨ β),
8 ℕ ⊆ ℕ₀ ⊂ ℤ ⊂ ℚ ⊂ ℝ ⊂ ℂ, ⊥ < a ≠ b ≡ c ≤ d ≪ ⊤ ⇒ (A ⇔ B),
9 2H₂ + O₂ ⇌ 2H₂O, R = 4.7 kΩ, ⌀ 200 mm
```