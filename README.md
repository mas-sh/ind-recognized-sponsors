# IND recognised sponsors

This repository lists employers recognised as sponsors by the Dutch Immigration and Naturalisation Service (IND). The NL Visa Checker browser extension uses the list to highlight LinkedIn job listings when the employer’s name matches a sponsor. You can check an employer’s current status in the [IND public register of recognised sponsors](https://ind.nl/en/public-register-recognised-sponsors).

## List format

Each entry in [sponsors.json](./sponsors.json) has a `name` for the employer’s registered name and a `keys` array for other names the same employer uses, such as a shorter name on LinkedIn. For example, this entry also matches the company name without “B.V.”.

```json
{
  "name": "Advanced Automated Equipment B.V.",
  "keys": ["Advanced Automated Equipment"]
}
```

## Contribute a correction or a new sponsor

1. Look up the employer in the IND register to confirm its registered name. Search `sponsors.json` to see whether it already has an entry.
2. Fork this repository and edit `sponsors.json`. To correct a name or add an alias, update the existing entry. To add a new sponsor, add an object to the list using the format above. Use `[]` if you don’t know of any aliases.
3. Commit your change to your fork and open a pull request against this repository. Describe what you changed and include the name you found in the IND register. If you added an alias, a link to the employer’s LinkedIn page or website helps reviewers verify it.
