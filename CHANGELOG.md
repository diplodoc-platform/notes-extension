# Changelog

## [1.0.1](https://github.com/diplodoc-platform/notes-extension/compare/v1.0.0...v1.0.1) (2026-12-21)


### Bug Fixes

* **build:** resolve the TypeScript compiler from the package ([8d544ea](https://github.com/diplodoc-platform/notes-extension/commit/8d544ea0721f7b08cd77725bc26e6c0b3b0b4fa5))
* **ci:** refresh trusted Notes dependency policy ([c23b126](https://github.com/diplodoc-platform/notes-extension/commit/c23b1266b9a5e5e85292b08522ddb4115eceb36d))
* **parser:** keep the source syntax on note tokens ([e3987b2](https://github.com/diplodoc-platform/notes-extension/commit/e3987b28a64dfeb8d5ddc6470bd619758c1bfc59))

## 1.0.0 (2026-11-26)


### ⚠ BREAKING CHANGES

* **notes:** Notes 1.x requires Markdown-it 15.0.3 or later within major version 15.

### Features

* move code from @diplodoc/transform notes plugin ([5c3f65d](https://github.com/diplodoc-platform/notes-extension/commit/5c3f65d23dd367c5bce8108baede73ce45b1cc2b))
* **notes:** expose legacy boundary recognizer ([85cd4dc](https://github.com/diplodoc-platform/notes-extension/commit/85cd4dc647cd2c4c75248a57de77d7801e9fdd6e))
* **notes:** extract portable notes grammar and explicit runtime adapters ([bea7813](https://github.com/diplodoc-platform/notes-extension/commit/bea78135688a11b2ae49fb4f74aa98d113004ca0))
* **notes:** prepare Notes 1.0.0 for Transform 5 ([9a10e63](https://github.com/diplodoc-platform/notes-extension/commit/9a10e636060033bd696ee73cef6e7a476067cbb0))
* **notes:** support block directives ([c66fded](https://github.com/diplodoc-platform/notes-extension/commit/c66fdedea1a23391432c46bc17f10de956c9e76c))


### Bug Fixes

* **ci:** report required dependency risk check on every PR ([65d8325](https://github.com/diplodoc-platform/notes-extension/commit/65d8325cd934f69a33f12db1b96f0c502cf6713e))
* **ci:** use supported Ubuntu image for Chromium checks ([7fb2a93](https://github.com/diplodoc-platform/notes-extension/commit/7fb2a93aabf475c77a3f4650042c663362650705))
* **notes:** declare TypeScript lint peers for isolated installs ([0e224f8](https://github.com/diplodoc-platform/notes-extension/commit/0e224f87cb6af25dda786388c11dcc9bd80b282a))
* **notes:** preserve directive paragraphs in tight lists ([#4](https://github.com/diplodoc-platform/notes-extension/issues/4)) ([d64f26e](https://github.com/diplodoc-platform/notes-extension/commit/d64f26e715e9e20354dc6f65e636cded9ee209f0))
* **release:** bootstrap Notes 1.0.0 ([39ad5e9](https://github.com/diplodoc-platform/notes-extension/commit/39ad5e97f34b093151acbc4733d1a2e453d2ae43))
* **test:** use Vitest 4 for native TypeScript checks ([9e3603b](https://github.com/diplodoc-platform/notes-extension/commit/9e3603bcb47812232052fcf035c5db9921bf9f18))
