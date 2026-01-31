---
description: Academic References and Technical Resources
---

# References

## Audio Fingerprinting

### Foundational Papers

1. **Wang, A.** (2003). *An Industrial-Strength Audio Search Algorithm*. Proceedings of the 4th International Conference on Music Information Retrieval (ISMIR). Columbia University.
   - The foundational Shazam algorithm paper describing spectral peak constellation matching.

2. **Haitsma, J., & Kalker, T.** (2002). *A Highly Robust Audio Fingerprinting System*. Proceedings of the 3rd International Conference on Music Information Retrieval (ISMIR).
   - Introduced sub-fingerprint based approach with robustness analysis.

3. **Cano, P., et al.** (2005). *A Review of Audio Fingerprinting*. The Journal of VLSI Signal Processing, 41(3), 271-284.
   - Comprehensive survey of early audio fingerprinting techniques.

### Neural Audio Fingerprinting

4. **Cortès-Sebastià, A., et al.** (2025). *PeakNetFP: Peak-based Neural Audio Fingerprinting Robust to Extreme Time Stretching*. Proceedings of the 26th International Society for Music Information Retrieval Conference (ISMIR). **Best Paper Nomination**.
   - State-of-the-art neural fingerprinting achieving 90%+ accuracy at 50-200% time stretch.

5. **Chang, S., et al.** (2024). *GraFPrint: A GNN-Based Approach for Audio Identification*. IEEE/ACM Transactions on Audio, Speech, and Language Processing.
   - Graph neural network approach for capturing non-local audio structure.

6. **Singh, A., et al.** (2025). *Robust Neural Audio Fingerprinting using Music Foundation Models*. arXiv:2511.05399.
   - Using pre-trained music models (MuQ, MERT) as fingerprinting backbones.

7. **Du, X., et al.** (2023). *ByteCover3: Accurate Cover Song Identification*. ACM International Conference on Multimedia.
   - State-of-the-art cover song detection using CQT and transformer architectures.

### Chromaprint & AcoustID

8. **Lalinský, L.** (2011). *How Does Chromaprint Work?* Technical Blog Post.
   - Detailed explanation of the Chromaprint algorithm.
   - URL: https://oxygene.sk/2011/01/how-does-chromaprint-work/

---

## Blockchain & Decentralized Storage

### Arweave

9. **Williams, S., et al.** (2019). *Arweave: A Protocol for Economically Sustainable Information Permanence*. Arweave Yellow Paper.
   - Technical specification of the Arweave protocol and blockweave structure.

10. **Williams, S.** (2020). *Arweave: The Permaweb*. Arweave Whitepaper v2.
    - Overview of the permaweb concept and endowment economics.

### Ethereum & Layer 2

11. **Buterin, V.** (2013). *Ethereum White Paper: A Next Generation Smart Contract & Decentralized Application Platform*.
    - Foundational Ethereum specification.

12. **Kalodner, H., et al.** (2018). *Arbitrum: Scalable, Private Smart Contracts*. USENIX Security Symposium.
    - Technical foundation of the Arbitrum optimistic rollup.

### Timestamping

13. **Todd, P.** (2016). *OpenTimestamps: Scalable, Trust-Minimized, Distributed Timestamping with Bitcoin*. OpenTimestamps Specification.
    - Protocol for aggregated Bitcoin timestamping.
    - URL: https://petertodd.org/2016/opentimestamps-announcement

14. **Haber, S., & Stornetta, W.** (1991). *How to Time-Stamp a Digital Document*. Journal of Cryptology, 3(2), 99-111.
    - Foundational work on cryptographic timestamping.

---

## Smart Contract Security

15. **Trail of Bits** (2023). *Building Secure Smart Contracts*. Ethereum Smart Contract Best Practices.
    - Comprehensive guide to smart contract security patterns.

16. **OpenZeppelin** (2024). *OpenZeppelin Contracts Documentation*.
    - Standard library for secure smart contract development.
    - URL: https://docs.openzeppelin.com/contracts/

17. **Ethereum Foundation** (2024). *ERC-1155: Multi Token Standard*. Ethereum Improvement Proposals.
    - Specification for multi-token contracts.

