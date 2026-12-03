# Security policy

## Reporting a problem
If you find a security issue, or a copy of this software being distributed with changes (for example with
added scripts or advertising), please **do not open a public issue**. Report it privately:

* GitHub: **Security → Report a vulnerability** on this repository (private advisory), or
* LinkedIn message to the author: https://www.linkedin.com/in/ishtiaqeee

You will get a reply as soon as possible.

## How the app protects users
* Runs entirely in the browser; it collects no data, has no accounts and makes no network requests
  except loading its own files.
* A strict Content-Security-Policy allows only the app's own script and stylesheet, so injected or
  remote code cannot run.
* Imported circuit files are validated before use; they cannot run code.
* Each release lists the SHA-256 of the offline file in `download/SHA256SUMS.txt` and the README,
  so you can confirm you have the genuine, unmodified file.

## Supported version
Only the latest release published in this repository is supported.
