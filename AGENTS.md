## Code Review Rules

For the automatic Codex review of pull requests. The merge lane's rules are in terminaldeck's
`factory/rules/wrath.md` (rules 7 and 8); this section repeats what a reviewer needs.

- Blocking: a P0 or P1 finding on the current head commit, and a security finding with a
  concrete exploit path (say the path). Everything below that is a non-blocking note: P2, P3,
  style, naming and suggestions. Do not raise a note to P1 to make it stick.
- High risk: a change that touches DNS, domains, the network or Vercel project config; a secret
  or the list of secret names; sign-in; payments; a data migration or a delete; these rules or
  the other agent rules in this file; or anything you are unsure about. Say when a pull request
  is High, even with no finding.
- Everything else is Medium or Low.
