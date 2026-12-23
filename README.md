# Independent security researcher & software engineer

I work independently on software, computational mathematics, and defensive cybersecurity. My research prioritizes reproducible experiments, verifiable evidence, and honest reporting of unresolved problems.

## Research

### [NextFFT Lab](https://github.com/so-s1m0n/NextFFTlab)

My primary research question is how to turn the theoretical advances in OpenAI's November 24, 2026 preprint, *The logarithmic exponent of finite Fourier transforms*, into practically faster algorithms. This is an independent study, not an OpenAI-affiliated project.

- Verified exact agreement with the classical Walsh–Hadamard transform on 512 independent inputs of length 256 over a finite field.
- Optimized the fixed Python prototype from 7.718 s to 0.679 s on the same batch. The classical baseline was 0.0772 s; the prototype remains slower.
- The eight-axis template requires 24 axis-transform calls per independent row, failing the condition for a cost-saving recursion. Finding a valid saving construction remains open.
- The Phase 2 research preview candidate documented 284 passing tests, including the pinned Z3 regression.

[Phase 2 report](https://github.com/so-s1m0n/NextFFTlab/blob/main/docs/PHASE2_REPORT.md) · [Recursion constraints](https://github.com/so-s1m0n/NextFFTlab/blob/main/docs/RECURSION_GATE.md)

### Defensive cybersecurity

I investigate rigorous AI-assisted experimentation for defensive threat hunting, including evidence correlation across heterogeneous telemetry. My proposed evaluation criteria are detection accuracy, false-positive rates, evidence traceability, and human-reviewed conclusions. Experiments are limited to isolated, authorized environments.

### Childcare engineering (separate personal project)

I explore privacy-conscious software for everyday caregiving, focusing on accessible record entry and reducing duplicate work. This is separate from my proposed Voyager research.
