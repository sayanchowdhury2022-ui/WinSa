# WinSa · v10 web source

[Download the source snapshot](winsa-v10-source.zip)

The snapshot comes from commit `672f0a74983aa54bad8565b73526dead0f0d6c06`, identified by the successful ChatGPT Sites v10 deployment record. All 132 included source files match that revision byte for byte. The archive is intended for reading and local testing, not as a turnkey copy of the hosted app.

## Inside the archive

- `source/app/`: the application and route entry points.
- `source/tests/`: regression tests.
- `source/README.md`: the original framework and development notes.
- `EXCLUDED.txt`: tracked files deliberately left out, such as private hosting bindings, generated files, and internal notes.

The archive contains no deployment credentials, Git history, or user records. The snapshot does not grant an open-source license. Existing notices for third-party material are preserved.

## Verified for this release

The defensive security harness and all 3 visitor/backup workflow tests passed using synthetic records. This is not an external security audit.

## Reproduce the verification checks

Extract the archive, open its `source/` directory, and use the development dependencies from its lockfile. Use Node.js 24 and the npm lockfile. The defensive harness needs the project's TypeScript 5.9.3 dependency. No live account or production credential is needed for these tests.

```sh
node tests/winsa-security.cjs
node --test tests/winsa-visitor.test.mjs
```

No production accounts, mobile devices, or separate hosted deployment were verified in this release check.

**Archive SHA-256:** `211b605a94ba73958ae9d50a1aba8122e6849490f3e965aa28ee2edaa8e2b93b`
