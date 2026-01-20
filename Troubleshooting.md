#Troubleshooting

Something went wrong? Here are some things to check.

### Joker isn't appearing in game
Make sure there are no compiler errors in the joker's definition. This will prevent it from loading

### Joker isn't behaving as expected, with conditional branches
Surprisingly, conditional branches sometimes have to be split out to work. For example, the following will not respect the `context.joker_main` condition:

```lua
if context.cardarea == G.jokers and context.scoring_hand and context.joker_main then
    -- Your code
end
```

But this will:

``` lua
if context.cardarea == G.jokers and context.scoring_hand then
  if context.joker_main then
    -- Your code
  end
end
```