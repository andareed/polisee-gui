# Polisee GUI v0.2.4

Warn on load when a policy export lacks action definitions, so incomplete action data cannot be mistaken for a usable policy definition.

- A prominent **Incomplete export — action definitions unavailable** warning appears immediately on load and stays visible while browsing and filtering.
- The warning counts affected actions, main policies and rules. Expand its details to see action references and follow links to the affected rules, including filtered subrules.
- Reference-only actions such as `<ACTION DISABLED="false" ID="synthetic-reference"/>` display **Action definition unavailable** and explain that their behavior cannot be determined. IDs and declared Enabled/Disabled states remain visible, independently of the Diagnostics toggle.
- Disabled references are also flagged. Named actions without parameters remain valid. A complete replacement clears the warning; a failed open preserves the current document and its warning.
- Uses polisee-lib v0.3.0 for shared detection in both `POLICY_FOLDER` and `RULES` exports.

## Missing action data: cause still to be identified

The cause of the missing action data in EyeSight's diagnostic (tech-support) output still needs to be identified. An action reference alone does not establish whether definitions were omitted from the diagnostic bundle or another export/extraction step failed. This release warns about the incomplete data; it does not recover the missing definitions or determine what those actions do. Check the bundle for action definitions or obtain a complete policy export before relying on the affected action details.

## Downloads

Linux x86-64 and Windows x86-64. The policy engine is compiled in; running a download requires no library checkout or GitHub credentials. Source builds require the adjacent private polisee-lib repository.

Linux requires GTK 3, WebKitGTK 4.1 and a graphical desktop. Runtime library versions are recorded in `BUILDINFO.json`; Linux runtime testing was performed on the build workstation. Windows requires Microsoft Edge WebView2 Runtime. Windows executables are unsigned and cross-compiled, without Windows runtime testing.

Each archive includes `BUILDINFO.json` with exact committed source revisions, `VERSION`, and a runtime README. Verify downloads against `SHA256SUMS`. Customer exports and local configuration are excluded.

## Validation

Go and frontend checks, race tests, synthetic missing-action regression tests and the visible native desktop smoke passed. The desktop smoke checks the load warning, counts, filtered-subrule navigation, Diagnostics independence and clearing on complete replacement. Release binaries were built from clean Git exports without GitHub build runners. The packaged Linux executable passed its smoke check; Windows PE executable headers were verified.
