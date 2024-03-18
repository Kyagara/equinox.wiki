## About

equinox started as a way for me to learn go, many projects helped me to understand the inner workings of an API client and go itself, here are some of them, check them out.

- [go-github](https://github.com/google/go-github)
- [golio](https://github.com/KnutZuidema/golio)

Projects not written in go:

- [Riven](https://github.com/MingweiSamuel/Riven)
- [riot-api](https://github.com/fightmegg/riot-api) and [riot-rate-limiter](https://github.com/fightmegg/riot-rate-limiter)
- [galeforce](https://github.com/bcho04/galeforce)

A rewrite of Riven's [code generation](https://github.com/MingweiSamuel/Riven/tree/v/2.x.x/riven/srcgen) is used in [equinox](https://github.com/Kyagara/equinox/tree/main/codegen).

## Contributing

If cloning the project, make sure to have a `go.work` file in the root of the project, if you don't, you will get an error when trying to run `go generate`.

```
go 1.21

use (
	.
	./codegen
)
```

If you have any questions, feel free to [open an issue](https://github.com/Kyagara/equinox/issues) or contact me.