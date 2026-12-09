# dart_bricks

[Mason](https://github.com/felangel/mason) bricks for Dart and Flutter projects. Each brick's templates are built from real Dart code with [brick_oven](https://github.com/mrgnhnt96/brick_oven).

| Brick | Generates |
|---|---|
| `bloc` | A bloc with its events and state, in plural, singular or basic form |
| `model` | A model, or an interface with cache and source contracts |
| `repo` | A repository |
| `screen` | A screen |

## Use a brick

```sh
dart pub global activate mason_cli
mason get
mason make bloc
```

## Rebuild the bricks

The source code for each brick is in its `oven/` folder. Cook it into `__brick__/` with brick_oven (see `derry.yaml`):

```sh
brick_oven cook all -o .        # one brick: brick_oven cook bloc -o .
brick_oven cook all -w -o .     # watch mode
```

## License

MIT. See [LICENSE](LICENSE).
