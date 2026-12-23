# Contributing to Savoury

Thanks for your interest in Savoury. Bug reports, feature ideas,
documentation fixes and code changes are all welcome.

## Reporting bugs and requesting features

Open an issue using one of the templates. For bugs, include the
component (backend, web or mobile), steps to reproduce, and what you
expected to happen. Do not report security problems in public issues;
see [SECURITY.md](SECURITY.md).

## Development setup

You need Node.js 18+ (CI uses Node 22), npm, and a PostgreSQL database.
Full instructions are in [`docs/setup.md`](docs/setup.md). In short:

``` shell
make -C code install                 # npm install in backend-api, web and mobile
cp code/backend-api/.env.example code/backend-api/.env   # then fill it in
cd code/backend-api && npx prisma migrate deploy && npx prisma generate
make -C code backend-dev             # API on http://localhost:3000
make -C code web-dev                 # web console on http://localhost:5173
make -C code mobile-dev              # Expo dev server
```

Never commit a `.env` file or any real credentials.

## Before opening a pull request

Run the same checks CI runs:

``` shell
cd code/backend-api && npm run build && npm test
cd code/web && npm run build
cd code/mobile && npx tsc --noEmit
```

If you change `prisma/schema.prisma`, add a migration with
`npm run db:migrate` so the migration history matches the schema. CI
fails when they differ.

## Pull request guidelines

- Branch from `main` and keep each PR focused on one change.
- Use [Conventional Commit](https://www.conventionalcommits.org/) style
  titles, as in the existing history: `fix(checkin): ...`,
  `feat(headcount): ...`, `docs(srs): ...`.
- Add or update tests in `code/backend-api` for backend behaviour changes.
- Update `docs/` when you change setup steps or user-visible behaviour.
- Describe what changed and how you tested it in the PR description.

## License

By contributing, you agree that your contributions are licensed under
the [MIT License](LICENSE).
