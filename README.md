# NUEL

### NUme Universal Execution Layer

**The first system that understands the INTENTION of code, not its syntax.**

Semantic translation - Program fusion - Universal DNA

---

## What is NUEL?

NUEL is an AI-powered universal execution layer. Where every existing compiler and transpiler works at the level of syntax, NUEL operates at the level of semantic intention - what a program does, independent of how it is written.

Each program has an intention: sort data, validate input, secure a transaction. NUEL extracts this intention and stores it as a SemanticDNA - a universal, compact, language-agnostic representation that becomes the program genetic code.
---

## Why NUEL is different

| Capability | Classic compilers | Code LLMs (Copilot) | NUEL |
|---|:---:|:---:|:---:|
| Understands intention | No | Partial | Yes |
| Language-agnostic | No | Partial | Yes |
| Semantic DNA | No | No | Yes |
| Program fusion | No | No | Yes |
| Auto documentation | No | Partial | Yes |
| Auto testing | No | Partial | Yes |

NUEL is not a competitor to coding assistants - it is an infrastructure layer beneath them.

---

## The signature feature: semantic program fusion

NUEL can fuse two heterogeneous programs - even written in different languages - into a single coherent program that inherits the best of each.

Input A (Python):
```python
def valider_email(e): return "@" in e and "." in e
```

Input B (JavaScript):
```javascript
function formatName(name) { return name.trim().toLowerCase(); }
```

NUEL fusion output (Python):
```python
def validate_email_and_normalize_name(email, name):
    import re
    if not re.match(r"[^@]+@[^@]+\.[^@]+", email):
        return "Invalid email"
    normalized_name = name.lower().replace(" ", "")
    return f"{email},{normalized_name}"
```

NUEL did not concatenate the two functions. It understood both intentions, translated the JavaScript logic into Python, improved the email validator (from a naive check to a real regex), added error handling, and merged the parameters. This is genetic recombination at the semantic level.

Validated 06/06/2026 with Qwen2.5-72B-Instruct.

---

## Core concepts

### SemanticDNA
The heart of NUEL. A structured representation containing:
- intent - what the code does, in plain language
- domain - math, io, network, string, collection, logic, system
- paradigm - functional, imperative, declarative, object-oriented
- inputs / outputs - semantic parameters
- side_effects - what the code mutates outside its return
- complexity - O(1), O(n), O(n2)
- semantic_hash - a unique fingerprint of the intention

---

## Supported languages

Detection: Python, JavaScript, TypeScript, Rust, Java, Go, SQL, C, C++, COBOL.

---

## Roadmap

| Phase | Status | Highlights |
|---|---|---|
| v0.1 - today | In production | 9 languages, translation, DNA store, fusion |
| v0.2 - 3 months | In development | 20+ languages, advanced fusion, CLI |
| v0.5 - 6 months | Planned | SaaS, commercial API |
| v1.0 - 12 months | Vision | Universal, self-evolving code |

---

## Applications

NUEL targets the legacy modernization market first - billions of lines of COBOL, Fortran, and Visual Basic run in production at banks, governments, and industries, with disappearing expertise and astronomical maintenance costs.

- Banking & finance - modernize COBOL while preserving exact intention
- Aerospace - translate decades-old Fortran to modern languages
- Healthcare - make siloed R/Matlab algorithms interoperable
- Cloud / DevOps - automated language migration in CI/CD pipelines

---

## License

NUEL is released under the Business Source License 1.1 (BSL).

- Free for personal use, research, and evaluation
- Source code fully public
- Commercial use requires a license
- Converts to Apache 2.0 on 2031-06-06

See LICENSE for full terms.

---

## Authorship

NUEL was conceived and implemented by J. Nicolas Gueppoid. First operational semantic translation: 06 June 2026. See AUTHORS.md.

Contact: nuelprobox@gmail.com

---

NUEL - the first universal semantic layer for code.

It does not compile. It does not translate syntax. It understands what code means.
