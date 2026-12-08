# Sustainable Commercial License (SCL)

**Accessible software. Sustainable development. Protected authorship.**

The Sustainable Commercial License is a reusable software license designed to make independent software development financially sustainable while keeping the software accessible to individuals and smaller businesses.

Everyone receives access to the same functionality. Whether payment is required depends on the user's annual business turnover, not on which features they use. The creator chooses the currency and threshold when adopting the license.

## How it works

- Below the configured annual turnover threshold, use is free, including commercial use.
- At or above the threshold, a valid paid commercial license is required.
- Users may not modify the software itself or distribute modified versions, subject to independent rights under applicable law and third-party licenses.
- Users may redistribute unmodified copies with the completed license and required notices.
- Users may create, modify, publish, distribute and sell their own work, subject to the terms of the license.

The license is not an open-source license. It restricts software modification and conditions use on turnover. Source availability, if any, is determined by the software's distribution model.

## License text

The canonical text for version 1.0 is [versions/1.0.md](versions/1.0.md). The root [LICENSE](LICENSE) contains an identical copy of that template. The placeholders must be completed before the license is applied to software.

The license text may be reproduced and used to license software by anyone with the right to license that software, as specified in its adoption provision. This repository presents the license template; the uncompleted template is not a software license grant for this repository. No separate license for the ancillary repository documentation is specified in this example.

## Adopting SCL 1.0

1. Copy the canonical license text into your project's `LICENSE` or `LICENSE.md` file.
2. Complete all four license parameters: licensor, licensed software and applicable releases, currency (ISO 4217 code), and annual turnover threshold (a positive amount).
3. Keep the substantive license terms unchanged. Include the completed license with every covered distribution.
4. Provide a way for users who require a paid commercial license to obtain one. State the licensee, validity period and covered software versions in the purchase confirmation.
5. Keep a record of the completed license that accompanies each release. Later changes to parameters do not alter the terms of copies previously supplied.

### Examples

| Currency | Annual turnover threshold | Completed example                       |
|----------|--------------------------:|-----------------------------------------|
| USD      |                    50,000 | [USD-50000.md](examples/USD-50000.md)   |
| EUR      |                   100,000 | [EUR-100000.md](examples/EUR-100000.md) |

Both examples are illustrative and use a fictional software name and licensor. They differ only in their currency and turnover threshold.
