# Error explanations

## 1. Caught button

**Message:** Argument of type 'string' is not assignable to parameter of type 'number'.

**Explanation:** The ID was a string, but it needed to be a number. I used `Number()` to fix it.

## 2. Look up, number line

**Message:** Property 'padStart' does not exist on type 'number'.

**Explanation:** `padStart()` only works with strings. I used `formatNumber()` instead.

## 3. Sort menu

**Message:** Type '"alphabetical"' is not assignable to type '"id" | "name"'.

**Explanation:** The function does not accept `"alphabetical"`. I changed it to `"name"`.

## 4. Match line

**Message:** 'match' is possibly 'undefined'.

**Explanation:** Sometimes there is no matching Pokemon. I added a check to show "No exact match" when this happens.

## 5. Look up, HP line

**Message:** Property 'baseStat' does not exist on type 'PokemonStat'.

**Explanation:** `baseStat` was the wrong property name. I changed it to `value`.

## 6. Look up, type line

**Message:** Property 'primaryType' is missing in type '{ id: number; name: string; }' but required in type 'PokemonSummary'.

**Explanation:** The object was missing the `primaryType` property. I added it to show the Pokemon's first type.

## 7. Nickname line

**Message:** Type 'string | undefined' is not assignable to type 'string'. Type 'undefined' is not assignable to type 'string'.

**Explanation:** The nickname can be undefined. I used `??` to show the Pokemon's name when there is no nickname.

## 8. Card-count badge

**Message:** Type '"empty"' is not assignable to type '"none" | "one" | "many"'.

**Explanation:** `"empty"` was not an allowed value. I changed it to `"none"`.

## 9. Buttons after Look up

**Message:** Argument of type 'string' is not assignable to parameter of type 'boolean'.

**Explanation:** `"false"` was a string, but the function needed a boolean. I removed the quotes.

## 10. Look up panel

**Message:** Argument of type 'Promise<PokemonMeasurement>' is not assignable to parameter of type 'PokemonMeasurement'. Type 'Promise<PokemonMeasurement>' is missing the following properties from type 'PokemonMeasurement': id, name, height, weight, and 2 more.

**Explanation:** The function did not wait for the Pokemon data. I added `await` to get the data before using it.

## Typecheck result

```
$ tsc --noEmit
```