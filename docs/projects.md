# Project specifications

These are provisional learning specifications. Estimated hours refer to focused practice, not deadlines. Each MVP is independently reviewable; optional extensions can follow after the acceptance criteria are met. Project identifiers are stable, not a mandatory execution order. See the README for the parallel learning tracks and suggested dependencies.

## 01. Hexdump

- **Languages and tools:** C; Python for tests
- **Difficulty:** 1/5
- **Estimated effort:** 6–10 h
- **Prerequisites:** Binary representation, arrays, pointers, argc/argv, stdio
- **MVP:** Read a binary file in 16-byte chunks; show offsets, hex and ASCII; handle empty files, partial rows and errors.
- **Acceptance criteria:** Compare output with known fixtures; verify exit status, large-file streaming and clean sanitizer runs.
- **Optional extensions:** Configurable width, offset and length; stdin; binary comparison.
- **Status:** Planned

## 02. File Integrity Monitor

- **Languages and tools:** C; Python; OpenSSL EVP or another maintained hash library
- **Difficulty:** 2/5
- **Estimated effort:** 12–20 h
- **Prerequisites:** Filesystem traversal, stat, hashing, data structures, allocation
- **MVP:** Recursively inventory regular files; record SHA-256 baseline; report additions, deletions and modifications; handle unreadable files and symlinks explicitly.
- **Acceptance criteria:** Use a temporary directory with known mutations; verify hashes and all change classes; document baseline trust and race limitations.
- **Optional extensions:** Linux inotify; structured reports; authenticated baseline.
- **Status:** Planned

## 03. Linux Security Auditor

- **Languages and tools:** Bash, Python
- **Difficulty:** 2/5
- **Estimated effort:** 25–40 h
- **Prerequisites:** Users/groups, permissions, systemd, SSH, networking, logs
- **MVP:** Read-only checks for account policy, SUID/SGID, permissions, services, listening ports, SSH settings, firewall and authentication logs; report findings with evidence and recommendations.
- **Acceptance criteria:** Test on owned Linux VMs with known safe and intentionally misconfigured settings; distinguish unavailable checks from passes.
- **Optional extensions:** Machine-readable reports, distro adapters, configurable rule set.
- **Status:** Planned

## 04. Mini Unix Shell

- **Languages and tools:** C
- **Difficulty:** 3/5
- **Estimated effort:** 25–40 h
- **Prerequisites:** Processes, signals, descriptors, fork/exec/wait
- **MVP:** Parse simple commands; run external programs and built-ins; implement pipes, redirection and exit status; handle errors and signals.
- **Acceptance criteria:** Compare selected behavior against a reference shell; test invalid commands, pipes, descriptor leaks and cleanup.
- **Optional extensions:** Background jobs, environment expansion, quoting and job control.
- **Status:** Planned

## 05. TCP Client-Server

- **Languages and tools:** C; Python for tests
- **Difficulty:** 2/5
- **Estimated effort:** 15–25 h
- **Prerequisites:** TCP byte streams, sockets, byte order, framing
- **MVP:** Implement client/server with explicit length-delimited messages, partial I/O handling, limits, timeout and disconnect handling on loopback.
- **Acceptance criteria:** Test fragmented and combined messages, truncated input, limits and repeated connections; verify resource cleanup.
- **Optional extensions:** Concurrency and structured logging.
- **Status:** Planned

## 06. HTTP Server

- **Languages and tools:** C
- **Difficulty:** 3/5
- **Estimated effort:** 25–40 h
- **Prerequisites:** TCP, HTTP grammar, parsing, filesystem paths
- **MVP:** Serve static files from a dedicated document root using a documented subset of HTTP/1.0; implement GET/HEAD, status codes, bounded parsing and safe path handling.
- **Acceptance criteria:** Test malformed and oversized requests, method handling, correct response lengths and attempts to escape the document root in a local lab.
- **Optional extensions:** Selected HTTP/1.1 behavior; concurrency; improved parser tests.
- **Status:** Planned

## 07. Network Packet Analyzer

- **Languages and tools:** C, libpcap; Python
- **Difficulty:** 3/5
- **Estimated effort:** 30–50 h
- **Prerequisites:** Ethernet, ARP, IPv4, TCP, UDP, ICMP, endianness
- **MVP:** Read offline PCAP files; decode supported headers with bounds checks; print fields, filters and protocol statistics.
- **Acceptance criteria:** Use synthetic or permitted captures; compare decoded fields with Wireshark; handle truncated packets without invalid memory access.
- **Optional extensions:** Authorized lab live capture, JSON/CSV export, IPv6.
- **Status:** Planned

## 08. Secure Client-Server

- **Languages and tools:** C, OpenSSL; Python for tests
- **Difficulty:** 4/5
- **Estimated effort:** 30–50 h
- **Prerequisites:** TCP, TLS, PKI, X.509, authentication, threat modeling
- **MVP:** Extend TCP application with TLS 1.3, certificate chain and peer identity verification, mutual authentication, safe credential handling and application replay protection where justified.
- **Acceptance criteria:** Test trusted and untrusted certificates, wrong identities, missing client certificate, expired credentials and rejected unauthorized/repeated operations; document threat model.
- **Optional extensions:** Certificate rotation and deployment automation.
- **Status:** Planned

