# Shielded NIGHT (sNIGHT) reference wrapper

Reference implementation for the draft MIP *Shielded NIGHT (sNIGHT) Wrapper
Standard*
([draft](https://github.com/sommetlabs/midnight-improvement-proposals/blob/mip-shielded-night-wrapper/mips/mip-xxxx.md)).

sNIGHT is a permissionless one-to-one wrapper of native NIGHT into ordinary
Zswap coins. The contract has no administrator, no fee, no constructor
argument and no ledger state: its NIGHT balance is the sNIGHT supply.

| Circuit | Effect |
| --- | --- |
| `shield(amount, recipient, nonce)` | Receives `amount` NIGHT, mints one coin of that value to the shielded `recipient` key and returns it |
| `unshield(coin, recipient)` | Checks the coin's color, receives the whole coin and pays the same NIGHT to an unshielded user address |
| `unshieldToContract(coin, payee)` | The same checks, but pays a nonzero contract other than the wrapper, which must receive the NIGHT in the same call tree |

The coin color is `tokenType(pad(32, "ShieldedNight:coin:v1"), wrapper)`,
derived at call time and never stored.

## Layout

| Path | Contents |
| --- | --- |
| `contracts/ShieldedNight.compact` | The wrapper: three circuits, no ledger declarations |
| `contracts/lib/domains/ShieldedNight.compact` | The coin domain |
| `contracts/lib/Destinations.compact` | Canonical `Either` destinations and the user-address-only rule |
| `contracts/lib/Utils.compact` | `canonicalize` and small helpers |

## Build

Compact language 0.25 or later. The deployed reference build uses Compact
0.36.1 for Ledger 9.

```bash
compact compile +0.36.1 contracts/ShieldedNight.compact build            # with proving keys
compact compile +0.36.1 --skip-zk contracts/ShieldedNight.compact build  # source check only
```

All three circuits measure k = 14.

## Deployment

A deployment conforms to the MIP only once it is **sealed**: after the three
verifier keys are installed, its maintenance authority is replaced by an empty
committee, so no key can ever be replaced. Install the exits (`unshield`,
`unshieldToContract`) before `shield`.

| Network | Wrapper | Sealed |
| --- | --- | --- |
| preprod | `78eff04206a022bfbfbbd8064bc175f4d9f4d84b613aa7c6d0e9ea83db851f52` | block 3,565,299 |

## Status

This repository currently holds the contract sources only. The simulator
tests, the deployment and sealing tool, and the verifier-key fingerprints of
the reference build are not published here yet.

## License

MIT. See [LICENSE](LICENSE).
