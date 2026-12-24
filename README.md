# CoastOS PostgreSQL Adapter

This package will connect [CoastOS CRM](https://github.com/coastdigitalgroup/coastos-crm)
to PostgreSQL, for teams that want to host everything themselves, including with
Docker.

> **Status:** Planned. No code yet. It follows the Firebase adapter and a validated CRM core. See [ROADMAP.md](ROADMAP.md).

## Development

Requires Node `^22.13.0 || >=24.0.0`.

```bash
npm install
npm run check
```

| Script         | Purpose                                         |
| -------------- | ----------------------------------------------- |
| `typecheck`    | Strict TypeScript check                         |
| `lint`         | ESLint                                          |
| `format`       | Format with Prettier                            |
| `format:check` | Fail on unformatted files                       |
| `check:docs`   | Fail on broken relative links in Markdown       |
| `check`        | Everything above except `format`; the full gate |

Tests and a build join the gate with the first source code.

## Documentation

- [ROADMAP.md](ROADMAP.md) · [TODO.md](TODO.md) · [CHANGELOG.md](CHANGELOG.md)
- [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md)
- [AGENTS.md](AGENTS.md): rules for every AI agent working here

## Ownership

CoastOS PostgreSQL Adapter is owned by Coast Digital Group and developed by PHCDevworks.

## License

[MIT](LICENSE)