## 09. ELF Binary Analyzer

- **Languages and tools:** C; Python
- **Difficulty:** 4/5
- **Estimated effort:** 25–40 h
- **Prerequisites:** Compilation/linking, ELF layout, virtual memory, byte order
- **MVP:** Parse selected ELF64 headers, sections, segments, symbols, entry point and dynamic dependencies; report observable hardening properties such as NX, PIE and RELRO.
- **Acceptance criteria:** Compare owned test binaries with readelf; handle unsupported formats, malformed offsets and truncated files safely.
- **Optional extensions:** ELF32 and additional architectures; richer reports.
- **Status:** Planned

## 10. Binary Security Laboratory

- **Languages and tools:** C, Assembly, Python
- **Difficulty:** 4/5
- **Estimated effort:** 40–60 h
- **Prerequisites:** Stack/heap, calling conventions, compiler protections, GDB
- **MVP:** Create isolated educational examples of memory safety errors in self-authored programs; examine diagnostics and mitigations; implement corrected versions.
- **Acceptance criteria:** Demonstrate reproducible local sanitizer findings and passing regression tests after fixes; document ASLR, NX, PIE and stack canaries without targeting real systems.
- **Optional extensions:** Compare ARM64 and x86-64 behavior; extend defensive analysis.
- **Status:** Planned

## 11. File Format Fuzzer

- **Languages and tools:** Python, C; AFL++/libFuzzer for comparison
- **Difficulty:** 4/5
- **Estimated effort:** 25–40 h
- **Prerequisites:** Parsers, subprocesses, coverage, sanitizers
- **MVP:** Build a local harness for an owned parser; generate and mutate inputs; apply execution limits; capture crashes and reproducer inputs.
- **Acceptance criteria:** Seed deterministic runs; verify timeout and crash classification using controlled test fixtures; document coverage and limitations.
- **Optional extensions:** Coverage-guided comparison with established fuzzers; corpus minimization.
- **Status:** Planned

## 12. Mini Linux Debugger

- **Languages and tools:** C, Assembly
- **Difficulty:** 5/5
- **Estimated effort:** 40–60 h
- **Prerequisites:** ptrace, signals, process state, architecture-specific registers
- **MVP:** Implement a debugger for self-authored child processes on Linux; inspect registers and memory; support basic breakpoints and single-step execution.
- **Acceptance criteria:** Compare behavior with GDB on small owned programs; verify signal handling and safe target cleanup.
- **Optional extensions:** Symbol resolution and support for another architecture.
- **Status:** Planned

## 13. Web Application Security Lab

- **Languages and tools:** Python, JavaScript, SQL; Flask, SQLite
- **Difficulty:** 3/5
- **Estimated effort:** 30–50 h
- **Prerequisites:** HTTP, sessions, databases, access control, browser security
- **MVP:** Build an isolated educational web application with deliberately flawed and corrected examples of authentication, injection, XSS, CSRF and access control; document mitigations.
- **Acceptance criteria:** Run local regression tests that distinguish flawed and corrected behavior; verify session cookie configuration and authorization boundaries; do not deploy vulnerable variants publicly.
- **Optional extensions:** Containerized lab and OWASP-based review.
- **Status:** Planned

## 14. ML Intrusion Detection

- **Track:** AI for Cybersecurity
- **Languages and tools:** Python, pandas, scikit-learn
- **Difficulty:** 5/5
- **Estimated effort:** 40–70 h
- **Prerequisites:** Projects 07 and 16 or equivalent knowledge; statistics, classification, feature engineering, network traffic; project 19 is useful preparation
- **MVP:** Use a public licensed dataset; establish baselines, preprocess data, train supervised and anomaly detection models; compare precision, recall, F1 and ROC-AUC.
- **Acceptance criteria:** Keep training/test data separate, avoid leakage, document class imbalance and false positives, reproduce metrics using fixed seeds.
- **Optional extensions:** Temporal validation, drift and additional models.
- **Status:** Planned

## 15. LLM Security Laboratory

- **Track:** Security of AI
- **Languages and tools:** Python
- **Difficulty:** 5/5
- **Estimated effort:** 40–60 h
- **Prerequisites:** Python, projects 13 and 17 or equivalent knowledge; LLM applications, embeddings, RAG, access control, evaluation; project 21 is complementary
- **MVP:** Create a local test application with synthetic data; evaluate prompt injection, retrieval boundaries, tool isolation and output validation; compare mitigations.
- **Acceptance criteria:** Use a reproducible synthetic benchmark with benign and adversarial inputs; measure security and utility; verify no real secrets or external side effects.
- **Optional extensions:** Expanded benchmark, cost/latency analysis and additional defensive designs.
- **Status:** Planned

## 16. Machine Learning from Scratch

