# SybilScope

An open-source framework and dashboard for investigating potentially coordinated Ethereum wallets.

> **Status: early development.** Literature review is in progress. There is no working detector or dashboard yet, and there are no results.

## The problem

Creating an Ethereum wallet is free, so one actor can run many wallets and claim rewards meant for many people (airdrops, quests, governance). One such wallet can look normal. Evidence of coordination shows up only when wallets are examined together.

SybilScope asks: **do these wallets behave in a way that provides credible, converging evidence of common control?**

## What it is not

- Not an identity or deanonymization tool. It makes no claim about who owns a wallet.
- Not a "Sybil: yes/no" classifier.

## Planned approach

1. **Baseline:** an unsupervised funding graph with community detection, following the approach described by Trusta Labs.
2. **Signals:** a small number (two or three), each added only if it can be evaluated and isn't redundant.
3. **Output:** a potential coordinated cluster, the evidence behind it, and its strength: insufficient, weak, moderate or strong.

## Evaluation

The primary metric will be cluster-level precision, recall and F1 on a synthetic benchmark with known clusters. Synthetic results will be labelled as synthetic. They are not evidence of accuracy on real wallets.

## Limitations

- Shared funding, similar timing and graph proximity do not prove common ownership.
- Exchanges, bridges, disperser contracts and users following the same tutorial can all look coordinated.
- Do not use the output as the sole basis for excluding or accusing anyone.

## Roadmap

- [ ] Merged literature review
- [ ] Scope freeze (signals, baseline, evaluation plan)
- [ ] Synthetic benchmark generator
- [ ] Funding-graph baseline
- [ ] Additional signals and evidence breakdown
- [ ] Dashboard
- [ ] Adversarial tests and documentation

## Repository layout

```
docs/research/papers/   paper reviews
docs/decisions/         decision records
```

## References

- Trusta Labs, [Airdrop-Sybil-Identification](https://github.com/TrustaLabs/Airdrop-Sybil-Identification)
- Liu & Zhu, [Fighting Sybils in Airdrops](https://arxiv.org/abs/2209.04603)
- Liu et al., [Detecting Sybil Addresses in Blockchain Airdrops](https://arxiv.org/abs/2505.09313)
- Kaczyński & Wiącek, IJET 72(1), 2026, [doi:10.24425/ijet.2026.157879](https://doi.org/10.24425/ijet.2026.157879)

## Authors

Isita Chatterjee & Shriniketan Rao

## License

Not yet chosen. Until a license is added, all rights are reserved.
