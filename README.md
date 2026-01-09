# Cryptography & Protocol Analysis

> *Note: Due to the security nature and sponsorship of this project (NSA), the source code for the analysis environment is not hosted here. This repository serves as a technical case study and architectural overview of the research performed.*

## 📌 Formal Analysis of Space Data Link Security Protocol – Extended Procedure (SDLSP-EP)

## 📝 Overview
This project was developed as a **Capstone Project sponsored by INSuRE-E**, providing the opportunity to work directly with the **National Security Agency (NSA)**. The research investigates the cryptographic protections of the Space Data Link Security Protocol – Extended Procedure (SDLSP-EP). As space communications become increasingly targeted by modern cyber threats, this research aims to formally analyze the security logic of space protocols to identify potential vulnerabilities.

## ⚙️ Methodology 
The analysis followed a structured formal methods approach:
- **Protocol Identification:** Reviewing CCSDS technical standards to extract security functions.
- **Feature Isolation:** Focusing on the **Over the Air Rekeying (OTAR)** and **Rekey Security Association (SA)** features.
- **Environment Setup:** Building a Linux-based environment (WSL/VM) to run symbolic cryptographic analysis tools.
- **Model Generation:** Translating protocol message exchanges into CPSA strands.
- **Shape Interpretation:** Analyzing resulting cryptographic "shapes" to identify if an attacker could influence the communication.

## 🛠️ Tools & Technologies
- **CPSA (Cryptographic Protocol Shapes Analyzer):** Symbolic tool for testing protocol security.
- **Haskell:** Underlying language and libraries (Cabal, Ghcup) for the analyzer logic.
- **Linux/WSL:** Build and execution environment.

## 💻 Implementation 
The implementation involved abstracting the protocol to its essential security traffic:
1. **Role Definition:** Established the `Ground Station` (initiator) and `Space Object` (responder).
2. **Variable Assignment:** Defined challenges, key IDs, and secret keys encrypted with a master key.
3. **Trace Mapping:** Wrote the `send` and `recv` logic for the OTAR command sequence.
4. **Abstraction:** Removed non-security headers to focus the tool's logic purely on the cryptographic handshake.

## 📊 Results / Findings
- **Authentication Vulnerability:** Analysis demonstrated that a Space Object may be unable to verify the true authenticity of the Ground Station during rekeying.
- **Replay Attack Risk:** The protocol logic is susceptible to attackers capturing and replaying old OTAR messages.
- **Security Concern:** Lack of communication authenticity allows for potential unauthorized rekeying of the space object.

## 🖼️ Screenshots / Diagrams

### Architecture Diagram
<img width="700" height="600" alt="SA" src="https://github.com/user-attachments/assets/4b44a052-fe81-4f59-b8be-73f0a02fc915" />

### CPSA Shape Analysis
<img width="300" height="400" alt="1" src="https://github.com/user-attachments/assets/bb318ef6-2da3-4fa5-9630-27a4fd8bf5ae" />
<img width="300" height="400" alt="2" src="https://github.com/user-attachments/assets/baa50ee4-652d-40cb-a03e-673d0ae1b8c9" />

## 💡 Challenges & Lessons Learned
- **Tooling Hurdles:** Navigating Haskell-based library dependencies for CPSA requires rigorous environment configuration.
- **Logic Modeling:** Learned that formal analyzers require "stripping" a protocol to its barest security essentials to avoid noise.

## 📚 References 
[![Protocol Reference](https://img.shields.io/badge/Protocol-SDLSP--EP_Blue_Book-blue?style=flat-square&logo=read-the-docs)](https://public.ccsds.org/Pubs/355x1b1.pdf)

---
*This research was completed as part of an **INSuRE-E Sponsored Capstone Project** in collaboration with the **National Security Agency (NSA)**.*
