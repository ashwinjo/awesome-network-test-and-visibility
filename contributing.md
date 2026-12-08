# Contribution Guidelines

Thank you for helping. Nobody knows every tool in this field, so every addition and correction makes the list more useful for everyone.

## Adding a tool

1. Find the right section. Place the tool at the OSI layer where it mainly operates (L1, L2-L3, or L4-L7), or in AI Infrastructure and Application Testing, Network Emulation and Impairment, Network Visibility, or Network Security Testing.
2. Put it in the **Free & Open Source** group or the **Commercial** group. Open-core tools go in Free & Open Source, with a note on the paid edition.
3. Use this format, on one line:

   ```
   - [Tool Name](https://official-link) - One short sentence on what it does. `Form factor`
   ```

   Form factor tags: `HW`, `SW`, `VE`, `SaaS`, `Container`, `Lib`.
4. Link to the official product page or the canonical source repository.
5. Keep descriptions factual. Leave out marketing claims such as "best" or "industry-leading".
6. Add one tool per pull request where possible, and say briefly why it belongs.

## What fits

- Traffic and packet generators, protocol emulators, load testers, and network emulators.
- L1 testers for PHY, optics, cables, FEC, BER, and timing.
- AI infrastructure and AI application test tools.
- Security test tools: attack and traffic emulation, protocol fuzzers, and breach and attack simulation.
- Automation frameworks and APIs built for network testing.
- Network visibility: taps, bypass switches, packet brokers, and packet capture and analysis.

## What does not fit

- General IT monitoring or APM products that do not work with network traffic.
- Inactive projects, unless they are still widely used.
- Tools intended mainly for unauthorized scanning or disruption.

## Corrections

Products get renamed, acquired, and retired. If you see a broken link, an outdated name, or a wrong description, please open an issue or a small pull request. That is one of the most useful contributions you can make.

## Vendors

Vendors are welcome to add or update their own products. Please follow the same format and factual tone as everyone else.

## Code of conduct

Be kind and assume good intent. Everyone here is learning.
