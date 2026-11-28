# brig·id

**One private self. Many identities.**

brig·id is a sign-in server you can run yourself. A person has one private account, opened
with a passkey and shown to no one, and as many identities as they want. A website receives
one identity and a different identifier from every other website: two sites cannot tell
they are talking to the same person.

- **For people**: nothing to remember, and a say on what each site learns.
- **For websites**: standard OpenID Connect (Authorization Code with PKCE). A site can
  describe itself and sign people in from any server, with no registration.
- **For whoever runs it**: free software, three editions of the same server.

More at [brig.id](https://brig.id).

## The server, in three sizes

| Edition | For | Repository |
| --- | --- | --- |
| **seedling** | Yourself, a family: one executable on one machine | [`server-seedling`](https://github.com/brig-id/server-seedling) |
| **grove** | A community or an association: the same server, in a container | [`server-grove`](https://github.com/brig-id/server-grove) |
| **forest** | A company: several nodes on PostgreSQL | [`server-forest`](https://github.com/brig-id/server-forest) |

The three run the same code and offer the same thing to people and to websites. They differ
in how they are run.

## What they are made of

| Repository | Role |
| --- | --- |
| [`spec`](https://github.com/brig-id/spec) | The specification, written for auditors: the model, the protocol, the security model |
| [`crypto`](https://github.com/brig-id/crypto) | Cryptographic primitives, classical and post-quantum |
| [`core`](https://github.com/brig-id/core) | The server every edition runs: store, identities, passkeys, OpenID Connect, API |
| [`app`](https://github.com/brig-id/app) | The web interface: sign-in, account, administration |
| [`demo`](https://github.com/brig-id/demo) | A small site that signs in with brig·id: the example to copy, online at [demo.brig.id](https://demo.brig.id) |
| [`lab`](https://github.com/brig-id/lab) | Experiment pages, measured on real devices |
| [`site`](https://github.com/brig-id/site) | The website, [brig.id](https://brig.id) |
| [`cli`](https://github.com/brig-id/cli) | `brigid`, the command line of the project's developers |
| [`roots`](https://github.com/brig-id/roots) | The workspace: devcontainer and shared conventions |
| [`.github`](https://github.com/brig-id/.github) | Shared workflows, community files and this page |

## Taking part

- Reporting a vulnerability: [security policy](https://github.com/brig-id/.github/blob/main/SECURITY.md).
- Contributing: [`CONTRIBUTING.md`](https://github.com/brig-id/.github/blob/main/CONTRIBUTING.md).
- The servers, the core and the interface are under the AGPL-3.0-or-later; the cryptography
  library under the LGPL-3.0-or-later.
