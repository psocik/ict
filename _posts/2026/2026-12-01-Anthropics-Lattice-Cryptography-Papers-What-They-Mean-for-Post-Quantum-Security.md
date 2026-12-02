---
title: Anthropic's Lattice Cryptography Papers What They Mean for Post-Quantum Security
date: 2026-12-01
categories: [CRYPTOGRAPHY]
tags: [LATTICE,CRYPTOGRAPHY,POST-QUANTUM,SECURITY,QUANTUM]
---

## Anthropic's Lattice Cryptography Papers: What They Mean for Post-Quantum Security

🚀 Anthropic has published four theoretical papers on lattice cryptography, which is the math behind the new post-quantum standards ML-KEM and ML-DSA. The headline result is significant, but it has no practical effect on today's security. The new quantum algorithm is described as "galactic": faster than known attacks only for key sizes much larger than any currently in use. For ML-KEM and ML-DSA as deployed, it is actually slower than existing attacks.

### Key Findings
- The unchanged risk remains that a future quantum computer could break RSA and elliptic-curve cryptography. Therefore, it is crucial to continue migrating to post-quantum cryptography.
- ML-KEM and ML-DSA are still among the strongest options available. **Crypto agility** should be a priority, as both Anthropic and independent cryptographers recommend using hybrid setups and designing systems that allow for quick replacement of any one algorithm.

On **November 30, 2026**, Anthropic announced and published these four papers on lattice-based cryptography, along with a verifiable code representation of their results. They utilized unreleased Claude models for their findings and shared drafts with a group of outside cryptographers and the US government prior to the release. This group, known as the Cryptography Incident Review Group, received the results on **November 16** and published an initial assessment the same day.

### Practical Implications
The research studies ML-KEM and ML-DSA, the main new post-quantum standards, and finds no practical impact on either. It does not affect algorithms built on other types of math, and it does not change the real risk: a future quantum computer breaking RSA, Diffie-Hellman, and elliptic-curve cryptography. Anthropic states that "the results do not have practical, real-world consequences for today's security systems." The review group notes that against ML-KEM and ML-DSA, the new algorithm requires vastly more computation than the best previously known attacks, which are already far beyond practical reach.

### Recommendations
Anthropic believes that ML-KEM and ML-DSA are two of the strongest public key algorithms available, and there is no need to change parameters or remove them. However, they do express a long-term concern, indicating that the results lower their "long-term confidence in structured lattices" and suggest that weaknesses in structured lattices could be discovered in the future. The review group's recommendations include:
- Continuing the transition to post-quantum cryptography, as delaying it would prolong reliance on existing systems that can be broken with fewer quantum resources than this new attack requires.
- Using hybrid systems that combine schemes based on different mathematical foundations.
- Designing agile systems so that individual schemes can be replaced quickly if necessary.

NIST defines crypto agility as the capabilities needed to replace and adapt cryptographic algorithms in various systems while preserving security and ongoing operations. Their guidance anticipates such developments, stating that in the worst case, a breakthrough cryptanalytic technique can indicate the need for an immediate algorithm transition. Crypto agility is essential for smoothly implementing such transitions.

In practice, agility means changing algorithms through configuration or routine updates, rather than requiring a multi-year rewrite.

[Read full article](https://www.tenable.com/blog/anthropics-lattice-cryptography-papers-what-they-mean-for-post-quantum-security)