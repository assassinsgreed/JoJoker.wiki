# Writing Unit Tests

All additions to Jojoker must have Balatest unit tests written for them. Not only does this help us quickly validate that jokers are working properly after maintaining them, it also makes new jokers easier to write!

To do this, you will need 2 mods:
- [DebugPlus](https://github.com/WilsontheWolf/DebugPlus) - This provides a lot of handy utilities for debugging the game
- [Balatest](https://github.com/BakersDozenBagels/Balatest/tree/main) - This is the test runner

It is **strongly encouraged** to read through these repos' readmes to get an understanding of what is possible. The very high-level usages are below.

## DebugPlus
DebugPlus provides two handy utilities:
- A shortcut menu accessible via `shift` that lets you quickly tweak things while in-game
- Access to the Lovely console via `/`, which will show debug output and ease test execution

## Balatest
Balatest can be invoked from DebugPlus's console via...
- `eval Balatest.run_tests()` to run all tests
- `eval Balatest.run_tests("JoJoker")` to run only our tests (note this is the mod ID from `Jojoker.json`)
- `eval Balatest.run_tests("JoJoker", "sex_pistols")` to run tests only from a given category (such as the part name or joker name, etc.)
- `eval Balatest.run_test "JoJoker_sex_pistols_no_mult_when_invalid_rank"` to run a single test (the mod prefix **is** required)

# New test requirements
All new tests **must** have the following properties defined:
- name: To give it a unique name to assist with debugging
- category: Must contain all unique tags to help with test categorization
  - E.g. For a Joker, we would include `"Joker"`, `"{part}"`, and `"{joker name}"`, like `category = { 'jokers', 'golden_wind', 'sex_pistols' },`
- execute: What the test should do
- assert: What the test should validate

A practical example, for the Sex Pistols joker:

```lua
Balatest.TestPlay {
    name = 'sex_pistols_mult_increases_correctly_based_on_rank',
    category = { 'jokers', 'golden_wind', 'sex_pistols' },
    jokers = { 'j_jojoker_sex_pistols' },
    execute = function()
        G.jokers.cards[1].ability.extra.chosen_rank = "7"
        Balatest.play_hand { '7S' }
    end,
    assert = function()
        Balatest.assert_chips(96)
        Balatest.assert_eq(G.jokers.cards[1].ability.extra.mult, 7, "Sex Pistols mult wasn't 7 after playing a 7")
    end
}
```