- **Track:** AI Engineering
- **Languages and tools:** Python, NumPy; pytest; scikit-learn for reference comparisons only
- **Difficulty:** 2/5
- **Estimated effort:** 25–40 h
- **Prerequisites:** Python fundamentals, vectors and matrices, elementary probability, derivatives
- **MVP:** Implement linear regression, logistic regression and k-nearest neighbors; implement gradient descent, feature scaling and basic evaluation metrics; train and evaluate on small public or synthetic datasets.
- **Acceptance criteria:** Test against hand-calculated examples and reference implementations; verify gradient calculations and convergence; fit preprocessing only on training data; report reproducible held-out results.
- **Optional extensions:** Regularization, cross-validation, numerical stability, decision trees.
- **Status:** Planned

## 17. Neural Network from Scratch

- **Track:** AI Engineering
- **Languages and tools:** Python, NumPy; pytest; PyTorch for reference comparisons
- **Difficulty:** 3/5
- **Estimated effort:** 30–50 h
- **Prerequisites:** Project 16 or equivalent knowledge; matrix multiplication, chain rule, partial derivatives
- **MVP:** Implement a small multilayer perceptron with forward propagation, nonlinear activations, loss, backpropagation and gradient-based training without a deep learning framework; evaluate on a small classification dataset.
- **Acceptance criteria:** Compare analytical gradients with finite differences; test tensor shapes and loss behavior; reproduce training and held-out evaluation; compare with a simple reference baseline.
- **Optional extensions:** Mini-batches, regularization, optimizer comparison, equivalent PyTorch model.
- **Status:** Planned

## 18. Phishing URL Classifier

- **Track:** AI for Cybersecurity
- **Languages and tools:** Python, pandas, scikit-learn
- **Difficulty:** 3/5
- **Estimated effort:** 20–35 h
- **Prerequisites:** Project 16 or equivalent knowledge; URLs, HTTP and DNS fundamentals; classification metrics
- **MVP:** Extract lexical features from inert URL strings in licensed public or synthetic datasets; train a simple classifier and compare with a non-ML baseline. Analyze URLs offline without visiting them.
- **Acceptance criteria:** Deduplicate and separate related domains across splits where feasible; fit preprocessing on training data; report precision, recall, F1, confusion matrix and false-positive examples; document dataset bias and limitations.
- **Optional extensions:** Temporal holdout, threshold calibration, interpretable feature analysis.
- **Status:** Planned

## 19. Security Log Anomaly Detector

- **Track:** AI for Cybersecurity
- **Languages and tools:** Python, pandas, scikit-learn
- **Difficulty:** 3/5
- **Estimated effort:** 25–40 h
- **Prerequisites:** Projects 03 and 16 or equivalent knowledge; Linux authentication logs, statistics, time windows
- **MVP:** Parse synthetic or authorized sanitized Linux log records; aggregate event counts into time windows; compare a simple statistical threshold with an unsupervised anomaly detector such as Isolation Forest.
- **Acceptance criteria:** Inject labeled synthetic anomalies for evaluation; use a time-ordered split; report detection rate, false alerts and limitations; handle malformed records without exposing sensitive data.
- **Optional extensions:** Structured journal exports, drift monitoring, alert explanations and configurable thresholds.
- **Status:** Planned

## 20. Malware Static Classification

- **Track:** AI for Cybersecurity
- **Languages and tools:** Python, pandas, scikit-learn; C for optional benign feature extraction
- **Difficulty:** 4/5
- **Estimated effort:** 30–50 h
- **Prerequisites:** Projects 01, 09 and 16 or equivalent knowledge; executable formats, static features, classifier evaluation
- **MVP:** Train and evaluate classifiers on licensed public pre-extracted executable features; inspect harmless self-authored binaries to understand feature semantics. No acquisition or execution of live malware is required.
- **Acceptance criteria:** Document executable format and feature provenance; remove duplicates; avoid train/test leakage and use family- or time-aware splits where metadata permits; compare a simple baseline with a trained model; report class imbalance and false positives.
- **Optional extensions:** Feature importance, format-specific benign feature extraction, dataset shift analysis.
- **Status:** Planned

## 21. Adversarial Machine Learning Lab

- **Track:** Security of AI
- **Languages and tools:** Python, NumPy, PyTorch
- **Difficulty:** 5/5
- **Estimated effort:** 35–55 h
- **Prerequisites:** Projects 16 and 17 or equivalent knowledge; gradients, optimization, generalization, threat modeling
- **MVP:** Train a small classifier on synthetic or licensed educational data; study controlled input perturbations and training-data corruption on the learner's own model; compare robustness and clean-data performance before and after defensive changes.
- **Acceptance criteria:** Define the threat model and perturbation constraints; use reproducible seeds and held-out data; report clean and perturbed accuracy, limitations and defense trade-offs; keep experiments local and isolated from real systems.
- **Optional extensions:** Robustness benchmarks, sensitivity analysis, comparison of defensive training methods.
- **Status:** Planned
