# Security Engineering Roadmap

A personal, evolving learning path in systems programming, Linux, networking, vulnerability research, machine learning and AI security.

## Purpose

This roadmap complements university study in cybersecurity and artificial intelligence, as well as certification preparation, with hands-on engineering. The projects are educational, not claims of professional expertise or production-ready security products. Work is performed on owned or explicitly authorized systems, with synthetic or public datasets.

## Project index

| # | Project | Main language(s) | Level | Status |
|---|---|---|---|---|
| 01 | Hexdump | C | 1/5 | Planned — next |
| 02 | File Integrity Monitor | C, Python | 2/5 | Planned |
| 03 | Linux Security Auditor | Bash, Python | 2/5 | Planned |
| 04 | Mini Unix Shell | C | 3/5 | Planned |
| 05 | TCP Client-Server | C | 2/5 | Planned |
| 06 | HTTP Server | C | 3/5 | Planned |
| 07 | Network Packet Analyzer | C, Python | 3/5 | Planned |
| 08 | Secure Client-Server | C, Python | 4/5 | Planned |
| 09 | ELF Binary Analyzer | C, Python | 4/5 | Planned |
| 10 | Binary Security Laboratory | C, Assembly, Python | 4/5 | Planned |
| 11 | File Format Fuzzer | Python, C | 4/5 | Planned |
| 12 | Mini Linux Debugger | C, Assembly | 5/5 | Planned |
| 13 | Web Application Security Lab | Python, JavaScript, SQL | 3/5 | Planned |
| 14 | ML Intrusion Detection | Python | 5/5 | Planned |
| 15 | LLM Security Laboratory | Python | 5/5 | Planned |
| 16 | Machine Learning from Scratch | Python, NumPy | 2/5 | Planned |
| 17 | Neural Network from Scratch | Python, NumPy | 3/5 | Planned |
| 18 | Phishing URL Classifier | Python, scikit-learn | 3/5 | Planned |
| 19 | Security Log Anomaly Detector | Python, pandas, scikit-learn | 3/5 | Planned |
| 20 | Malware Static Classification | Python, scikit-learn | 4/5 | Planned |
| 21 | Adversarial Machine Learning Lab | Python, PyTorch | 5/5 | Planned |

Detailed specifications: [Project specifications](docs/projects.md).

Progress log: [Learning journal](docs/progress.md).

## Learning tracks

The 21 projects are grouped into four complementary areas. Project numbers are stable identifiers, not a mandatory chronological order.

| Track | Projects | Focus |
|---|---|---|
| Security Engineering | 01–13 | Systems, Linux, networking, binary and web security |
| AI Engineering | 16, 17 | Mathematical foundations, ML algorithms and neural networks |
| AI for Cybersecurity | 18, 19, 20, 14 | URL, log, executable and network-traffic classification or anomaly detection |
| Security of AI | 21, 15 | Model robustness and security of LLM applications |

### Suggested progression

| Stage | Security Engineering | AI and applied security |
|---|---|---|
| Foundations | 01–04 | Python, NumPy, mathematics and basic statistics; then 16 |
| Networks and learning algorithms | 05–08 | 17, 18 after HTTP/DNS foundations; 19 after 03 and 16 |
| Advanced systems and web security | 09–13 | 20 after 09 and 16; 14 after 07 and 16 (19 is useful preparation) |
| AI security specialization | Consolidate relevant prerequisites | 21 after 16 and 17; 15 after web security, neural-network and LLM/RAG foundations |

The tracks may be studied in parallel as university topics and prerequisites permit. Finish one active milestone before expanding scope; do not treat the table as a deadline or require simultaneous project work. Hexdump remains the initial systems project. The introductory AI track starts once basic Python and mathematics are in place.

## Development method

1. Define scope, requirements and acceptance criteria.
2. Study prerequisites and design the solution.
3. Implement incrementally; explain the code and record decisions.
4. Test normal inputs, edge cases and failures; review memory safety and security.
5. Document usage, architecture, trade-offs and limitations.
6. Review the repository and its history for sensitive information before publication.
7. For AI projects, document dataset provenance and licensing, baseline comparisons, data splits, leakage prevention, metrics, random seeds and limitations. Keep preprocessing fitted to training data and preserve an independent evaluation set. Security experiments use only owned or explicitly authorized isolated environments and permitted data.

A project is complete when its agreed MVP works, tests pass, documentation is reproducible and limitations are explicit. Advanced features are optional and should not block an MVP.

## Incremental study handbooks

Each project includes a growing study handbook maintained alongside its milestones. See the [learning handbook conventions](docs/learning-handbook.md).

## Learning resources

- [Linux manual pages](https://man7.org/linux/man-pages/)
- [Pro Git](https://git-scm.com/book/en/v2)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- [OpenSSL documentation](https://docs.openssl.org/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [Python tutorial](https://docs.python.org/3/tutorial/)
- [NumPy user guide](https://numpy.org/doc/stable/user/)
- [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html)
- [PyTorch tutorials](https://pytorch.org/tutorials/)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [NIST AI Resource Center](https://airc.nist.gov/)

The order and difficulty ratings are estimates and may change as the projects progress. Only publicly available project links are listed here.
