# Getting GitHub pushes working from ACA

**December 5, 2026 — late evening**

The first public release had been committed locally, but ACA could not push it from its normal command environment. Git reported that it could not read a GitHub username. A replacement credential was already available through secure local storage; Git was not configured to use the existing helper.

We initially went down the wrong path by trying to inspect the stored credential entry. Automatic review stopped that command because it could print the token. That was a useful boundary: the goal was to let Git use the credential, not to reveal it to us.

The correction came from inspecting Git's ordinary configuration and installed helper programs. A native helper was already available. Configuring Git to use the existing helper resolved the missing link, without inspecting the credential itself. No token was displayed, copied, regenerated, or placed in the repository.

With that change, ACA pushed the existing commit. An authenticated fetch dry-run succeeded; GitHub showed the expected commit on `main`, the working checkout was synchronized, and the repository was confirmed public. The lesson was to fix the missing link between Git and the existing credential store rather than retrieve or replace the credential.
