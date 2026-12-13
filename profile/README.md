<div align="center">

# Serenity: the aggressive Go linter

**Serenity is a fast, low-noise Go (Golang) linter.** Focused AST rules, a code frame with a fix hint, and safe automatic rewrites.

[**Docs**](https://docs-blond.vercel.app/) · [**Repository**](https://github.com/serenitysz/serenity) · [**Config schema**](https://github.com/serenitysz/schema)

<img src="https://raw.githubusercontent.com/serenitysz/.github/main/assets/banner.png" alt="Serenity, the aggressive Go linter" width="100%" />

</div>

## Try it

```sh
go install github.com/serenitysz/serenity@latest

serenity init              # create serenity.json (recommended preset)
serenity check .           # lint the module
serenity check --write .   # apply safe fixes
```

```text
Error • no-defer-in-loop (6)
main.go:18:3

  17 │     for _, id := range ids {
> 18 │         defer fmt.Println(id)
     │         ^

Hint:
  avoid defer inside loops in function "main"
```

<div align="center">

<sub>Made by [almeidazs](https://x.com/eualmeidazs)</sub>

</div>
