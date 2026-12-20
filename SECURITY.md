# Security Policy

## Reporting a Vulnerability

Please do **not** report security vulnerabilities through public GitHub issues.

Email **support@locize.com** ([Locize](https://www.locize.com) is the company of the i18next maintainers); vulnerability reports are treated with priority.

Where enabled, you can also use GitHub's private vulnerability reporting: open the **Security** tab of the affected repository and click **Report a vulnerability**.

Please include:

- a description of the issue and its impact
- steps to reproduce or a proof of concept
- affected package(s) and version(s)

If not AI slop or spam, you will normally receive a first response within a few business days. Please give us a reasonable amount of time to release a fix before any public disclosure.

## What i18next trusts

What counts as a vulnerability in i18next, and in the plugins and libraries that run with it in your app, depends on where the input comes from:

- **Trusted:** the keys, translations and options your app passes in. They come from your app, and i18next relies on them.
- **Not trusted:** the values your app passes in to be inserted into a translation (`{{name}}` in `t('greeting', { name })`), and what i18next and its plugins take from outside themselves: language codes, wherever they come from (`lng`, `changeLanguage()`, a language detector), and the languages, namespaces and missing keys that i18next-http-middleware receives in a request.

Translations from translators, a crowd or a translation management system count as your app's translations. Checking them before they ship is the job of your app or of the tool they come from.

A report that needs a key, a translation or an option that an attacker controls is therefore not a vulnerability. Please open it as an ordinary issue: it is fixed like any other once a real app hits it (see [CONTRIBUTING.md](https://github.com/i18next/.github/blob/master/CONTRIBUTING.md)). An untrusted input that gets out of its place is a vulnerability, such as markup in a value that passes the default escaping, syntax inside a value that i18next resolves although `skipOnVariables` is on, an option a value changes, or a language code that reaches a file path or a URL: report it privately as described above. The settings that turn this protection off are in the [security notes](https://www.i18next.com/misc/security-notes).

If your app builds a key from outside input, check that input first: see [keys from outside input](https://www.i18next.com/overview/api#keys-from-outside-input).

### i18next-cli and the other build tools

i18next-cli reads source code, also from an outside pull request in a CI, in a pre-commit hook or in an editor, where nobody would run that code. So the rule above does not carry over as it is:

- **Trusted:** what the CLI runs as code: its config (`i18next.config.ts` runs at start), its command line, and resource files in JS or TS format, which are your project's own code and run when the CLI loads them.
- **Data:** the source code it scans, with its keys, namespaces and default values, and resource files in JSON or YAML. The scanned source code is never run, the CLI never writes outside the configured output paths, and no input changes a prototype.

A report that breaks one of these three promises is a vulnerability: report it privately as described above. A crafted source that only makes the CLI slow or hungry for memory is not; please open an ordinary issue.

If you run `extract` on an outside pull request, take the config and any JS or TS resource files from your own branch: they are code.

The same holds for the other i18next tools that run at build time, such as i18next-resources-for-ts, i18next-gettext-converter and i18next-v4-format-converter: what they run is code (their command line, a module it names, resource files in JS or TS), and the files they convert are data.

## Supported Versions

Security fixes are applied to the latest major version of each package.