18. **Ethereum Foundation** (2024). *ERC-2981: NFT Royalty Standard*. Ethereum Improvement Proposals.
    - Standard interface for NFT royalty information.

---

## Music Industry & Copyright

19. **IFPI** (2024). *Global Music Report 2024*. International Federation of the Phonographic Industry.
    - Annual report on global recorded music market.

20. **WIPO** (2023). *WIPO Guide on the Valuation of Intellectual Property Assets*. World Intellectual Property Organization.
    - Framework for music rights valuation.

21. **Rethink Music** (2015). *Fair Music: Transparency and Payment Flows in the Music Industry*. Berklee Institute for Creative Entrepreneurship.
    - Analysis of music industry royalty flows and inefficiencies.

---

## Existing Music Blockchain Projects

22. **Audius** (2020). *Audius Protocol Whitepaper*.
    - Decentralized music streaming protocol specification.
    - URL: https://whitepaper.audius.co/

23. **Opulous** (2021). *Opulous: Music DeFi Whitepaper*.
    - Music-backed DeFi and NFT platform specification.

24. **de la Rouviere, S.** (2017). *Ujo Music: A Blockchain-Based Music Platform*. ConsenSys Research.
    - Early analysis of blockchain music rights management challenges.

---

## Machine Learning & Signal Processing

25. **Qi, C., et al.** (2017). *PointNet++: Deep Hierarchical Feature Learning on Point Sets in a Metric Space*. NeurIPS.
    - Foundation architecture used in PeakNetFP.

26. **Hamilton, W., et al.** (2017). *Inductive Representation Learning on Large Graphs*. NeurIPS.
    - GraphSAGE algorithm used in GraFPrint.

27. **Raffel, C., et al.** (2014). *mir_eval: A Transparent Implementation of Common MIR Metrics*. ISMIR.
    - Standard evaluation metrics for music information retrieval.

---

## Legal & Regulatory

28. **Hangzhou Internet Court** (2018). *Blockchain Evidence Admissibility Ruling*. Case No. (2018) Zhe 0192 Min Chu No. 81.
    - Landmark Chinese court case accepting blockchain timestamps as evidence.

29. **European Union** (2014). *Regulation (EU) No 910/2014 (eIDAS)*. Official Journal of the European Union.
    - EU regulation on electronic identification and trust services.

30. **France** (2025). *Tribunal Judiciaire de Marseille Blockchain Timestamp Ruling*.
    - Recent French court acceptance of blockchain timestamp evidence.

---

## Technical Standards

31. **ISRC Registration Authority** (2021). *International Standard Recording Code (ISRC) Handbook*. IFPI.
    - Specification for recording identification codes.

32. **CISAC** (2021). *International Standard Musical Work Code (ISWC) Guidelines*. Confédération Internationale des Sociétés d'Auteurs et Compositeurs.
    - Specification for musical work identification codes.

33. **EBU** (2020). *EBU R 128: Loudness Normalisation and Permitted Maximum Level of Audio Signals*. European Broadcasting Union.
    - Audio loudness normalization standard.

---

## Additional Resources

### GitHub Repositories

- **Chromaprint**: https://github.com/acoustid/chromaprint
- **Audius Protocol**: https://github.com/AudiusProject/audius-protocol
- **OpenTimestamps Client**: https://github.com/opentimestamps/opentimestamps-client
- **OpenZeppelin Contracts**: https://github.com/OpenZeppelin/openzeppelin-contracts
- **Arweave SDK**: https://github.com/ArweaveTeam/arweave-js

### Documentation

- **Arweave Docs**: https://docs.arweave.org/
- **Arbitrum Docs**: https://docs.arbitrum.io/
- **IPFS Docs**: https://docs.ipfs.tech/
- **pgvector**: https://github.com/pgvector/pgvector

---

{% hint style="info" %}
**Citation Format**: This whitepaper should be cited as:

INCIRIA Music Protocol Team. (2025). *INCIRIA: A Decentralized Protocol for Immutable Music Rights Verification*. Technical Whitepaper v1.0.0.
{% endhint %}
