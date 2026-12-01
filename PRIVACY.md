# FreeXed privacy

FreeXed has no analytics, advertising, account system, remote configuration,
WebView or file upload. Paths, results and diagnostic output remain in app memory. The native attribute API performs the scoped removal; system tools perform read-only diagnostics.
Preferences in the per-user `com.freexstudio.FreeXed` defaults domain store
onboarding and Quick Action consent. A short-lived worker lock lives in the
user's Library/Caches/com.freexstudio.FreeXed directory. The Finder action ships inside the app. During migration, FreeXed moves its recognized legacy Automator launcher to Trash.

**Report a Bug** opens a draft addressed to admin@freexstudio.com. You can review,
edit and send it in your email app. The report includes the FreeXed release and
build, macOS version, operation stage, counts and available FreeXed error details.
Selected filenames, full paths, file contents and Mac-wide logs are excluded. If
email is unavailable, you can copy the report instead.

Fonts, icons and donation configuration are bundled. Website, email and payment
links open in the user's chosen external applications only after a click. Those
external services have their own privacy policies. The read-only
Gatekeeper assessment invokes Apple's system tool, which may consult Apple
trust services under macOS settings. FreeXed does not implement file uploads. Copying a donation address
writes that address to the system clipboard. FreeXed never reads a wallet,
collects payment details, requests an administrator password or initiates a transfer.
