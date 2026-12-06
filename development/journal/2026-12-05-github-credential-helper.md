# Getting GitHub pushes working from ACA

**December 5, 2026 — late evening**

The first public release had been committed locally, but ACA could not push it from its normal command environment. Git reported that it could not read a GitHub username. The replacement token was already stored securely on ABS; the problem was that Git had no credential helper configured to use that store.

We initially went down the wrong path by trying to inspect the stored Secret Service entry. Automatic review stopped that command because it could print the token. That was a useful boundary: the goal was to let Git use the credential, not to reveal it to us.

The correction came from inspecting Git's ordinary configuration and installed helper programs. The native `git-credential-libsecret` helper was already present, but Git was not configured to call it. We configured Git to use `libsecret` and to include the GitHub repository path when looking up the credential. No token was displayed, copied, regenerated, or placed in the repository.

With that change, ACA pushed the existing commit. An authenticated fetch dry-run succeeded; GitHub showed the expected commit on `main`, the working checkout was synchronized, and the repository was confirmed public. The lesson was to fix the missing link between Git and the existing credential store rather than retrieve or replace the credential.
