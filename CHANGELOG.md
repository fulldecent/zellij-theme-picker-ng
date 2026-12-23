# Changelog

## [1.0.1](https://github.com/fulldecent/zellij-theme-picker-ng/compare/v1.0.0...v1.0.1) (2026-12-23)


### Bug Fixes

* classify skipped commits by subject and ignore superseded pending releases ([79a189a](https://github.com/fulldecent/zellij-theme-picker-ng/commit/79a189a400a4169c06a58a3eabe0b938151abd6a))
* pad the shortcut row and keep neighboring button pads ([46c7f17](https://github.com/fulldecent/zellij-theme-picker-ng/commit/46c7f17d3578735698f241e7f4e2823abbc7689f))
* refresh the skipped-release baseline and keep tags on main ([09607a6](https://github.com/fulldecent/zellij-theme-picker-ng/commit/09607a6f5f5a05968f7e367a8b381f7c06db483e))
* treat a draft release as still unpublished ([1b3fb4c](https://github.com/fulldecent/zellij-theme-picker-ng/commit/1b3fb4c6e839b2687bacdda41780103fd64d60b0))
* use a published release or the bootstrap tag as the scan baseline ([ff6be24](https://github.com/fulldecent/zellij-theme-picker-ng/commit/ff6be243e0aa1bf7607883668cd181795c69eba1))
* use an unreleased version tag as the bootstrap scan baseline ([a7d1fe4](https://github.com/fulldecent/zellij-theme-picker-ng/commit/a7d1fe452ac5ce60b99c31510ac0182d2c20f421))

## [1.0.0](https://github.com/fulldecent/zellij-theme-picker-ng/compare/v0.1.0...v1.0.0) (2026-12-02)


### Features

* attest the download URL and the latest manifest ([b35aec0](https://github.com/fulldecent/zellij-theme-picker-ng/commit/b35aec0529b1be86f2c25ad5fc54a717fc773b39))
* list the Zellij 0.46 built-in themes ([469ca36](https://github.com/fulldecent/zellij-theme-picker-ng/commit/469ca3689ccd10a0aff78761057e73b6856797c9))
* list the Zellij 0.46 built-in themes ([c0147cf](https://github.com/fulldecent/zellij-theme-picker-ng/commit/c0147cfb821e9676479c26cfaf009a1c4fc8b020))


### Bug Fixes

* guard draft recovery against the wrong release ([7f0836c](https://github.com/fulldecent/zellij-theme-picker-ng/commit/7f0836ca25354c48dae6e8449cb2e9335ccb6310))
* make the latest reference a valid resource descriptor ([bdbd176](https://github.com/fulldecent/zellij-theme-picker-ng/commit/bdbd1764ae1653a760ffd9a8363c0b40f1a76091))
* page through stored bundles and keep a valid draft ([c68488b](https://github.com/fulldecent/zellij-theme-picker-ng/commit/c68488b5856efd61f148c903af35f057daa76cde))
* publish a recovered draft on the verified commit ([a0672b8](https://github.com/fulldecent/zellij-theme-picker-ng/commit/a0672b8cb4a2402ae26c1a2cc03767c88d636e62))
* publish a verified draft and delete a broken one ([4b4e62c](https://github.com/fulldecent/zellij-theme-picker-ng/commit/4b4e62cd0535fbe3694d5cc2d451a7e759a6d20b))
* publish the release before storing its attestations ([3366458](https://github.com/fulldecent/zellij-theme-picker-ng/commit/3366458a894a632a3e0c9eaa6e961446edc20c2b))
* recover a draft before its tag exists ([f7a65a2](https://github.com/fulldecent/zellij-theme-picker-ng/commit/f7a65a21f00ae41bb369c932c915761723752e07))
* require the stored attestation to match the local bundle ([6221caf](https://github.com/fulldecent/zellij-theme-picker-ng/commit/6221caf95ce75b52613d24a2c95a2082c27ddcc1))
* resume attestation upload from the published sidecar ([29c2cd8](https://github.com/fulldecent/zellij-theme-picker-ng/commit/29c2cd86d6a005c7a55f8e2c204a9ef9b36b7a29))


### Miscellaneous Chores

* set the next release to 1.0.0 ([75c279a](https://github.com/fulldecent/zellij-theme-picker-ng/commit/75c279aaca430b8364dd68896179030c0bcdd318))

## 0.1.0 (2026-11-19)


### Features

* preview a theme and apply it to the session or the config file ([0e2392e](https://github.com/fulldecent/zellij-theme-picker-ng/commit/0e2392e6496aabeee934d59f8cd71350a1df1590))

## Changelog

## Unreleased

- A floating pane lists the themes built into Zellij 0.45.1 and the themes in `~/.config/zellij/themes`. Each name is its own row.
- Moving the selection previews that theme in the current session.
- A blank line sits above the connection sentence. Under that, a table shows the session theme and the config theme for light and for dark. `[+]` marks a box that will change. All four boxes start clear. The static `theme` line in the file stays.
- Enter applies the checked boxes and closes the window. Esc leaves the file unchanged and puts the previous theme back.
- Tab moves between the list and the apply boxes. A bar at the bottom shows Tab, up, down, Esc, and Enter, and those controls can be clicked.
