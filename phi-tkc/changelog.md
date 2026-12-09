# 版本变更

下方按正式发布顺序列出 Phi-TKC 的版本变动。提交范围以发布标签为准，每条提交附上 ID 和备注。
[查看最新正式发布](https://github.com/CMDBookDevelope/Phi-TKC/releases/latest)

## v1.4.6

2026-12-08 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.6-1b78536)

相较于 `v1.4.5-81d39e1`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/81d39e1293ba6b85181e63986d6991c07172f31f...1b78536e25dc9dfb2b7d2e6f26236e17625e1337)

- [`1b78536e25dc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1b78536e25dc9dfb2b7d2e6f26236e17625e1337) fix\(server\): repair WebUI sign-in and manage access tokens
- [`12b28c694143`](https://github.com/CMDBookDevelope/Phi-TKC/commit/12b28c69414334bed3cb80fd4617626af82f7a80) feat\(ui\): rebuild desktop and iPad render settings for 1.4.6

## v1.4.5

2026-12-07 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.5-81d39e1)

相较于 `v1.4.4-bc3e33e`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/bc3e33ec52e39da48e07779a4f42298095244d80...81d39e1293ba6b85181e63986d6991c07172f31f)

- [`81d39e1293ba`](https://github.com/CMDBookDevelope/Phi-TKC/commit/81d39e1293ba6b85181e63986d6991c07172f31f) fix\(server\): authenticate remote rendering and cap resource use for 1.4.5
- [`21ff7c911c10`](https://github.com/CMDBookDevelope/Phi-TKC/commit/21ff7c911c1034dbf0590551c9d177b6064c4b63) ci\(windows\): avoid the MSYS2 mirror redirector \[skip ci\]

## v1.4.4

2026-12-06 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.4-bc3e33e)

相较于 `v1.4.3-825a42e`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/825a42ede8ace388a89492e56dc6e224fd891744...bc3e33ec52e39da48e07779a4f42298095244d80)

- [`bc3e33ec52e3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bc3e33ec52e39da48e07779a4f42298095244d80) fix\(android\): isolate the diagnostic share file provider
- [`d7b9d586b827`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d7b9d586b827eda99fc44d25a1550a4b53cddbcf) fix\(mobile\): export the most recent crashed launch
- [`01ccac87257d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/01ccac87257d5285b7c499044dd4fad747a6cb5e) feat: release Phi-TKC 1.4.4 with mobile crash diagnostics

## v1.4.3

2026-12-06 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.3-825a42e)

相较于 `v1.4.1-9c0c7dc`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/9c0c7dc124ba18feac180bcf4e78782021aee64c...825a42ede8ace388a89492e56dc6e224fd891744)

- [`825a42ede8ac`](https://github.com/CMDBookDevelope/Phi-TKC/commit/825a42ede8ace388a89492e56dc6e224fd891744) fix\(desktop\): save the current launch log on crashes
- [`895f18888e05`](https://github.com/CMDBookDevelope/Phi-TKC/commit/895f18888e05cd0aca59ba2d30a25a126bbdb06f) feat\(desktop\): persist settings and add crash diagnostics for 1.4.3
- [`a7ffc635eca5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a7ffc635eca5d739ecdcd5b5d4f8641fc93b1277) chore: bump Phi-TKC to 1.4.2
- [`2ec7bf94148c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2ec7bf94148c63c86340bb588abc3c74944c8e17) fix\(ui\): remove the FFmpeg installation precheck
- [`ad85e9b455d8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ad85e9b455d821684b12981f58a26c79bad2cdd4) fix\(ci\): isolate Windows FFmpeg staging from Rust cache
- [`826c5dba7285`](https://github.com/CMDBookDevelope/Phi-TKC/commit/826c5dba7285acbcb51bb608087f5ce935465261) fix\(render\): diagnose Vulkan encoder availability and use the probed device
- [`6a71f07c914d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6a71f07c914d1a69e463954f936e1598bf8d23f7) fix\(ci\): preserve MSYS2 zimg license in ProRes bundles \[skip ci\]
- [`157ac36f6735`](https://github.com/CMDBookDevelope/Phi-TKC/commit/157ac36f6735bc25142d63816ad4f03b60a9d418) fix\(ci\): build the Windows FFmpeg executable target \[skip ci\]

## v1.4.1

2026-11-21 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.1-9c0c7dc)

相较于 `v1.4.0-924fe11`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/924fe11b17074373b0102a127310e1c9eaf23159...9c0c7dc124ba18feac180bcf4e78782021aee64c)

- [`9c0c7dc124ba`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9c0c7dc124ba18feac180bcf4e78782021aee64c) feat: ship Windows Vulkan ProRes and safe export cleanup for 1.4.1 \[skip ci\]

## v1.4.0

2026-11-21 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.0-924fe11)

相较于 `v1.3.10-ca84e04`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/ca84e045488620763fb7d7b97a9763cdc8d2cc88...924fe11b17074373b0102a127310e1c9eaf23159)

- [`924fe11b1707`](https://github.com/CMDBookDevelope/Phi-TKC/commit/924fe11b17074373b0102a127310e1c9eaf23159) feat\(ui\): responsive external-label form layout
- [`74debea33aea`](https://github.com/CMDBookDevelope/Phi-TKC/commit/74debea33aeafa1383f9bb5b4cc0794d620957b0) fix: restore HDR preview effects and enable Vulkan ProRes
- [`1c3758400e14`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1c3758400e14ff0308b528da6a64293591bb6282) feat: improve ProRes export and add HDR layer controls for 1.4.0 \[skip ci\]

## v1.3.10

2026-11-20 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.10-ca84e04)

相较于 `v1.3.9-fb2f838`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/fb2f838db9548ec4ddf230b027d25bf14ed8137a...ca84e045488620763fb7d7b97a9763cdc8d2cc88)

- [`ca84e0454886`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ca84e045488620763fb7d7b97a9763cdc8d2cc88) fix: accelerate Apple ProRes exports and restore UI interactions; release 1.3.10 \[skip ci\]

## v1.3.9

2026-11-19 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.9-fb2f838)

相较于 `v1.3.8-4556dbd`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/4556dbd2576b19cbe2b94dca49da3baa05d03555...fb2f838db9548ec4ddf230b027d25bf14ed8137a)

- [`fb2f838db954`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fb2f838db9548ec4ddf230b027d25bf14ed8137a) fix: update Apple smoke encoder call
- [`0bd69653073b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0bd69653073b18c8da75d92d787b1a401597b862) feat: add HDR and native media export
- [`53a41f1ce829`](https://github.com/CMDBookDevelope/Phi-TKC/commit/53a41f1ce8295e3c3aa1beb19fdbd2c8758e822f) fix\(ci\): verify Android signing certificates across SDK versions

## v1.3.8

2026-11-19 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.8-4556dbd)

相较于 `v1.3.7-55b4b74`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/55b4b7463e0d78a934faf44384547e2142039713...4556dbd2576b19cbe2b94dca49da3baa05d03555)

- [`4556dbd2576b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4556dbd2576b19cbe2b94dca49da3baa05d03555) fix: stabilize hand splitting, 8K rendering and workflow navigation
- [`60298b1d01ea`](https://github.com/CMDBookDevelope/Phi-TKC/commit/60298b1d01eab4ea7d50e0e738753eca6709755b) test\(apple\): prepare scene resources before shader frame checks

## v1.3.7

2026-11-18 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.7-55b4b74)

相较于 `v1.3.6-777812f`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/777812f5d4f73a2c018470069291bb457d743a8e...55b4b7463e0d78a934faf44384547e2142039713)

- [`55b4b7463e0d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/55b4b7463e0d78a934faf44384547e2142039713) fix: stabilize chart shaders and refine fixed page controls
- [`3812df6151e0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3812df6151e05c5f1b6270f9b642701c163e89a9) fix\(deps\): pin context-safe renderer
- [`3992fbdade0c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3992fbdade0cd2e9ab0a24eaa1d000ac1bc66c05) test\(ci\): draw Metal fixtures after async loading
- [`5319be078405`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5319be078405b6cc5ff3049db5b0b45df8831e37) test\(ci\): match Metal crop checks to export size
- [`638a9eb9b865`](https://github.com/CMDBookDevelope/Phi-TKC/commit/638a9eb9b86512c34169122b631aa089b0bc695d) test\(ci\): isolate Metal BPM reference frames
- [`f56580d671ce`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f56580d671ce9b4ffa414a38bb8a13356749c363) test\(ci\): fix Metal rhythm smoke fixtures
- [`3013ef263b10`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3013ef263b1001c46807af2b176863df6cfe529d) fix\(ci\): accept antialiased Metal BPM glyphs
- [`8842da859f7e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8842da859f7e641d880d270bee8c7c816603d90d) test\(ci\): diagnose Metal BPM glyph readback
- [`1e651bd220df`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1e651bd220dfc995ab5be494374d5e8db2ca890b) ci: allow updating an existing version release
- [`dcb70ce6b161`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dcb70ce6b161393420358bb37d3ce55d3ad24bf5) fix\(ci\): normalize Metal BPM readback orientation

## v1.3.6

2026-11-17 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.6-777812f)

相较于 `v1.3.5-7df2a79`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/7df2a79112d8fe18ad10fba5eeb321510b93af15...777812f5d4f73a2c018470069291bb457d743a8e)

- [`777812f5d4f7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/777812f5d4f73a2c018470069291bb457d743a8e) feat\(rhythm\): publish play preview timing controls 1.3.6

## v1.3.5

2026-11-17 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.5-7df2a79)

相较于 `v1.3.4-49603de`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/49603dec2a0dd783278e6372e007ebede3b0467e...7df2a79112d8fe18ad10fba5eeb321510b93af15)

- [`7df2a79112d8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7df2a79112d8fe18ad10fba5eeb321510b93af15) feat\(rhythm\): infer audio BPM and release legacy GLSL support in 1.3.5

## v1.3.4

2026-11-16 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.4-49603de)

相较于 `v1.3.3-aa727e1`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/aa727e1fcb6af9f65535127b5bafb3cd5416c6a0...49603dec2a0dd783278e6372e007ebede3b0467e)

- [`49603dec2a0d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/49603dec2a0dd783278e6372e007ebede3b0467e) feat\(rhythm\): add dedicated analysis settings and artwork color controls
- [`9a16c0aab8d7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9a16c0aab8d7c11b53d2260af6ec9d652a3db69d) chore\(release\): publish reduced rhythm note height in 1.3.4

## v1.3.3

2026-11-16 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.3-aa727e1)

相较于 `v1.3.2-12894c8`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/12894c87d77b084f78693cb54a55975a7da1864a...aa727e1fcb6af9f65535127b5bafb3cd5416c6a0)

- [`aa727e1fcb6a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/aa727e1fcb6af9f65535127b5bafb3cd5416c6a0) fix\(rhythm\): release dynamic tempo and primary completion checks in 1.3.3

## v1.3.2

2026-11-16 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.2-12894c8)

相较于 `v1.3.1-72fae9b`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/72fae9b987041e3eab96f99c1ec02ee6399eb29e...12894c87d77b084f78693cb54a55975a7da1864a)

- [`12894c87d77b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/12894c87d77b084f78693cb54a55975a7da1864a) chore\(release\): publish clearer global rhythm analysis in 1.3.2

## v1.3.1

2026-11-16 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.1-72fae9b)

相较于 `v1.3.0-1fa29c1`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/1fa29c1c21a7089e37836b41ab6885ede5240643...72fae9b987041e3eab96f99c1ec02ee6399eb29e)

- [`72fae9b98704`](https://github.com/CMDBookDevelope/Phi-TKC/commit/72fae9b987041e3eab96f99c1ec02ee6399eb29e) fix\(ui\): animate loading rings and draw completion checks
- [`ceb0ba584944`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ceb0ba584944df43aeb4b0d5045592acbfb33fa3) feat\(rhythm\): add flow speed and save Android videos to gallery
- [`986c84875597`](https://github.com/CMDBookDevelope/Phi-TKC/commit/986c8487559770deec6c50239a16e3bcdd3bc4da) fix\(ci\): normalize Metal rhythm readback before crop assertions
- [`4a2f1d563f39`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4a2f1d563f39748117c98340f52fa0930a8553a4) feat: add rhythm analysis and fix desktop validation \(1.3.1\)
- [`4ffdacd90160`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4ffdacd90160957808727e880ac9a6529fda7255) test\(macos\): verify preview window rendering and cleanup
- [`d30d4d346937`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d30d4d346937024bf41199ae27fb7db80df1e54a) fix\(preview\): honor configured FPS without vertical sync
- [`3070e70952ae`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3070e70952aef578c0437c0338b1b14bee6f5da8) fix\(preview\): enable mobile fullscreen and Apple high refresh

## v1.3.0

2026-11-15 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.3.0-1fa29c1)

相较于 `v1.2.9-6a4d4b0`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/6a4d4b087d7159205eaabde02149616ca83f6c00...1fa29c1c21a7089e37836b41ab6885ede5240643)

- [`1fa29c1c21a7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1fa29c1c21a7089e37836b41ab6885ede5240643) fix: native rendering progress and mobile chart preview
- [`6405b58800f4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6405b58800f449eaca8742760dc8d9dc8fc2cbcd) chore: finalize verified 1.3.0 release
- [`f33f5bf7e6f2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f33f5bf7e6f25f627058b8e20400e4ca461f2599) test\(apple\): validate stored duration after decoding \[native-only\]
- [`9ef57785a78a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9ef57785a78a9a4435896995fc45e267c2b6be27) test\(ios\): enforce native frame and Photos packaging checks
- [`8df350570e61`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8df350570e61fc968244049d6f8be7ebeae33028) test\(apple\): verify native surfaces and compare rendering pipelines
- [`7d82024e9576`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7d82024e95763cc54b0447725f38ad7ed5cefb46) feat: pipeline Metal rendering and resume iOS tasks in 1.3.0

## v1.2.9

2026-11-14 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.2.9-6a4d4b0)

相较于 `v1.2.8-f416093`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/f416093d1e52d5c4b216964952a0327f42a7a84b...6a4d4b087d7159205eaabde02149616ca83f6c00)

- [`6a4d4b087d71`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6a4d4b087d7159205eaabde02149616ca83f6c00) fix\(ci\): validate complete media tracks past empty buffers
- [`49404f8180fb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/49404f8180fbf87a428858ee6efd13ab70f165c2) fix\(ci\): handle CoreMedia markers in MP4 readback tests
- [`a5611cf81b4f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a5611cf81b4fb61db18f342ff0eaf492f064a31e) fix\(ios\): keep MP4 audio and video inputs progressing
- [`5ff96298dc2e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5ff96298dc2e1bec9dba0c7e793f9e4aad777de5) fix\(ios\): locate bundled renderer assets; release 1.2.9

## v1.2.8

2026-11-14 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.2.8-f416093)

相较于 `v1.2.7-9c4b412`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/9c4b412c805ba7f7b707b79f52e5bec4532eb002...f416093d1e52d5c4b216964952a0327f42a7a84b)

- [`f416093d1e52`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f416093d1e52d5c4b216964952a0327f42a7a84b) fix: repair mobile imports and rendering; release 1.2.8

## v1.2.7

2026-11-14 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.2.7-9c4b412)

相较于 `v1.2.6-9075ea5`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/9075ea57e18a5cc132fe9f61e18f48650b4b0c16...9c4b412c805ba7f7b707b79f52e5bec4532eb002)

- [`9c4b412c805b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9c4b412c805ba7f7b707b79f52e5bec4532eb002) fix\(ui\): restore glass navigation and reliable notifications
- [`9b7a5c4d4031`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9b7a5c4d40310709afe873af11e7e22b52ae94a8) fix\(ui\): restore hover highlights and glass toasts; release 1.2.7 \[skip ci\]
- [`a13e64640825`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a13e64640825ceb83f50772aa8d0e9f217f8c189) fix\(mobile\): extend the app bar and reserve gesture space

## v1.2.6

2026-11-13 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.2.6-9075ea5)

相较于 `v1.2.5-8c3c82e`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/8c3c82eb81da0bc19dfa2aceb0614117cfbc65c3...9075ea57e18a5cc132fe9f61e18f48650b4b0c16)

- [`9075ea57e18a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9075ea57e18a5cc132fe9f61e18f48650b4b0c16) fix\(ci\): pin Windows Rust to the working OUT\_DIR layout \[skip ci\]
- [`cb729794dbc9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cb729794dbc9b2252a79d886e8b444267b0142fa) feat: release 1.2.6 with wallpaper theme colors and mobile settings fixes

## v1.2.5

2026-11-12 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.2.5-8c3c82e)

相较于 `v1.2.3-5df93f4`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/5df93f4189bc78589df6a082638bbaa76b3103bf...8c3c82eb81da0bc19dfa2aceb0614117cfbc65c3)

- [`8c3c82eb81da`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8c3c82eb81da0bc19dfa2aceb0614117cfbc65c3) fix\(packaging\): reuse the final Windows installer executable in portable archives
- [`3a79354e1c9c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3a79354e1c9c772bce41a7931eaef84dc49e2aa7) fix\(windows\): bundle and verify the complete runtime DLL dependency graph
- [`3adaeeb50a02`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3adaeeb50a023f9270f6ece1d7339a70b38923f1) fix\(ci\): update Ubuntu mirror lists during archive fallback
- [`b5ed121bff1e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b5ed121bff1e5fd33d3eb964fc145f9ae13b9deb) ci: fall back from the Ubuntu Azure mirror on DNS failure
- [`c97bb0f6ccab`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c97bb0f6ccab1064eb5e0f120d8f55e9708c0a4f) fix: create mobile task covers in the application cache

## v1.2.3

2026-11-11 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.2.3-5df93f4)

相较于 `v1.2.2-9dbcb8b`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/9dbcb8be95c0c4777ba1f29050bef071687118c7...5df93f4189bc78589df6a082638bbaa76b3103bf)

- [`5df93f4189bc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5df93f4189bc78589df6a082638bbaa76b3103bf) fix: persist mobile backgrounds and track render tasks by ID

## v1.2.2

2026-11-11 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.2.2-9dbcb8b)

相较于 `v1.2.1-9d61b98`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/9d61b98a8dde825fb607d319a6eba45eee927621...9dbcb8be95c0c4777ba1f29050bef071687118c7)

- [`9dbcb8be95c0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9dbcb8be95c0c4777ba1f29050bef071687118c7) perf\(render\): optimize block areas and refine terminal logs \(1.2.2\)

## v1.2.1

2026-11-10 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.2.1-9d61b98)

相较于 `v1.2.0-3f021a2`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/3f021a20ca67cf2bde62bf103587a4852b2128c5...9d61b98a8dde825fb607d319a6eba45eee927621)

- [`9d61b98a8dde`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9d61b98a8dde825fb607d319a6eba45eee927621) feat\(log\): unify terminal logging and release portable builds \(1.2.1\)

## v1.2.0

2026-11-10 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.2.0-3f021a2)

相较于 `v1.1.3-690d453`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/690d453955b3c8f1f5b5cc0b8da0837685fb4cda...3f021a20ca67cf2bde62bf103587a4852b2128c5)

- [`3f021a20ca67`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3f021a20ca67cf2bde62bf103587a4852b2128c5) feat\(render\): use full resolution canvas and release 1.2.0

## v1.1.3

2026-11-10 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.1.3-690d453)

相较于 `v1.1.2-6bdbfb1`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/6bdbfb1b26fbfdba3d7f38e668ef3deea1903d1c...690d453955b3c8f1f5b5cc0b8da0837685fb4cda)

- [`690d453955b3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/690d453955b3c8f1f5b5cc0b8da0837685fb4cda) feat\(mobile\): finish native rendering and chart import \(1.1.3\)

## v1.1.2

2026-11-09 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.1.2-6bdbfb1)

相较于 `v1.1.1-14a5e33`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/14a5e337967b14a8a4818476fa8cd1f815f953d7...6bdbfb1b26fbfdba3d7f38e668ef3deea1903d1c)

- [`6bdbfb1b26fb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6bdbfb1b26fbfdba3d7f38e668ef3deea1903d1c) fix\(android\): resolve content:// chart URIs through JNI
- [`4c5e7fe222cc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4c5e7fe222cc235ff1271bea5cf470eea0a5f660) feat\(mobile\): union task list, remote submission, thumb-first UI
- [`66edf0fdf588`](https://github.com/CMDBookDevelope/Phi-TKC/commit/66edf0fdf5884de7a231a9ab82297edae9e0319f) feat\(android\): local rendering, connect/disconnect card, brand icons

## v1.1.1

2026-11-08 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.1.1-14a5e33)

相较于 `v1.0.9-fix-webui-898bd94`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/898bd946692aaace88363f3a78af3611022f0165...14a5e337967b14a8a4818476fa8cd1f815f953d7)

- [`14a5e337967b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/14a5e337967b14a8a4818476fa8cd1f815f953d7) fix\(ci\): retry bundler downloads; perf\(ba\): mask rebuild only on change \(1.1.1\)
- [`ac0f17335f90`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ac0f17335f90945446aa3ccda50b373d3a19f0f3) fix\(ci\): ship WebView2Loader.dll in the Windows installer \(1.1.0\)

## v1.0.9-fix-webui

2026-11-07 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.0.9-fix-webui-898bd94)

相较于 `v1.0.9-286093f`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/286093feb942bc8b199923aa9f82b8e03dfe7046...898bd946692aaace88363f3a78af3611022f0165)

- [`898bd946692a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/898bd946692aaace88363f3a78af3611022f0165) fix\(webui\): boot again, restore the API background \(1.0.9-fix-webui\)

## v1.0.9

2026-11-07 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.0.9-286093f)

相较于 `v1.0.8-0f5d028`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/0f5d02857765103afc5291fa6b3bc5c01d2958c0...286093feb942bc8b199923aa9f82b8e03dfe7046)

- [`286093feb942`](https://github.com/CMDBookDevelope/Phi-TKC/commit/286093feb942bc8b199923aa9f82b8e03dfe7046) feat\(ba\): stack active blocks over inactive fill; 1.5s highlight fade \(1.0.9\)

## v1.0.8

2026-11-06 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.0.8-0f5d028)

相较于 `v1.0.5-fix-be8e5f8`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/be8e5f8191622c20572298c7575d15085a3355f0...0f5d02857765103afc5291fa6b3bc5c01d2958c0)

- [`0f5d02857765`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0f5d02857765103afc5291fa6b3bc5c01d2958c0) feat\(ba\): 噪域Block Area option and hit effects above 噪域 \(1.0.8\)
- [`0affa6528121`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0affa6528121eae4110aea2553a202f493020e90) ci: drop the hand-written sha256 asset \(GitHub publishes the digest\)
- [`b42b996b3655`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b42b996b3655ee55a132c1f0b6e61e3c686e3189) chore\(deps\): bump render-lib to 6dd8776
- [`58bcf8d1e8b5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/58bcf8d1e8b5e946a00f345b3fbd36a4e347fba3) fix\(cli\): advance the progress bar every frame instead of every 10%
- [`2cdaa5c3b189`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2cdaa5c3b18978e1fe168ffe6682080db0f93b92) chore\(deps\): bump render-lib to 00600aa \(disabled ba layer\)
- [`73c915f100e5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/73c915f100e5fa6dfa2a85de300128eb2cfed09a) feat\(webui\): play rendered videos in the page
- [`20e2c3d13461`](https://github.com/CMDBookDevelope/Phi-TKC/commit/20e2c3d1346162187b9318c900d68a318ffc1fed) feat\(android\): render in-process with the NDK MediaCodec pipeline
- [`192f0d849acb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/192f0d849acb0b7802f5a18ac66eb6650aeeafcb) fix\(cli\): suppress IPC events in log mode so the progress bar and logs stay visible
- [`c68969bba16e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c68969bba16ea2171b9cf83789470051f0e8a43a) fix\(render\): use the noisepainter 噪域 effect and default combo text AUTOPLAY
- [`7d1341d044c6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7d1341d044c67913b0a4cb21b9413049c919f085) chore\(release\): 1.0.7 — 噪域 rendered like block-area-edit's machine-truth view
- [`d4b12fcc5c4a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d4b12fcc5c4a277596a70bcf0a353bf3bbc92894) chore\(release\): 1.0.6-beta-noise
- [`a19481a143c0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a19481a143c050f6e571b42132fe649fe54244d8) chore\(release\): 1.0.6-noise — 噪域 \(blockAreaList\) rendering

## v1.0.5-fix

2026-11-04 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.0.5-fix-be8e5f8)

相较于 `v1.0.4-cfe9ad2`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/cfe9ad2c8943ca972e49af039ffcb56d3fb127cf...be8e5f8191622c20572298c7575d15085a3355f0)

- [`be8e5f819162`](https://github.com/CMDBookDevelope/Phi-TKC/commit/be8e5f8191622c20572298c7575d15085a3355f0) fix\(vulkan\): render the NV12 luma plane correctly \(green tint\) \[skip ci\]

## v1.0.4

2026-11-03 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.0.4-cfe9ad2)

相较于 `v1.0.3-5dd9fc0`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/5dd9fc061a1dd4979bddde6f61c053b538266c2f...cfe9ad2c8943ca972e49af039ffcb56d3fb127cf)

- [`cfe9ad2c8943`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cfe9ad2c8943ca972e49af039ffcb56d3fb127cf) chore\(release\): bump version to 1.0.4 \[skip ci\]
- [`771cbe3381f6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/771cbe3381f6ff20ed2901469b9dba0ba1c1e758) feat\(webui\): unify input styles, restore the glass highlight, drop page subtitles

## v1.0.3

2026-11-03 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.0.3-5dd9fc0)

相较于 `v1.0.2-492535a`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/492535a2408cc270c8dfde264c760312fe3634ca...5dd9fc061a1dd4979bddde6f61c053b538266c2f)

- [`5dd9fc061a1d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5dd9fc061a1dd4979bddde6f61c053b538266c2f) chore\(release\): bump version to 1.0.3 \[skip ci\]
- [`419afa47ba9a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/419afa47ba9a0642335a7bba2e4909bdd58c04c6) chore\(deps\): point prpr at the renamed Phi-TKC-render-lib

## v1.0.2

2026-11-03 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.0.2-492535a)

相较于 `v1.0.1-246777b`的变更。[查看完整对比](https://github.com/CMDBookDevelope/Phi-TKC/compare/246777b5ab7aa688b390121d85418b7f635bc575...492535a2408cc270c8dfde264c760312fe3634ca)

- [`492535a2408c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/492535a2408cc270c8dfde264c760312fe3634ca) chore\(release\): bump version to 1.0.2 \[skip ci\]
- [`c1b176c7da8d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c1b176c7da8df1a5e19dbba7934173759cb40623) feat\(icons\): use the desktop icon on every platform
- [`0b836db8f40a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0b836db8f40ac1e10a1f039ddae3e1663cd2b306) feat: declare the iOS permissions the app actually uses and use Fluent icons in the WebUI

## v1.0.1

2026-11-03 · [GitHub Release](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.0.1-246777b)

此提交历史上最早的正式发布。

- [`246777b5ab7a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/246777b5ab7aa688b390121d85418b7f635bc575) ci: one-click AutoRelease wrapper for desktop + mobile
- [`129d77ba80f9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/129d77ba80f9f89fe0aff2fa47bfb727be4e4256) fix\(android\): define the quad\_main symbol miniquad's android module references
- [`2d867524e86a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2d867524e86adefc78ef75b5d3005d6dcac1ff0d) feat\(webui\): reuse the desktop UI style, expose every render option, clean temp uploads
- [`1f0ec9cb06f0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1f0ec9cb06f05b022e3d9ea25dd082a84c025eb3) fix\(android\): sign the APK and stop the launch crash
- [`c048e38628f4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c048e38628f401dfceb62e256acef73299460e79) ci\(release\): upload nested artifacts \(the APK\) too
- [`51a3814cceae`](https://github.com/CMDBookDevelope/Phi-TKC/commit/51a3814cceae7ff415b9bd0b264464c76c2ccc83) ci\(release\): publish a release on manual runs and bump to 1.0.1
- [`a79bdb22e8a6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a79bdb22e8a66c9e7388a894e9c2c7ce1212bba4) ci\(android\): only build the arm64 APK
- [`a840c25cf423`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a840c25cf4235eadf2f33ed051984c166ab440ba) fix\(ios\): link bz2/iconv/z from the Xcode project
- [`1c50c051d00c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1c50c051d00c7d4bbfa22d828c9d9bb7c3ff83f6) fix\(mobile\): stop linking two oboe copies on Android and add libbz2 for iOS
- [`c045a9cffb91`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c045a9cffb91d3b6c37e05239093e9c6d0ef267a) fix\(ci\): drop the stray io crate, add a mobile hw\_detect stub and raise the macOS minimum
- [`ac33b838a0b6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ac33b838a0b6d7ea11944c298718dafa37bd2545) ci\(macos\): raise the deployment target so shaderc/glslang can use std::filesystem
- [`107ee284e6d4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/107ee284e6d4ead2a1c9049fe1fb78f7cdbb7431) chore\(deps\): use the pushed fork branches instead of local path overrides
- [`af22db9b4651`](https://github.com/CMDBookDevelope/Phi-TKC/commit/af22db9b4651adf4eb61356c3543e4175653f83d) fix\(server,render\): restore child logging, raise the upload limit and fall back to software encoding
- [`fb26106a9973`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fb26106a99731e8881de4a84542bb57ed28b5c0e) feat\(headless\): run the Vulkan renderer without a window; one process per server job
- [`2bdc34c10fd7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2bdc34c10fd7d83ddf611bcd13f39c4d3cd02ec6) fix\(cli\): parse arguments before creating the window, so errors work headless
- [`17b7a5a322ab`](https://github.com/CMDBookDevelope/Phi-TKC/commit/17b7a5a322ab9f14b7cd9c38a0a606eaace95475) fix\(cli\): treat any dash flag as CLI intent after the flag expansion
- [`268ca3f0e14d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/268ca3f0e14dc55ddc620eec7bd699ff5aacb525) feat\(cli\): expose the UI/render options as CLI flags
- [`416f46921f6c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/416f46921f6ce2ec3252d0c4dbace33982920c7c) fix\(server\): / is the WebUI, /render is the WebSocket endpoint
- [`4de91b766c20`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4de91b766c2076dd792a903ec1a08dd8d6490c54) feat\(server\): remote render server with WebUI, settings entry and WebSocket progress
- [`fdb4c41d9e2f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fdb4c41d9e2fa5dd577f72c81ef8dec57652f484) feat\(vulkan\): port the ALLVulkan renderer and encoder from Phi-TK
- [`f882dcb0d570`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f882dcb0d570a235c091ad8417ecafef8100584c) chore\(wip\): snapshot uncommitted work before vulkan/mobile port
- [`da71578a4989`](https://github.com/CMDBookDevelope/Phi-TKC/commit/da71578a49890d434c55728cc2390be615fe11e8) ci: package desktop \(nsis/deb/dmg\) and mobile \(ipa/apk\)
- [`f4731b3723d4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f4731b3723d4f26dd2e92105bc6f769a91c338e2) feat\(ui\): adapt the interface for iOS/iPadOS and Android
- [`347a3d52e39a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/347a3d52e39aa758641f3d30a46675f2ed42e0d9) fix: build for macOS, iOS and Android targets
- [`3144f1da5894`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3144f1da58945695c13b9205ef9c8a37b670ecfe) chore: sync lockfile and drop deleted ColorSwatch from tsconfig
- [`c20fe98c4a8e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c20fe98c4a8e23c6154e8c223e63821009585ca9) feat: merge Phi-TK upstream into Phi-TKC; port UI back to Vuetify
- [`7bc7cbc99839`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7bc7cbc998390368aa1ee46ed35ceff87098e2bd) chore: preserve Phi-TKC WIP before upstream merge
- [`45991dc686d0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/45991dc686d0537643d7ab071fbbc2aa8aff6357) Fix formatting in README for run command
- [`90c3b38a1775`](https://github.com/CMDBookDevelope/Phi-TKC/commit/90c3b38a177519ff160e593bc58ced8e4ca9bf2f) finished UI
- [`930233ba53e6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/930233ba53e6e603631b28332352acc7ff889bf7) removed github actions
- [`7a3e7ec79753`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7a3e7ec79753546bc3c0a7ddde9700495ac736dc) fixed bug
- [`72fc5cb783b0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/72fc5cb783b0f7a0b8e7a78579841481a454cd4b) fixed bug
- [`51c88c5595d1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/51c88c5595d11d26c66e97de7cddb90db5100d88) Finished UI Works
- [`04c1217f320d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/04c1217f320d98e21946aafd05bc5aa66b6326e1) Fully changed icons.
- [`a9dc8b0b3838`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a9dc8b0b383833c88571520598b7696c5ff4dd8b) changed logo
- [`39ae91eab894`](https://github.com/CMDBookDevelope/Phi-TKC/commit/39ae91eab8947bd88096f81aae5600be92d3051b) Finished cursor tracing effect&amp;RenderView
- [`6c2902083347`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6c2902083347fddda7229e820681fd30955a63cf) Update README.md
- [`a0af9aab0fc7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a0af9aab0fc767110bb9599d27b9ca2ef1f034b5) Add files via upload
- [`b63d617a0450`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b63d617a04508882c658ca356b684a7ee056cc0b) Delete arts/phi-tklogo.svg
- [`097970dcd17b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/097970dcd17b40da199ba2a5ecb5247530045faa) Add phi-tklogo.svg file
- [`9bc96ddd7c60`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9bc96ddd7c60f95555639d80d5fa41008b60513f) Update README.md
- [`2b4e1bcb7689`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2b4e1bcb7689dd5a2aa39088798558fb92a461db) Finished CustomColor
- [`cf14c5aeb675`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cf14c5aeb675ab7aab8ed4d370cc54ccfccb3775) fixed sth.
- [`03e80bda3f34`](https://github.com/CMDBookDevelope/Phi-TKC/commit/03e80bda3f3451a3947981ecee880dcc77f09bf2) complete refresh APIBackground
- [`e8500e9ab52b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e8500e9ab52b4a82bd20dea021ab6485d758a590) raw re:settings
- [`1b2ea21fdcd3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1b2ea21fdcd3cf4a4a6c9a1bcde039a5d6624258) Using VF3 NavBar
- [`08c0629e2000`](https://github.com/CMDBookDevelope/Phi-TKC/commit/08c0629e200063b418face263a999559f1c70717) uploaded AboutView UI
- [`66a66ccd34f5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/66a66ccd34f5cd07d43a58f5b4e4be3dfe2ea8a7) rebuilt some\(\(\)\) UI
- [`c78df1ee3eb9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c78df1ee3eb9a4bc9bc63e50f79c2488642c1732) rebuild sidebar
- [`6450a1da8790`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6450a1da8790619d12268792757b12fa61fa06d1) fixed readme
- [`369060b74ee6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/369060b74ee61b23673add551418e46ac6076529) fixed readme
- [`bdb20fbb540c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bdb20fbb540c5f9893ac68c14e46d4dd5ed31509) updated dependecies
- [`cd107e2861ed`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cd107e2861ed61148f8acd06a4956b52cfbc5522) fixed version number and add dynamic yearnum
- [`c8ff8abbc2c9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c8ff8abbc2c9ca926086ead97b15c3cbdc744d50) trimmed render.rs
- [`94197cc39416`](https://github.com/CMDBookDevelope/Phi-TKC/commit/94197cc3941656894bf947c54fa180b802b98b9c) changed assets dir.
- [`2218f9f83030`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2218f9f83030f6470de75fe4c213ce07941f38c3) pnpm installed, try .gitignore
- [`11ea801209b6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/11ea801209b630474a9715b47ed9e795628c7fb8) fix
- [`1c2dc595b41f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1c2dc595b41ff42520699378a0c6658c851b6c48) fixed miscommit
- [`493cf49a61db`](https://github.com/CMDBookDevelope/Phi-TKC/commit/493cf49a61dbaffb19c73c55a9d9e566e8d26959) removed 2termsize
- [`8678e42c316d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8678e42c316da3dbb65cfd7595e643e9dd59f541) add cli support
- [`6eb4bb965d70`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6eb4bb965d70982e64354b4934fe208bfae34cd0) renamed lots of things
- [`a21a153544c0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a21a153544c0b933900f9415e0675bc23843ebe8) changed readme structure
- [`020d6564589f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/020d6564589f4991ad36f437408365e3315bf84a) add logos
- [`62623ae927ea`](https://github.com/CMDBookDevelope/Phi-TKC/commit/62623ae927ea0ca7a99ccf3a4a52459b5d90f682) changed readme\!
- [`2b4b635f5ad6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2b4b635f5ad66de26d008eb56b5dc342a47751ef) changed readme
- [`80ef1ed6e5fa`](https://github.com/CMDBookDevelope/Phi-TKC/commit/80ef1ed6e5fadc68d61320951681a234857feed0) update deps, tweak tauri size &amp; refactor ConfigView
- [`2bcc565afe40`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2bcc565afe40b4855cd4f7fd8feb707034036306) fix: render pbo accelerated failure
- [`93e5ea54a15e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/93e5ea54a15e2e249d35643cd009d87d017c79fb) Merge remote-tracking branch 'origin/main'
- [`61d6ad72a3c9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/61d6ad72a3c950f753cb405f571f8e0c65bd78c6) delete: linux arm64 build action
- [`f687f9b574df`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f687f9b574df8ec41173b1a38bbf6b3bbf06e9c9) off: audio delay frames
- [`418a7e10f5fc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/418a7e10f5fcbc7cc6cfce5a0caffc18751ac08a) Refactor AboutView UI &amp; ID-based batch edits
- [`3f4438891432`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3f4438891432bc4c9bc49efbb22059997b5baa6a) fix: ending music play buffer full
- [`fd60c7b3ab15`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fd60c7b3ab1547446d9a23e967e85565e3bf4f92) fix: Illustration path parsing error
- [`d1a0947d06e2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d1a0947d06e29a0034a6f2be5c9e83d4568d7521) Merge pull request #6 from Winamin/fix
- [`ad9cec382843`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ad9cec382843af8bc5ecdebb68af88a106faec27) Update batch render view with enhanced chart management and improved ETA display
- [`ea6586411468`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ea6586411468bc0e28fbfbc2d6fca32ec7bccb2e) https://github.com/Winamin/Phi-TK-render-lib?branch=render-lib#9fbc7281
- [`f395e84f6a4e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f395e84f6a4ef0e0b96091e7989b8d1fdceb7506) Add UI assets and update dependencies
- [`79f18334ade9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/79f18334ade92a160141079f18a8cd64d633de8d) fix: Vulkan vflip,format=nv12,hwupload -&gt; format=nv12,vflip,hwupload
- [`af9d60581b15`](https://github.com/CMDBookDevelope/Phi-TKC/commit/af9d60581b150671ae60bbe3c0bfc54da7068b57) chore: update
- [`aca37dd24f59`](https://github.com/CMDBookDevelope/Phi-TKC/commit/aca37dd24f591992772fb6c5f1595e7822be2590) fix: action build
- [`e9702195ee1d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e9702195ee1d43a5bcbbb0838833391d4084d3cd) fix: vulkan failback error
- [`69154640e6cb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/69154640e6cb81280c0efe4fa7c735e5c00ec019) fix: MSAA &amp; add: Err eprintln
- [`195af5dd321b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/195af5dd321b5737736f94af82e3522f56ab9fa6) update
- [`f581884cbc1e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f581884cbc1ebc03b7413b991b9a4820d1d375e5) update
- [`32fd754d572d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/32fd754d572ddc14003678127a249b2a7a7c2b86) fix: docker build
- [`88cd9ed6faa3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/88cd9ed6faa3303906b0d86f86c2425edf42fbc8) Merge branch 'main' of https://github.com/Winamin/Phi-TK
- [`9c8e8a7beb0e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9c8e8a7beb0ee4b14d082592b872699c42e822da) Update build instructions for ARM64 in Dockerfile
- [`bea3552efc54`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bea3552efc5488d79ed919b99ad783383ec13793) Update Dockerfile.arm64
- [`c13475d8bb6a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c13475d8bb6a49b43eb98bd61754571970ca8a3f) add: docker
- [`96f1d5d57338`](https://github.com/CMDBookDevelope/Phi-TKC/commit/96f1d5d5733833ec44ea9a7f8174d48e45e3daa5) fix
- [`053fe1b9489e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/053fe1b9489ebb472f46f5cdc2210d6af856ade7) Create linux-arm64.yml
- [`0072676dc229`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0072676dc22978113bde93bfd16fde7ff7da6bda) chore: 2.0.1 -&gt; conf
- [`c47f3280432f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c47f3280432f0a8d5c4799979f8fdfdd5dfba74f) chore: 2.0.1
- [`55fb4075de4f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/55fb4075de4fd4cffa1b0d9c721eb6b4e08f8d1e) feat\(encoder\): add encoder selection support
- [`db1d63b42ddb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/db1d63b42ddbb1912937c711d386d477f519b229) fix &amp; feature
- [`5ce86d2df12b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5ce86d2df12bb6a6b07a8321999d4cd2d807235c) update
- [`58781b0f691f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/58781b0f691ffc92363e921d43860c1f96300c25) Bump Rust deps, update assets &amp; UI
- [`f8067044cb72`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f8067044cb722d32b18c8ee8dd1aa9f85e0920ac) fix: miniquad
- [`af99ba98b019`](https://github.com/CMDBookDevelope/Phi-TKC/commit/af99ba98b019cafe92b1cb4e4b3cc847dd9676d2) recorfact: README.md
- [`ad0bfc9719e2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ad0bfc9719e2f1733be087077987e46cdd8d4e64) update: pnpm version
- [`622ce112801f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/622ce112801fec41727a3d81cd9a3a0701448aff) --frozen-lockfile
- [`281b97e1c813`](https://github.com/CMDBookDevelope/Phi-TKC/commit/281b97e1c813201844bba354652929eb9cd1bf78) update
- [`cc987c74790a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cc987c74790a66ea7792c86dd690cc8fffc5e5d8) recorfact: prpr -&gt; macroquad &amp;&amp; miniquad https://github.com/Winamin/Phi-TK-render-lib/commit/5c6c275a81f6585b32b5623e28503438697dbbda
- [`3c98c1edc7d4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3c98c1edc7d44ca003ec3d8eed458e99504ef023) modify: dynamic workers cpu core
- [`753c89c25fbf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/753c89c25fbf2bd2699b56018b9a9e31a46a00b9) fix: audio and video are out of sync
- [`5331fcf2e631`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5331fcf2e6314163565f62bfa98ebdf7d1c430f1) fix: sfx mix speed &amp; Audio and video are out of sync
- [`7f68a2409c27`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7f68a2409c27dc9b4fbb55f42459c1e5e206883f) fix: save ConfigList error
- [`528aad192363`](https://github.com/CMDBookDevelope/Phi-TKC/commit/528aad192363b8e4500152e2a22b9fc48c3c93ff) feature: parallelising SFX mixing
- [`95feba4b2512`](https://github.com/CMDBookDevelope/Phi-TKC/commit/95feba4b2512b06e3a9802dcf5e352d2f5b27797) Update AboutView.vue
- [`9faf4d313623`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9faf4d31362351a8112d3f9d9260236a7eea6625) fix: NVIDIA Hardware acceleration detection error
- [`654daa397a9a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/654daa397a9a77d344a64c0c852b4b4f58c4405b) update: BatchRenderView UI
- [`bda4cb9f7353`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bda4cb9f7353fc16b301a228812785845acc9f97) recorfact: new ui
- [`7daa2cf35e10`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7daa2cf35e10b1f3388b8334e29c234a233e6011) update: prpr
- [`ebc7965846c1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ebc7965846c1174499a84b58ee76c58565d62946) update lock
- [`8ced653ae2ef`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8ced653ae2ef6d77d8be5ab5cab90a2113f4a151) Update Cargo.lock
- [`d47c25780796`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d47c257807968901026d19ee3a21b7fb7e40e743) \[prpr\]recorfact: hand
- [`2338fa141f1c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2338fa141f1ce315ea4fedd42ca3356bf5a88266) wdf bro
- [`4ec020cd7ed7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4ec020cd7ed748a7f1054f59a2c302fe06e89ebd) update
- [`deeec801a409`](https://github.com/CMDBookDevelope/Phi-TKC/commit/deeec801a409e556c744c735ef60f4f561cd1d48) add: video\_codec &amp; bit &amp; format
- [`7a4cc3445466`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7a4cc34454661c2a076c06a656aae6f92353691d) recorfact: use tauri api
- [`60190bf5e1dc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/60190bf5e1dc747ed17a3b72b5bd7e465311f865) recorfact: i18n
- [`ddd7d593c0aa`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ddd7d593c0aa18e262c737d335d713eb5859b8a8) Add: video format option to RenderConfig and output
- [`d3df329b1d7d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d3df329b1d7da1ba1944756a6b55d3462fd32926) update: lock
- [`e734a567c359`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e734a567c359bd3de9c590bfdbafbe7dcd17af77) add: note speed factor setting &amp; improve UI elements styling
- [`4186ed328d5a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4186ed328d5ac0186b7998a901c475eeffeb1fd7) modify: ui
- [`dbb28c89d544`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dbb28c89d5440ab744e929e767e46a628f86a5a8) add: setting &amp; modify ui
- [`86b27e863261`](https://github.com/CMDBookDevelope/Phi-TKC/commit/86b27e863261571eac3afc55b27cc4e28a956146) fix: ffmpeg thread queue size handling
- [`41e39837e885`](https://github.com/CMDBookDevelope/Phi-TKC/commit/41e39837e885aa82459a7060b8d149eb17208113) modify: ui &amp; recorfact: handsplit
- [`b4c6164d39bb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b4c6164d39bbe7e07aff6b5adb337b949cbf2c4e) modify: ui
- [`b6a68a22bbe7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b6a68a22bbe73afc02e167b13ee35963d6b6706a) add: ffmpeg thread
- [`978a3303a393`](https://github.com/CMDBookDevelope/Phi-TKC/commit/978a3303a393544d1c305b23a025913b7349324f) chore: bump to 1.0.6
- [`43c74878e2a9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/43c74878e2a9f5e4c6e2c59f4546699df3bab464) auto: allow-buundle-type
- [`f1066d334113`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f1066d3341130bf66196b4c3a1fdfae8516a65bd) add: ffmpeg thread
- [`9c5c5cd51e72`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9c5c5cd51e727dee705f83cc776c812a86914b19) fix: pek?
- [`610853f02ee5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/610853f02ee5155faa3600f7a5dceb05865b358a) recorfact: .
- [`8336aca6ee8f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8336aca6ee8fb5b232d09a58a3b62bbf9ae123b1) fix: i18n
- [`c237eecb9184`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c237eecb9184de91d45d85a053ad87d96cef6fa2) recorfact: dynamic pbo
- [`05013b0cba61`](https://github.com/CMDBookDevelope/Phi-TKC/commit/05013b0cba61f483a6dffb3686614415433de323) recorfact: ui
- [`6b4492fe15ec`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6b4492fe15ecb616bc2dd0aa32fc49b40d39df74) add: cuvid
- [`2a488299f88d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2a488299f88d19edea09caba5d83eada490b9aa0) fix: i18n
- [`14fe9d137115`](https://github.com/CMDBookDevelope/Phi-TKC/commit/14fe9d1371155b7c3a96b98f76760976c8b6aeda) Merge remote-tracking branch 'origin/main'
- [`2a3aed740ca9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2a3aed740ca98b326ca8514208ebb1f1722795ad) wtf bro
- [`826436481b63`](https://github.com/CMDBookDevelope/Phi-TKC/commit/826436481b6321ac257457835f4c5fdadd37e718) add: choose-drop
- [`a72cf1395eff`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a72cf1395eff3f7a6a3b2436e94c6316d782db5b) chore: bump to 1.0.5
- [`2745ef962d18`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2745ef962d1824a094d9f6758c295fc4aa60db2d) Update Cargo.lock
- [`9a75101f1c65`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9a75101f1c65f8a37d47afeed3e6ec16a10885d0) fix: ?\!
- [`e7e51118dd1a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e7e51118dd1a8d52f706429a59a36f7678fd80b0) Update BatchRenderView.vue
- [`c0a3804df808`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c0a3804df8082e33f4711eb68acd584e8976c071) Update BatchRenderView.vue
- [`9d67a7d46507`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9d67a7d46507ae1807087553e5523a8eda684210) recorfact: ui
- [`f3f2fb4d3f72`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f3f2fb4d3f72ee8516bda9b34a218aa2bbd7f38e) fix: i18n &amp; add chartinfo
- [`a4287c21b964`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a4287c21b9644cb29dcbd0c1daf0d0ed465f3bc6) fix: i18n
- [`58cb50350d9e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/58cb50350d9e644353d634c8704504823caf355f) recorfact: ui &amp; config
- [`737a1e823e19`](https://github.com/CMDBookDevelope/Phi-TKC/commit/737a1e823e19d0ca282a2a8269ce765d5debb78e) fix: folder
- [`1022b841cfd0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1022b841cfd0679bfe2e8dbf7771acef43bfafec) 1
- [`097012c1a909`](https://github.com/CMDBookDevelope/Phi-TKC/commit/097012c1a90995ca9456f87097293977b8a3d675) chore: bump to 1.0.4
- [`f4dd54e10ae8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f4dd54e10ae88cb8c3cfd1d4ed8186f92745cacd) chore: bump to 1.0.3
- [`6a7ed16829f4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6a7ed16829f4a9385de3bc27c3d34d53288685ab) update: lock
- [`b8f491475195`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b8f491475195a6c1fd31d79042ac945e9cf574ad) update
- [`424bf7e82468`](https://github.com/CMDBookDevelope/Phi-TKC/commit/424bf7e82468317652fb26ba9727d4f3ac8aec4c) recorfact: music render speed
- [`5efd05f79d1d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5efd05f79d1d8949f32de0349ac57ff157a78f8d) fix: Aspect ratio cropping accuracy
- [`6a355fc46bc2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6a355fc46bc2391e7605d2c09c31f394b3a29519) Refactor render loop to use single PBO and fix frame count
- [`1a84f6ef1405`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1a84f6ef140576fa9654a73ae8ee9d5c2bc2bf87) recorfact: UI
- [`074767db225b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/074767db225b6d51ee8331c6314a04ae8cdc4092) fix: render the aspect ratio
- [`a2725e812064`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a2725e8120646ee469d4dd75ad22b72262cf6246) update: v1.0.2
- [`51d4cd791bf3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/51d4cd791bf35cb33cbfa21c4ad4ffb446a39a94) fix: picture display
- [`fc9464f48c10`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fc9464f48c10446689276689011713c3d1dd0ff9) modify: PBO size
- [`6cfd2badfaa3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6cfd2badfaa3dafd83d4e5d95e42b627e9fd21d5) Merge branch 'main' of https://github.com/Winamin/Phi-TK
- [`739ce6a36697`](https://github.com/CMDBookDevelope/Phi-TKC/commit/739ce6a36697e93a87e4ed3d68d4529681e22363) fix: shit
- [`34b2eb2039d9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/34b2eb2039d96ed8444c1ff644435b1670ff2b01) update: v1.0.1
- [`347b9fa8dada`](https://github.com/CMDBookDevelope/Phi-TKC/commit/347b9fa8dada001b82f8f4d3a8bb5b02d4c64e3d) Merge branch 'main' of https://github.com/Winamin/Phi-TK
- [`982059076f5f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/982059076f5f28873cd3a36e6993ca8b554c8549) fix: disable\_loading timestamp error
- [`23688c4b6988`](https://github.com/CMDBookDevelope/Phi-TKC/commit/23688c4b69880f131a648a3efe4aa3b82ed1b58d) Update TasksView.vue
- [`07b74e12bbd8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/07b74e12bbd889ec7564536512df23e98837f4a9) Update README.md
- [`4f80d831ad4a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4f80d831ad4a441e0cfa53a65fe4d1f0b198f6bc) update: arts
- [`96044cb4a94a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/96044cb4a94ad7c7409ef244b3a3d29cb987469c) update:  v1.0.0
- [`b47171ee2846`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b47171ee28468c10a099c35e69f1b5405e204d9e) Optimized compilation
- [`055c0ff2effc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/055c0ff2effca7cce77509f68c256ad885113ec1) fix: RPE Hold calculated length error
- [`088d0a5e7e0a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/088d0a5e7e0a5fb8b6f155a814d59b930968f9b0) update: new icon &amp; fix: i18n -&gt; en -&gt; render-list
- [`8018140c1e0b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8018140c1e0bcc27195613d1bbd70a8f18b97f66) Update render-lib： lock
- [`d9b53acf0a06`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d9b53acf0a064f33ac3ac6ef049788459579c1e9) fix render-lib: RPE Note Mask
- [`d3a7a2c8b97e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d3a7a2c8b97e63faf5e277214efae172f942d330) modify: if ubuntu-20.04 -&gt; 22.04
- [`bc52d4390251`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bc52d43902510d51d22856b2d7363fc430ca5713) Update CI.yaml
- [`777efeabb65d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/777efeabb65d09b06c94d789b3a0eb069c4271b2) test
- [`41950df78beb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/41950df78bebd6791de3c0c0a564d9502f3345a3) update render lib ：disable\_loading -&gt; line aim
- [`83f173d57e06`](https://github.com/CMDBookDevelope/Phi-TKC/commit/83f173d57e06eb9c5d91388467bd8ed516cea68b) modify: ui
- [`5fe567939281`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5fe5679392810b0dabf78979927011a79d554d6d) Update TasksView.vue
- [`9411fee3037e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9411fee3037e80c3f043013ec115ddd91af9abb1) recorfact: ui
- [`89b94a4f4b18`](https://github.com/CMDBookDevelope/Phi-TKC/commit/89b94a4f4b184a635a2a9126f72db0cc5c3a1141) update render-lib: chart\_ratio aim
- [`06f62678a846`](https://github.com/CMDBookDevelope/Phi-TKC/commit/06f62678a8465ce055d015f6e1405c8788a96068) update: v0.1.68
- [`e3c7a083a6a3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e3c7a083a6a3585d703516af771bfdbccc6d18b4) update render-lib &amp; update sasa &amp; modify ui
- [`5ba4c732ab28`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5ba4c732ab28da54bd39aaa5ffb5b7ea3d2a7e0e) add: hold\_cover
- [`df267c7a4192`](https://github.com/CMDBookDevelope/Phi-TKC/commit/df267c7a41927b4e4b3798b9c3c508e8a203c120) modify: ui
- [`4064db8f05bf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4064db8f05bfd3b26e84c946def50cfa47f1035e) fix: challenge-rank
- [`5359ef554b2c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5359ef554b2c5b75ff0a7bb16b03c5e69bd45bd2) update lock
- [`8a531dec5585`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8a531dec55856c6cef00192ef6b764a75636a239) Modify: UI &amp; Fix: ConfigView -&gt; item -&gt; target\_audio
- [`1ee183293dce`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1ee183293dce8c1440549d8aa967e85d1ff50537) fix: ui
- [`6d603a9d0dd8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6d603a9d0dd8299b2907ec8cc5c89337f68729aa) fix：Determination line option misplacement
- [`89e5ebc27bc8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/89e5ebc27bc80a51786942273baf344b3d0d9b9e) fix: Linux cannot preview the music chart normally
- [`8dd9a5a5d248`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8dd9a5a5d248aafca4d02f1b501e12fa87e72239) ！
- [`a70e4b8b729b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a70e4b8b729bf08ecd2aa06b66e279cdb4ffacaa) fix: Linux cannot preview the music chart normally
- [`2ef01af4a7de`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2ef01af4a7de7c183efcec299c193b8d2625ae45) recorfact: UI
- [`299f40133575`](https://github.com/CMDBookDevelope/Phi-TKC/commit/299f40133575b0207bc2192d4365616343c79720) recorfact: sfx render
- [`ff79af60bf1f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ff79af60bf1f6eb93756b95cd573f379b76c3bf7) fix: music dislocation
- [`72fcfd383495`](https://github.com/CMDBookDevelope/Phi-TKC/commit/72fcfd383495a1c867c991d4f30a5c0a5f9f394e) recorfact: audio &amp; ui
- [`2b0b2582aea8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2b0b2582aea895be3cb9b23110f7c2d8c741f122) RPE Event can be empty &amp; fix: Hold+2
- [`cfd94992e5dc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cfd94992e5dcda1ac8521fb5bbb99847d082378b) update
- [`a1749dac9cc0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a1749dac9cc0017bd375ec4470f31ae04aea0f4e) update： v0.1.67
- [`901e528af40c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/901e528af40ce183cd2545ace27008bb80637d0c) fix &amp; add &amp; recorfact
- [`7e7af0fa8b47`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7e7af0fa8b476e1cfbf4f9b134486ec296105c0d) Update migrated.json
- [`5b1e11b4c3c5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5b1e11b4c3c5c6c7dfa40cbad7a0489e9ecd0a4a) Update migrated.json
- [`882c0ea76c38`](https://github.com/CMDBookDevelope/Phi-TKC/commit/882c0ea76c38d6f34cd6f942003454ab840d657e) add: fs
- [`2c968cd24dd1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2c968cd24dd1c0c99b7f610d8a8069bca5e5ef37) update: lock
- [`fb2f675e49c1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fb2f675e49c1b6375a6c7a70fb4358fac311ec60) update: gtk
- [`5113904473af`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5113904473af481199aea6411b86c175561f7184) fix: ui het geen respons
- [`e3aca6c9b5fc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e3aca6c9b5fc985e06e0a1c5d6bfc483f92938d9) 1
- [`6d3a56ccafba`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6d3a56ccafba1fde2a42fe7f7569c31a9af69ca8) fix: frontendDist
- [`077027cbb5b0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/077027cbb5b0c01ab5db20aeaeff01f20616a00e) update: v
- [`87e949661af8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/87e949661af84c72e38f8d38403bfc5c9daa5f14) recorfact: Phi TK &amp; Tauri v2
- [`aa15d3d2f8d2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/aa15d3d2f8d289d6eabb815b3a43ec6a390d0bf5) update: v0.1.66
- [`c6f972e59e09`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c6f972e59e09f18fb902ccd1f90a48e812aa1ce2) update: v0.1.67
- [`ca797a0ff6ef`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ca797a0ff6effe9532fbe49e141839e2eddf5be3) Merge branch 'main' of https://github.com/Winamin/Phi-TK
- [`c50dc1f75015`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c50dc1f7501513d70f16af426eaa72ebea4f89c5) fix
- [`de54b5521968`](https://github.com/CMDBookDevelope/Phi-TKC/commit/de54b5521968fed16f83939c220d4ec0c4eda194) Update: ubuntu version
- [`2c8bec2dc2cf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2c8bec2dc2cf42d79a0f33aa3111db7cc3d940a9) Update: ubuntu version
- [`1f8b1111cbc9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1f8b1111cbc9e3206661db82c4f415f23dcb0418) fix
- [`2b05cccc16db`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2b05cccc16db05b6364900c5ed141ad497aa59d6) Add: Classification combo count
- [`4d393a7230d2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4d393a7230d2692c34a1aed890c01645cd78ac92) update
- [`58ed8893d42f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/58ed8893d42f23c6aa776ee5de9343c597c330ba) recorfact: Phi TK
- [`ed194c6b79ef`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ed194c6b79ef4859cad471bfe5e4c50a0821c157) add: background
- [`66ba189ef43b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/66ba189ef43b52d642eaef326ac9a0fed126f609) fix: shit
- [`82f51583fb67`](https://github.com/CMDBookDevelope/Phi-TKC/commit/82f51583fb67b45f8b8417de3dd297b2f110943d) Merge branch 'main' of https://github.com/Winamin/Phi-TK
- [`52b2a632ffed`](https://github.com/CMDBookDevelope/Phi-TKC/commit/52b2a632ffed2017be08e4f4f70896116d80c02f) （无提交备注）
- [`efafc1228291`](https://github.com/CMDBookDevelope/Phi-TKC/commit/efafc122829161b6392786ac10ac41af30905eab) （无提交备注）
- [`cc602bacd7d3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cc602bacd7d3eb3d23817452dcd5139acd76bab5) （无提交备注）
- [`af6e4f8e24f6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/af6e4f8e24f6b99b02573fb350984180c82b479e) （无提交备注）
- [`fc7364e3ec81`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fc7364e3ec81bb2711c1f8894d4848a0cf347ace) macroquad
- [`318966fe3015`](https://github.com/CMDBookDevelope/Phi-TKC/commit/318966fe3015745d2a354e66c682da9cd3c4bcf5) update: lock &amp; toml
- [`44f31ff7ee73`](https://github.com/CMDBookDevelope/Phi-TKC/commit/44f31ff7ee73345cc7eb1d89bd3d0da919c00aa7) Merge branch 'main' of https://github.com/Winamin/Phi-TK
- [`23aa4935cb88`](https://github.com/CMDBookDevelope/Phi-TKC/commit/23aa4935cb8890b0fb66e4c2b7d2e48479b1dd5c) （无提交备注）
- [`8e535fbef71b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8e535fbef71be74f579cb3e70daaa27b55b94967) fix：safe test ffmpeg
- [`149374baba2a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/149374baba2a4516d2a9a366f623ddeafd54a63e) update: pnpm version
- [`87c608ce5bbd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/87c608ce5bbd1d815eb9e7c5eecea52c66da818e) modify: ui
- [`dc40ed9babe5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dc40ed9babe5aca6966264ee56f020c687193392) fix: wrong number of frames was rendered
- [`eb6df569c48f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/eb6df569c48fcefc6fcdaa348f34565f8dfd0025) fix：audio and video synchronization
- [`c0b72f4c7d80`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c0b72f4c7d809c34baba2fbcd6915d91b6202410) fix: PBO
- [`162c1ce3fa09`](https://github.com/CMDBookDevelope/Phi-TKC/commit/162c1ce3fa09adec05cb279cf3ab63682a97b143) fix: format
- [`bba0fe139ce0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bba0fe139ce0e15a7d820b764605c2322ac9b3f8) fix: audio and video are out of sync
- [`c99e3050a4bc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c99e3050a4bcf5ee652fa9f28614b3c8bf370b70) fix: audio and video are out of sync
- [`faee4b3de29a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/faee4b3de29abb8d4af326e7e5695c866ce4046a) fix: missing sample rate options
- [`1e2da733d996`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1e2da733d996e0d2bde9f7e6ca222ebfa1a08648) update: 0.1.66 version
- [`56c37c14744a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/56c37c14744ad5708627316350bfceccb4ef1194) feat: Restore the original home NEW BEST text
- [`db74b1cb9c68`](https://github.com/CMDBookDevelope/Phi-TKC/commit/db74b1cb9c684ed09cc26346daa867d0f61da642) add&amp;recorfact: watermark and ui
- [`27ab25e9d515`](https://github.com/CMDBookDevelope/Phi-TKC/commit/27ab25e9d515542904c4a75950e6a16f45514351) update: version 0.1.65
- [`26a0dfe4a54c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/26a0dfe4a54c3dc9e813effdf7961b7dfe23621d) feat: play
- [`1bc2cb5a266b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1bc2cb5a266b8a50cdb9947286c990a679f2d1d1) recorfact: elevate the experience
- [`e0b296fc83b1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e0b296fc83b144c037c165fa7f54308df112cf4f) modify: better brightness adjustment and fix background music is distorted
- [`855f718d4096`](https://github.com/CMDBookDevelope/Phi-TKC/commit/855f718d40969787bb696b64fb11de0ca182e7bd) Merge branch 'main' of https://github.com/Winamin/Phi-TK
- [`84f5c7eabf74`](https://github.com/CMDBookDevelope/Phi-TKC/commit/84f5c7eabf74381e4eaf1b480624ea4182ab5255) modify: Linux specifies the use of bundled
- [`0c1b29bdf25b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0c1b29bdf25b55efa7e7efca129cd55587ab2955) （无提交备注）
- [`eaadd742e431`](https://github.com/CMDBookDevelope/Phi-TKC/commit/eaadd742e431c91456a4b5544872a2b99194ee16) test
- [`6d12383d8a78`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6d12383d8a78f596d20b4c562f874928309d6a3e) recorfact: sasa
- [`c52cf6552bb5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c52cf6552bb5ecb3d1bef8c27407b407963c609b) refactor: format
- [`da9b5ad7cd01`](https://github.com/CMDBookDevelope/Phi-TKC/commit/da9b5ad7cd01d6652149d091203826b9556e58a4) Merge branch 'main' of https://github.com/Winamin/Phi-TK
- [`f716868705b5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f716868705b514541279824de2301f677b92346a) （无提交备注）
- [`78cbfb4db75d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/78cbfb4db75d8fe461f037ed95abb4710d47fc1b) （无提交备注）
- [`2e8a08196a51`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2e8a08196a513beb600d305ef6b1d156596a43a5) （无提交备注）
- [`9df8ea2f0050`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9df8ea2f0050659db5dc4a25fd474a61b6ab6258) modify：Optimized audio processing
- [`e2002b1bf16d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e2002b1bf16db863cb75d56f14d760d8543ccecf) refactor: output sample rate is 96000Hz, the resampling is canceled
- [`ec9c1604f9d7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ec9c1604f9d761f5705773d899bbb9f948f3ac9b) feat: Audio resampling
- [`07955a3a6428`](https://github.com/CMDBookDevelope/Phi-TKC/commit/07955a3a642895fcb5741f71248170ed3570f2e5) add: seconds display
- [`5040799dd6a2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5040799dd6a2b6320ae45320183e08bc0874d0c0) add: second
- [`67759958edf0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/67759958edf0de6fac6e01beed86d7b55c396330) modify: better operation interface and window adjustment
- [`16995f4d563e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/16995f4d563ebb3963ffcfabf962fdfed8f0208f) Update main.ts
- [`6d07ac3e0ac7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6d07ac3e0ac7a03ea106f12265af88684cf742db) Reapply "modify: better operation interface and window adjustment"
- [`1817f0d6bba7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1817f0d6bba776e5d732ed040d3b89a9ba1f7d1f) Revert "modify: better operation interface and window adjustment"
- [`9054daaebc8a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9054daaebc8a9d5e2e923e563623a09c31ff792a) modify: better operation interface and window adjustment
- [`0627e4a1b0fa`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0627e4a1b0fad8414139c12a3a6b919589aa6f7a) fix: build error
- [`bcbd0d85e05b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bcbd0d85e05b204d1e7185bdf9d13d3ebebc51a8) Update main.ts
- [`7ec57b4a8ed0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7ec57b4a8ed0d69a382a45a4c30b2a0ac6c702d0) Update main.ts
- [`c0987432f70c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c0987432f70c3f888b37b010e3abd26793992322) Update main.ts
- [`e5b847cbd9e0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e5b847cbd9e0c90c564e20c99aba64622411ab41) Update main.ts
- [`606983a51874`](https://github.com/CMDBookDevelope/Phi-TKC/commit/606983a518741d778c7231487da85b4a98b1a3fb) Update main.ts
- [`5a860227d9a5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5a860227d9a539bc00be6d4629b9e37912eb9050) update: version
- [`f85b6da732be`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f85b6da732bee6efdf412fe0e87b4f957ee263cf) delete: prpr-avc shit
- [`e56b36d2da40`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e56b36d2da40d3d5c840745cc11cf802991f8711) Update Cargo.lock
- [`4b067bba73d1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4b067bba73d19e155df254a74269656b79bc3cec) modify：Hide the shit scrollbar
- [`44ab0f052ce4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/44ab0f052ce47f11657d6ac7f2b81d98d3278ecb) -
- [`aca5365b527f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/aca5365b527f20a16be3db193b9e8ba52b9cc99a) Update App.vue
- [`8317f5ede1d8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8317f5ede1d81c9e9d7a23b4efacf5976cda3191) Update RenderView.vue
- [`64e922c018bf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/64e922c018bf77c18af2c2e1ea003302f7dd3820) （无提交备注）
- [`9e6df2c1385e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9e6df2c1385e0199770db09ddf9b188a5ac68f3d) Enhance: animations
- [`1757ea579acc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1757ea579acc49e4df08cae53a001c73adbef1dc) fix:Scaling the window causes the sidebar to disappear
- [`26ae8c9e6833`](https://github.com/CMDBookDevelope/Phi-TKC/commit/26ae8c9e6833c3bef37eefc93c0313b576850a3e) Update App.vue
- [`78be5138df3a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/78be5138df3ab81711601492f2e69ae374a34325) （无提交备注）
- [`eafffea59c01`](https://github.com/CMDBookDevelope/Phi-TKC/commit/eafffea59c01ce9bd8cc50536f3b23382497a923) （无提交备注）
- [`a16f62119fee`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a16f62119feefaedf685d89451bbb59d42bf4935) （无提交备注）
- [`524bccf6b7ef`](https://github.com/CMDBookDevelope/Phi-TKC/commit/524bccf6b7ef0d33c22d188a71e08be4d678a019) （无提交备注）
- [`5b55ca9feffe`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5b55ca9feffe3aa22502dcbd3f978521e87d0376) （无提交备注）
- [`c81b86419beb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c81b86419beb9b41c23c6b2eaf321398c17ebabb) （无提交备注）
- [`68029c02304f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/68029c02304fe5f4c430fc38f35a0cd7ac830e89) Update App.vue
- [`031ee43ed9e9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/031ee43ed9e9423ab0d9e1fdd95dacf41fcea80d) 666
- [`4fd652d17556`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4fd652d17556a8713286f3c5d400b937a4c9ac74) feat: Enhance visual effects
- [`db12e5a2aca2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/db12e5a2aca25929ba8a801641ec43f5d090a2ff) color
- [`6bb061a68a5b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6bb061a68a5b33babdec704e3ea49ee70c5d3439) modify：color
- [`49e195e7e90f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/49e195e7e90fb839c4b66bef927ad27490f5d9dd) Update App.vue
- [`dd0f1bb75d49`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dd0f1bb75d49f1f2a53c5f6d6669fc21454257e8) Update RenderView.vue
- [`9b11d685627c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9b11d685627ce85a2add069921ed2ef3fb534224) （无提交备注）
- [`648fa17c15fb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/648fa17c15fb20f0d2753707db0494b3ea6b4044) （无提交备注）
- [`382eb72a19c7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/382eb72a19c76927727159119166bdc3923ef79f) （无提交备注）
- [`d9e9d1427aae`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d9e9d1427aae1a1b73fae26d8b2f160b5170ffa5) test: new ui
- [`f271c11ccbca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f271c11ccbcaeb02fd94e7578c23e5446566d247) （无提交备注）
- [`205559300331`](https://github.com/CMDBookDevelope/Phi-TKC/commit/20555930033187d954fe6311fcc49d35f6af3d90) 更新 RenderView.vue
- [`0b600476c880`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0b600476c8801c37813dfec92cd6ad7226bc7c67) Update RenderView.vue
- [`fe6141ef238d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fe6141ef238d34d06ef6eca5a74d8d289307984b) Update RenderView.vue
- [`5e380fccd69d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5e380fccd69d8088d37aab49f13cc305accd43a9) Modify: UI
- [`55542c25e039`](https://github.com/CMDBookDevelope/Phi-TKC/commit/55542c25e039cc7f95fe7f7ab203f893ddea452d) feat: hologramStyle
- [`e03b1e46f736`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e03b1e46f736081bc50ddaec942f6f9d832b2e19) modify: UI
- [`502f635d0c8b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/502f635d0c8b8e62cc7dfd0c44085ebd90bd6b64) modify；ui
- [`655c8ca3c8b6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/655c8ca3c8b663996bd12169efe7ffda6d91d345) 更新 ConfigView.vue
- [`3bfecf9aec61`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3bfecf9aec6104b8ebfd2dd01aafcb8d69f122e8) box
- [`2ec66bdb28e6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2ec66bdb28e635a45cf5201f749ddf71af71f952) Update ConfigView.vue
- [`1478b3f7eaa8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1478b3f7eaa8d6900c423dd9ce12cdea82f450c5) feat: box
- [`2aa6c8675969`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2aa6c867596945b94309cba6bc184d815800e44c) Update Cargo.lock
- [`63d110075f2e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/63d110075f2e7a3134065979b003a097ffb58936) build msys64
- [`7c05f053b86d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7c05f053b86d85f8eb798dbe48279db9a3a6601d) libavfilter-dev libavdevice-dev
- [`a3544f8ae7ee`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a3544f8ae7eed5b2beac64e4ebba2107327c04a1) libavfilter-dev libavdevice-dev
- [`20cf8a9a78cf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/20cf8a9a78cf61030049b408a80c07e02e72379a) Update Cargo.lock
- [`3e45805eb689`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3e45805eb689a716885996997787b51c15924a0e) Update CI.yaml
- [`a5e6a2602bd6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a5e6a2602bd66ac92958e6c59b0ce71c28801079) pkg
- [`b0876a95212e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b0876a95212e18502a883ff718c9843ae23d1c5d) Create CI.yaml
- [`114d4a5bbd04`](https://github.com/CMDBookDevelope/Phi-TKC/commit/114d4a5bbd04a1e4a7d0497440a97cd1f54b9df8) Update
- [`9a55bcd8dc1b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9a55bcd8dc1b0171df7571b90110b68df9df608c) shit
- [`586a6982cd57`](https://github.com/CMDBookDevelope/Phi-TKC/commit/586a6982cd572e1da4bce0832551b21b95d8ebf7) updata: tauri 1.5.0
- [`09a769ef9732`](https://github.com/CMDBookDevelope/Phi-TKC/commit/09a769ef9732b38b4fa97046f87e0b39c28dacfe) 更新 tauri.yaml
- [`04cc1d6ea1e4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/04cc1d6ea1e49c672dd2f6817ac030447e598935) 更新 tauri.yaml
- [`58fb5b07fde9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/58fb5b07fde91ca7d97298b17e86a0e3ae30afef) 更新 tauri.yaml
- [`a7b83a9df067`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a7b83a9df067a71359abf25a82a86fe496c4cf18) 更新 tauri.yaml
- [`d5baddc9c84f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d5baddc9c84fd5aee7c0d4fc1dc2bde7d78d734c) 更新 tauri.yaml
- [`de8a74d85dcd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/de8a74d85dcdeeb9d01a84b2a71ecd30977f15d8) 更新 tauri.yaml
- [`2aeab50c8480`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2aeab50c848084b9dfba4074da68fbd0347aa178) 更新 tauri.yaml
- [`4b4a35defe38`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4b4a35defe380947ca12fcc11b23c9b905c1157a) 更新 tauri.yaml
- [`95401a26a5d6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/95401a26a5d6c63eccaf734b478ac113182786a2) feat：build aarch64
- [`3064862c74cf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3064862c74cfa63364c0efd9fc0f43160050e2f2) Update Cargo.lock
- [`ad491fe9ad9c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ad491fe9ad9cac4b9e0a4ccbbd9f568de1055db5) fix:build error
- [`d7cb9b2cb7b0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d7cb9b2cb7b01810954b36d9bbfe6769ba4724e9) Update Cargo.lock
- [`37e341db39f2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/37e341db39f2bef07263e959aa960f971cc40a43) feat:fast render
- [`e0ead26d0938`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e0ead26d09386ff630ea6c30f70cd697e2bd5205) Modify: UI
- [`e211f98d96be`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e211f98d96be8589edf7f5fc07c4d8978b00f13a) Modify : ui
- [`e8e276dc9d8c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e8e276dc9d8c3de164d3cde42a2164e37422442c) Update ConfigView.vue
- [`8c7d83ba7de0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8c7d83ba7de00e0e9d772cf171c5b05e606d4ffd) sample-count
- [`0a0f3d2212eb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0a0f3d2212eb1ccdc2f57c6faf4e253b7bcd89b4) test
- [`12b9de2d00fc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/12b9de2d00fc5ef7ca120784e0461795c0fb6fac) Update ConfigView.vue
- [`22313e68545f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/22313e68545ff7c59db78ce83591acad9f95cb92) Update Cargo.lock
- [`fa3db80e7c2b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fa3db80e7c2b27d1d56b251d07a53497000f4f3e) Update Cargo.lock
- [`b49eae99b4c9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b49eae99b4c9293289b71e76d9cb6f721bb644e8) Update Cargo.lock
- [`2e6b75249815`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2e6b752498155c94f81a139c91c2118a1b243a3b) fxaa
- [`db2f9d22d234`](https://github.com/CMDBookDevelope/Phi-TKC/commit/db2f9d22d234a10590ae7afcea3d9094b3803e8a) 0.1.64
- [`23b3972e3b0f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/23b3972e3b0fe11bb67a2490ac980daf111c1ae1) v0.1.64
- [`2b53089fbb69`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2b53089fbb697f7a0e7c3c11b7a48199ea1eb1fb) v0.1.64
- [`6d931b969b94`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6d931b969b948baf1e4a24b2b3335926234aff19) Update Cargo.lock
- [`616d47ebfa0e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/616d47ebfa0e1051ec0cee075e404016ca0ea635) test
- [`b48eaccd0cac`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b48eaccd0caccdfbb3a267de7e461d98d5e234a8) Update Cargo.toml
- [`c0b4a2370d21`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c0b4a2370d215713e992e209eb80baabd7b4fef9) test
- [`7a80b1fa55e8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7a80b1fa55e84feb810218748dfaf36e2f059192) Update Cargo.lock
- [`39c4ed5227f2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/39c4ed5227f259f21c65bbb4ea7c8bcf3416ac07) byd
- [`ab8a67ddd2fc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ab8a67ddd2fc385c318d85f07650370df61b0a01) test:tokio
- [`05676e19aca5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/05676e19aca5a4644bc4d82c0dcd8175f7854a5a) test: Mat3
- [`2982a148c4db`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2982a148c4dbb1e57ca21a53c1dc57bbc22b9aa1) Update App.vue
- [`a973a77c8dab`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a973a77c8dabfa69ffb8b7b81cf1178baf4cbc25) modify: ui
- [`e823039091bd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e823039091bd8460d548be083f9bb4a7a9b0aac0) sz
- [`52be969ad47d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/52be969ad47d3bd4e4cfb16a8e63f316bcbc4a83) Update task.rs
- [`118d25de191c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/118d25de191cbcb8b1f2d5ae1b27ea31006d7c4f) output log
- [`cfce43c7af78`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cfce43c7af78f949ea25e6a083f181c5d21f1232) test
- [`fadb7471b079`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fadb7471b0794dc647bdabe57348f2658ea3e90a) Update Cargo.lock
- [`2996e4e9c9d3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2996e4e9c9d365a2dd97b0cac45eaaf9e6228a75) Update Cargo.lock
- [`2b7e6d852aad`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2b7e6d852aad54a119d1b2fe785017750a321c34) test
- [`cd6f415e44af`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cd6f415e44afa5493d433b3771ce270540a154d3) Update Cargo.lock
- [`6fe5ae818856`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6fe5ae818856444fbf84b5b497ff25ad942b9483) Update Cargo.lock
- [`de7146af08a4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/de7146af08a46090b498c60c70995b55b6284230) fix：ui
- [`2374f0557d2a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2374f0557d2a40c999a6b6aebfaf94c6d31d53ad) Modify: UI
- [`a171cfff1a94`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a171cfff1a94e4055bd29c8c40125840c8bbad81) test
- [`2e1848a0f92a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2e1848a0f92af931f696a40d0cf1bc1afe81e476) test
- [`33cb6500efe6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/33cb6500efe61d03c4eadad83fc8ef009209ec23) fix
- [`279b10bf32a1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/279b10bf32a1e22cdcbeaf502eba92f61149462e) fix
- [`ab7e1fd6dc2c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ab7e1fd6dc2c5a3ffba47a9bcdb6a47e63efbb7d) modify:color
- [`812bdaf665b5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/812bdaf665b529ba4bee2b53d424fe4e140449b2) modify: UI
- [`9ba227120ec0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9ba227120ec02e48f89ca94cf7a781a23afd4828) Update render.rs
- [`ef88742b7d36`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ef88742b7d3608fa555ef9fd5d8f1053facb9aa9) Update ConfigView.vue
- [`cba960315a18`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cba960315a184ba116b5097c7b792a9940a2c010) （无提交备注）
- [`25314e3600a9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/25314e3600a94a484e58d92835299c4f4b3eb5d3) Update render.rs
- [`c627d5008236`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c627d50082364eb7bb75d0f98e9e1912bd83cda7) fix
- [`716cb77f8f89`](https://github.com/CMDBookDevelope/Phi-TKC/commit/716cb77f8f891c9186ffa6a85fd673561d3b25f4) Update Cargo.toml
- [`cec2ee518fe1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cec2ee518fe1258371358a6493eed9e527c674f6) vainfo
- [`5c6896de8896`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5c6896de889628daad29b44bdc8e547d6236ef32) winreg
- [`1dd1b7be3262`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1dd1b7be3262ef2f053b0e58144ee7466e993f43) test1
- [`a4c4fe1be568`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a4c4fe1be568a5d53b9d8fdcc4c31065ee948b7d) 1
- [`0d959c0428cf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0d959c0428cfede0eee7270102db9a8cd039bdec) 666
- [`df394b45a2f4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/df394b45a2f4004dd4be0ed4418528985d9309b5) Update render.rs
- [`7d9c355fe0db`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7d9c355fe0db1afca6b48d9b986d78bd5f738190) Update render.rs
- [`6beda869d61a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6beda869d61aca0056155f82625b9fd2c2e7499d) （无提交备注）
- [`7cb98684648b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7cb98684648b2802a8672fa56e2ef5bcc4ecfda6) （无提交备注）
- [`c0b6be9e2b69`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c0b6be9e2b69760018cdf2df878a3b9e9cef4505) （无提交备注）
- [`401925f10ff9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/401925f10ff96156f11ed6d06f74396c72d231d1) （无提交备注）
- [`e9a7d304f51c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e9a7d304f51cfb4092381067980410edad03017c) （无提交备注）
- [`eb19083137dd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/eb19083137ddf2ffd440468dcf10024efae3e091) add：gl
- [`cccb386a4f65`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cccb386a4f65e86b3f69def962cda513bd6694be) （无提交备注）
- [`6fafe3df6ff6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6fafe3df6ff65f2d04ca36773ea63c3e28e9c95b) test
- [`3346aee14330`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3346aee14330c3bfb6dfb585009f2ca8f6456cd3) （无提交备注）
- [`523941b2a1ec`](https://github.com/CMDBookDevelope/Phi-TKC/commit/523941b2a1ec7fd1dc37ffb4dbfb9068c64595bc) （无提交备注）
- [`20b98be261b8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/20b98be261b8303acf4d72b16991cb4f31ce3512) （无提交备注）
- [`49494ff08806`](https://github.com/CMDBookDevelope/Phi-TKC/commit/49494ff08806c57b470a0ab188e4ce548727539a) test
- [`365d98bb7b8a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/365d98bb7b8a236a746eadd2527a1894abdef90a) Update Cargo.toml
- [`032b621bf9a7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/032b621bf9a7c0d30a1363d878e6b29492ffd970) .
- [`4fcc314fb7c0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4fcc314fb7c01d703a8041ca0383eb2e6743e08a) （无提交备注）
- [`976991ff1408`](https://github.com/CMDBookDevelope/Phi-TKC/commit/976991ff1408ed3ce56a3a11aac20d2b0a15c6af) sysinfo
- [`87d0918fe6dd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/87d0918fe6dd7dfb5f5bd399465bc6dba8b94793) test
- [`14c5014bac8e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/14c5014bac8ee1472c0f79b11cc9fc27636ce1ac) Update
- [`eb9bfa4ccd78`](https://github.com/CMDBookDevelope/Phi-TKC/commit/eb9bfa4ccd781df2a54919602bd1a9353c9a1275) test
- [`44050211c1c3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/44050211c1c31e3ed606932b5643035b67fac9e6) Update render.rs
- [`3df6fda19a56`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3df6fda19a563e1d73b42a70ab32a7cfa7b043fb) test
- [`a61ce51b1f3c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a61ce51b1f3cd033c30bb4ec07cfc6173c2cab49) （无提交备注）
- [`4f85f0269ff6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4f85f0269ff6df9d1a719380d6a2b8ded5aa6c85) test： Hardware Acceleration
- [`be8fd6a3e144`](https://github.com/CMDBookDevelope/Phi-TKC/commit/be8fd6a3e1440f237e81dc17bbdf6a3fc8a6b01c) WINDOWS：PATH TEST
- [`a84b3a890ff3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a84b3a890ff3223d0450130a0f7701e02d6b253d) （无提交备注）
- [`711e3c53aeec`](https://github.com/CMDBookDevelope/Phi-TKC/commit/711e3c53aeec94646158bdf3f983b115b20295ae) （无提交备注）
- [`fea842ad9e99`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fea842ad9e99ea46ef8f771d144ab05f1105df18) （无提交备注）
- [`e3f833c8f168`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e3f833c8f1683b86f068100a1cea2d47604d29e9) test
- [`0f5e4df27d05`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0f5e4df27d05133106dd34df68435763ccde3014) Path
- [`569396ccf3f7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/569396ccf3f71a1f00ba0742745d6263b6109ac2) test
- [`7fd63e3ea750`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7fd63e3ea750cc949b7502e3839f3b84df1d3ae2) test
- [`a2af17b84d08`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a2af17b84d0866052c3c7a6a42277a8316545980) Update App.vue
- [`bc0dbd07cedb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bc0dbd07cedb272ada853aa5bd3f44990d982da4) test
- [`d7db99ead081`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d7db99ead08148dcad74ca9f627da3865184131f) 更新 App.vue
- [`e76a5b2aa1e1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e76a5b2aa1e1e050b3780d128b5bb77c31b8f447) 更新 App.vue
- [`838f81f3162e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/838f81f3162ecfde9fb52500b4dad22688ab1d66) Modify: CSS anim
- [`59865cd088bc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/59865cd088bc53ffef3dbb1d01e214c03bc5719a) optimize：distribution
- [`b67cff4f7222`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b67cff4f7222cbec968c79be3e25aa79a6a52a59) Modify：UI
- [`347151c0f658`](https://github.com/CMDBookDevelope/Phi-TKC/commit/347151c0f658b582e5bbf0256475d899e43b7a78) Update ConfigView.vue
- [`8d53e8916abe`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8d53e8916abe7f432e6c9f9afa7b78b2f3a141e2) test
- [`0f48f026e9e8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0f48f026e9e8762e4bae03da17c42becac6cd484) modify ui
- [`bdab853accdf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bdab853accdf15294ab079217580472321a0d5dd) Update App.vue
- [`ad73ad45d738`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ad73ad45d73827b59e93ad0d1bf53da26039cd62) Modify: UI
- [`68c819db8869`](https://github.com/CMDBookDevelope/Phi-TKC/commit/68c819db8869f1584adfd6f80bfe7ece5dd6ba01) Modify：window anim
- [`a1bfb9190fde`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a1bfb9190fde91a6205fe6224c9fcabfd53668e2) Modify
- [`edc3c415a25f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/edc3c415a25f259710e64e983b85254e48fb27bd) Fix: UI anim
- [`525a7156d23d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/525a7156d23d3e32d0314bfdd695d930dc3ff122) anim
- [`ce6c7096ecf1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ce6c7096ecf1ff0575b0af99c0129e0b04d16e2d) Modify: ui
- [`a926b573d412`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a926b573d41222f595fcfa7b12504a7df3faf40a) Modify: UI
- [`c36ad33b01cc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c36ad33b01cc7fee58102e5838d0aead31770b87) Modify: UI
- [`95632b965230`](https://github.com/CMDBookDevelope/Phi-TKC/commit/95632b965230c8c8d2cad1ff990b83c7d27d5aa3) Modify: UI
- [`5f71866db2b2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5f71866db2b21f4853e5d13522c43cac6c04d957) qsv
- [`ff4ff252afe0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ff4ff252afe0e57e5e49bdb1fdb0e3b57afc839a) Update render.rs
- [`ba7baf729609`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ba7baf7296092ebd7c36ee33c0b77f88ef276365) args
- [`c52bbb732e9c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c52bbb732e9c69f416d2d4b4a1801aeb1c3836ce) TEST: FIX
- [`262550b94946`](https://github.com/CMDBookDevelope/Phi-TKC/commit/262550b9494638ef190c12ce440d026dce2ac563) - We'll tackle it later.（qsv）
- [`24b1f4be2be7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/24b1f4be2be7ff9053594c50f1392287a8311765) 更新 render.rs
- [`6a5b617f65bc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6a5b617f65bcf9920ddbe2f98e5e00c46b727de8) 更新 render.rs
- [`bca71103b543`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bca71103b5431b2a77cfd6c100d21286f8d082d0) modify:candidates
- [`e00351a5803d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e00351a5803d9226a1d73673e0ca02a0773d72a9) 0
- [`573f8d5f0d4e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/573f8d5f0d4ec4587944e0cb145d491674b37cca) Update preview.rs
- [`7ba473783d7f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7ba473783d7fb2967a3c7d32ec12c3413b042ce6) Update main.rs
- [`899246de2118`](https://github.com/CMDBookDevelope/Phi-TKC/commit/899246de21189ff6af6735b0076ddf3d72519e5d) test play
- [`9d34010d513c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9d34010d513c39ab2d6091b7599527cf571452b9) ；
- [`8a541ca8d3ba`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8a541ca8d3baf52412d88bdc0e3bb8fab5ae26ad) test
- [`cf0eed8c2453`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cf0eed8c245365b24d00b06ea6ef05ee54ec0300) Write
- [`e4751dd40f2e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e4751dd40f2efcba06c32eaec508eca55dbdc9a0) ?
- [`ef21cf437a37`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ef21cf437a372d31b5e8959da1c951e078bc3916) Update render.rs
- [`547ccfe31acf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/547ccfe31acf697302340a85ac744da711b60c35) test fix
- [`6656aedf67c1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6656aedf67c1dbf771314bcb62d0559f4de73430) Update render.rs
- [`6762646b60f4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6762646b60f4719eb7ab9812d9d879519b14f8cf) \)?;
- [`d3ec51574d7a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d3ec51574d7a08fad782919692a65262fca262e7) fix
- [`7d176b6d740a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7d176b6d740a217e0697bf81959cfb6e25958a26) fix：qsv
- [`74ad3c24d7c5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/74ad3c24d7c51e8c6acdefbd37f7ec0f53f4f8d3) feat: play
- [`e3d826d2c40e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e3d826d2c40e0a85b745a859c71602e7451f39d0) feat: play
- [`84efde79b0a0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/84efde79b0a0fcf4073d8233dddaa72803e1f5a8) feat: play
- [`a5af01187b93`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a5af01187b938ab6f8ef792bc1fdd94a55de0cd9) feat: play
- [`f02aba45b21c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f02aba45b21c6e92d1263dc6f16225aff11cf91c) Loading disabled.
- [`c8eef7802690`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c8eef78026909cf947b665d98fecdfcf5d630a2b) 666
- [`91aba1253dbf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/91aba1253dbf0108330ae5c4015225909aa0a061) Update render.rs
- [`e8f4c4a05dda`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e8f4c4a05ddac7afa20b6cac90467c863e9ef328) test:fix qsv
- [`c37f81d8fdb2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c37f81d8fdb2fbca08547c11c2131887288da944) Modify UI
- [`c9ecf6c24f54`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c9ecf6c24f540d2f437810b004f24aefc4b27ecd) Update TasksView.vue
- [`7e283c20eca6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7e283c20eca65bf52e57aebf7b5f5476c8e069a9) Update TasksView.vue
- [`a17711a19f56`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a17711a19f56d7dfe6c9cc7197f59464fef80b50) Update TasksView.vue
- [`4855d8dad9c1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4855d8dad9c1ea5ed56c4ba221caa3f71f1fa408) test
- [`0cfbffa71702`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0cfbffa71702c690e473a5025bf79f507dabfa56) task-card:hover
- [`f4346e9121f9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f4346e9121f97eb74235bae0e5bd198466087695) test
- [`b43813a62c62`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b43813a62c62d4750e9978b5893c84b78663cdd6) test：mouse
- [`189d0d270ad1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/189d0d270ad19b8fc18fd8b186aa50d6430c2aa2) 更新 TasksView.vue
- [`924994698d4f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/924994698d4f1b51b61f8eeaedb4cd07454aed83) Update Ui
- [`f8cde24440b8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f8cde24440b87f0374b0aaabbc54e146ce2e123e) .task-card-container {   perspective: 872px; }
- [`bf3297a60d9e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bf3297a60d9ed9f0ff5f797cc199c6aa4640fb0d) Update TasksView.vue
- [`aca30217ee3d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/aca30217ee3d9d32d3ada8e30663b353d02f2432) 3D UI
- [`0e73d317ab49`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0e73d317ab49e5d64db0a3943f4f937e7fe887a9) byd
- [`13278f4308ca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/13278f4308cae91ea6dd52cf50811e8558c95ff2) Update TasksView.vue
- [`8ed615d5f909`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8ed615d5f909cdb75576070c5f9b06dc294c0f9a) test：UI 3D
- [`b19293a6889e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b19293a6889ec401a11fb9fc42b4a88f076f57d9) Update TasksView.vue
- [`7e2ede6975e8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7e2ede6975e8d99568927c0e6b621035e2ce7bb9) 3d
- [`2e4135b78739`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2e4135b787394403bc4bf4dad36579a45c817d1c) Update AboutView.vue
- [`e8d7882c51e7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e8d7882c51e76557059c15bdc65de951d1fe519d) Update UI
- [`d5f7e298b748`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d5f7e298b748b7d2bf558e0df096a5bc225a9014) Update AboutView.vue
- [`1c8d28c5e89d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1c8d28c5e89d63a473f79d46b1ed602e7d9f2c97) Fix
- [`02d59972ce4d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/02d59972ce4d7aec3bdb017d4df17f02d0c765a6) Modify UI
- [`ead0767a2357`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ead0767a2357b1000beabeb97e53d414cd4999b2) Update UI
- [`2a133ae898d4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2a133ae898d41b7b9527dcfc1b0e98bb96e14376) Update TasksView.vue
- [`73144c77ba6d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/73144c77ba6dc35faab568f2952bc8f98986c975) Update TasksView.vue
- [`d0945ed1d62b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d0945ed1d62be96743f428828130f12576f9980c) Update UI
- [`801eed98240b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/801eed98240b7f88bc7eb99ee80dfd2bfc7e600b) Modify: UI
- [`084dfe00cad0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/084dfe00cad02420b35d3fce5c3e823b092068b5) Modify UI
- [`9b79c08a26e2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9b79c08a26e2f3a6afac169fa5b1c37b61256bf5) Update 0.8 aim
- [`af39d45ccc3a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/af39d45ccc3a48f8bfe61643c39976f5554692bd) Update TasksView.vue
- [`c2f8134969e0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c2f8134969e0d262966c393f06cf1429357b4338) Update UI 3D
- [`9484fb15273a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9484fb15273a808bb4d938f0924a647ef09dd9c2) Update UI
- [`84b3cccdb17b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/84b3cccdb17b877a301bf28459e14468d13face7) Update TasksView.vue
- [`22dbc48a8feb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/22dbc48a8febfe5aa476a5cd263a939cf48e557d) ？
- [`76664c7a23b6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/76664c7a23b643d1355297d41dab19b213fe20de) Update TasksView.vue
- [`f121450668dc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f121450668dce440270b747eae4a56ac163d0760) Update package.json
- [`44786eef2b57`](https://github.com/CMDBookDevelope/Phi-TKC/commit/44786eef2b570d8138dde78e0837a8a7921e23bc) Update package.json
- [`02f8995ccf79`](https://github.com/CMDBookDevelope/Phi-TKC/commit/02f8995ccf79687bb9e8888644eccb404a398f92) test
- [`f82f8f8b60a3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f82f8f8b60a3b14b407fe51065e522966a3186fb) Update package.json
- [`4c64a9efd60f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4c64a9efd60f951f9da7c8585272da8adfaea62a) Update TasksView.vue
- [`1d455f150c0c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1d455f150c0cbca33b11e7759ef41d4f7a47dff5) Update TasksView.vue
- [`6a6d61b35644`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6a6d61b35644b03a193c2bbfcb81d64fae53620b) Update ConfigView.vue UI
- [`0fb02019e82b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0fb02019e82bd28231fcbf635c3b44137c607876) refactor: new ui for ConfigView.vue
- [`ec587e43a72f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ec587e43a72fe90b7adcae79265a544cc78ecd03) Update ui
- [`dc4e4e761142`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dc4e4e761142e156c35f7102852615ee85924e2a) Add: showFolder
- [`e9afdf251f02`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e9afdf251f02d6bbd152e8fe610ffc8c0d05be15) Update
- [`1dc77841d3af`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1dc77841d3afd4053e6dd8b2b23c65448e7379e9) output\_dir
- [`4f5d35f923b5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4f5d35f923b50f9ec8c18e3dedae90241372578b) Update TasksView.vue
- [`cfd227f381ab`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cfd227f381abb10426b838a687c0df0a66b65c5b) modify: show in folder btn
- [`83e83f1a7e93`](https://github.com/CMDBookDevelope/Phi-TKC/commit/83e83f1a7e936d36b877c9c8efeca9aaf95b5a1d) hide
- [`65077c31886f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/65077c31886f2205c6aa036fda324a63fd42b47c) Update App.vue
- [`3dbdc6c57e39`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3dbdc6c57e39cd8ec8280025368cd652603bac61) Update App.vue
- [`30b5b80a0a7d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/30b5b80a0a7d6be57bcca15c9eccb84b17d519d9) Update
- [`25fbde6905de`](https://github.com/CMDBookDevelope/Phi-TKC/commit/25fbde6905de37a2a21d011af24024651c5bed80) Update App.vue
- [`e8e0d9401c43`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e8e0d9401c43f935d8e518f3e53bf03b349c69b4) Update App.vue
- [`6e5d2e3ae158`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6e5d2e3ae15803dae718ad0ab4a91defee0b2a2c) Update
- [`4a56cd64cb66`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4a56cd64cb66a3a42c04be147ce0912197eabc69) Update
- [`27a0e4778e56`](https://github.com/CMDBookDevelope/Phi-TKC/commit/27a0e4778e5663653386044ce4d3e976194e1d43) Modify: UI
- [`c3a2fdfad09d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c3a2fdfad09d5d898d5c7201aa44772615b18376) test ui aim
- [`f77e52873e93`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f77e52873e9371b9b2d1eb7cc16ec4ac9c966b6d) Update ui
- [`bda4679d6817`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bda4679d681726f88b6774f232bc41f598238477) Update App.vue
- [`142e31ed582d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/142e31ed582d061cdc07c8f9ff89e27990ca1400) Update ConfigView.vue
- [`6b2c57a9c5a1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6b2c57a9c5a1e47f4c158e22b77e1b9cfdffd3df) Update App.vue
- [`7e86367605db`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7e86367605db6efce1530fe32897905f3badd5fb) Update ConfigView.vue
- [`07e2039a3067`](https://github.com/CMDBookDevelope/Phi-TKC/commit/07e2039a3067d81e9d57115cacc59274b57e5703) Update App.vue
- [`33d1ddbd7321`](https://github.com/CMDBookDevelope/Phi-TKC/commit/33d1ddbd732124597da081517efbe03f26163ea2) Update ConfigView.vue
- [`6ce484a83a46`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6ce484a83a468f9dc569dcc72c2391e68cb68774) Update App.vue
- [`63637bb0f29e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/63637bb0f29e7ea7cb188a4609530a08ca51af30) Update App.vue
- [`dce3ddc31272`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dce3ddc3127217a37089541de7e19a548beb9d54) size="20
- [`e37ab55b7bee`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e37ab55b7beef35b573386843b0c64e03cf7a1b1) Update ui
- [`e2b8df9f168f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e2b8df9f168f930217f5edaf89f78758c6b97bbd) Update App.vue
- [`bbbbbf84d414`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bbbbbf84d4147ac18f1ff6a1f842f0cd7a2b227d) Update ui
- [`e5dd3c49fabc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e5dd3c49fabc4eb96993fb152f1be5d4cccebac6) Update ui
- [`74cb3df7fca3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/74cb3df7fca3d5b30cd2088057ed91b6816f72b7) Update main.ts
- [`c29702ec0f3b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c29702ec0f3b920bc594dd343531d40449a9ca96) Update main.ts
- [`531a39b26270`](https://github.com/CMDBookDevelope/Phi-TKC/commit/531a39b2627051f2cb0ff5dcfa04f3cb85e16dcb) Update ui
- [`4c096e2a2925`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4c096e2a29251c3fa9b9c3889d574aa630397888) BrowesrWindow
- [`e2cbf7d0ff06`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e2cbf7d0ff06c751c6d9456cb03f4342800476ec) Update ui
- [`cfec6b4a8c6a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cfec6b4a8c6aed56bad915c5293bcaf0cacab691) Update ui
- [`0e68197e5649`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0e68197e5649200cbace40268a6322be59fe51ee) Update ui
- [`a506611ca4b6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a506611ca4b62782b8561ad31be569ccccc6ef6b) Update AboutView.vue
- [`b1170deef932`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b1170deef93245a437f23dee915d200eb9b474dd) Update App.vue
- [`e89b3f8dffa7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e89b3f8dffa7782d11e85823e28b6d05811738ae) test window
- [`fc2ade7c61c9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fc2ade7c61c9c190ec9d83e7e4f279ea6e7d695e) Modify: UI
- [`06d4f140c34f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/06d4f140c34ffeb6a83197b5616ca01a03dbbce8) Modify: UI
- [`aba5ba79576f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/aba5ba79576ff5751f0737466baf26c99d7d4a74) Update App.vue
- [`2319b2eeb6b2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2319b2eeb6b2178e7c1958ebdbdb866efad841e3) Update App.vue
- [`4f2faed30adf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4f2faed30adf7dfa4259e7b500e40ecfe0888841) Update App.vue
- [`4cda891e82cc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4cda891e82cca0791c46c45a51c5819959c807ca) Update App.vue
- [`b60682579b52`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b60682579b5261dc1a5a58070d374fb67babd9d5) Update App.vue
- [`049f3d2babe0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/049f3d2babe00a2cc7207cf1eeafb34b531afc33) dark-theme
- [`b90d1e279852`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b90d1e279852bf5b457616aa82ceffff8bcdce2b) pink-to-blue
- [`c235f3e7d92e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c235f3e7d92e858dcf457e0a13f020f762acc3fa) Update theme.ts
- [`9202f8e22538`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9202f8e22538d20c02188c5363826efe96ed4126) Modify：tips
- [`abd41ce4f308`](https://github.com/CMDBookDevelope/Phi-TKC/commit/abd41ce4f30818f48a8f2a823eee5fc82bca70d4) dark：false
- [`abe3e035a8f9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/abe3e035a8f98b3505b092bf58f52589f0846ad1) Update RenderView.vue
- [`44406e2c5419`](https://github.com/CMDBookDevelope/Phi-TKC/commit/44406e2c54192845b812e2c907a36ce64ffe4bee) test
- [`d073016c6123`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d073016c61232be429923e79f11ef4d67afd0527) Update App.vue
- [`a7fe5b770e29`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a7fe5b770e29df4130c7451c4eecdf6248474357) Update App.vue
- [`019e50d502d0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/019e50d502d0665c222f47c33e2aaa6a014e48b7) Update App.vue
- [`6433ddfb5790`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6433ddfb579050e128a4878936f75f3c43654bb4) test
- [`3b29722a0a95`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3b29722a0a953a5ba3bfcae3c434fac5cfa9490a) Test
- [`5b10ad0103ad`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5b10ad0103ada8462640b882fd41852ce44a72d2) Update RenderView.vue
- [`44248ca34f69`](https://github.com/CMDBookDevelope/Phi-TKC/commit/44248ca34f691f3e755cebb8f8cea8432a31f43b) test
- [`c330df1a56e1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c330df1a56e16a5df91bfe6fd55fa0e543d568a4) Update App.vue
- [`b22c8ba5babe`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b22c8ba5babe7a07643b3ba95b391444271e3f37) Update App.vue
- [`a2715f3bf4c3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a2715f3bf4c3ebf838dd7314daf58b7acf4acaa5) Update App.vue
- [`8f33e2b68920`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8f33e2b68920a6298e540b9b0e2d4677382e6539) Update App.vue
- [`40df0d16a3c6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/40df0d16a3c6f60ba646bdbb053110898df35287) Update App.vue
- [`36cf4a348e6e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/36cf4a348e6e50b3d89e42c79aff28ebe5b03c4e) Update App.vue
- [`bbf3f99be1ac`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bbf3f99be1ac589feac4a5acf69901c9a0008cc1) Update App.vue
- [`fc151e41044a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fc151e41044a1167f52e42e6471f7bc555cbdb1f) Modify:UI
- [`25c56427bc46`](https://github.com/CMDBookDevelope/Phi-TKC/commit/25c56427bc46716b0d861a9e7b543aad6b9aa59b) Update RenderView.vue
- [`a0cdf2f31fd2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a0cdf2f31fd2d56c68b24af4f476a3ec93c176ea) Update RenderView.vue
- [`3f463c947a82`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3f463c947a82b6aefd8674e58a74205bd31818fb) Modify：UI
- [`4019ece55b5a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4019ece55b5a358e7ca6adc3c4d86272355b12fc) Modify：UI
- [`7d6c57b00805`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7d6c57b00805a9c1dbaba86990beb4eec0b5eb34) Modify：UI
- [`bfe91806a666`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bfe91806a666332214122a3a01858748725f4e2b) Update Cargo.lock
- [`a3821c33bb4e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a3821c33bb4e6e8d9af12cdbdbabdc3adc01c70d) Update render.rs
- [`3ac00e4a5f0e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3ac00e4a5f0e5fe1129c25280b5c9705c371f9aa) Update render.rs
- [`ec84688c44d0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ec84688c44d097847708c4ac98f3a1cebc99a0f1) test
- [`7437d58e587b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7437d58e587b6774fb37da81521f66577b4010cc) aa
- [`ad3557043a41`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ad3557043a41e3ef6da1263bdbc64ba362214083) fix: combo
- [`7706943728df`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7706943728df251ab11106c6378643fa1de3a473) dd
- [`155c338b1e21`](https://github.com/CMDBookDevelope/Phi-TKC/commit/155c338b1e21ee0cd9e4d600bf9a24d7296d9671) Update render.rs
- [`27349c950b1d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/27349c950b1d5937290c7cfa89511aae37983c6f) fix：build error
- [`4ae5baf712d4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4ae5baf712d4a5d86a1023326f6a41fb6e878a0a) Update Cargo.lock
- [`197828ee48e2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/197828ee48e2b8005dc0545405dd79116077f667) Update AboutView.vue
- [`21abf7440d1c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/21abf7440d1ca57ff04cfc182a201d19fca15568) Update AboutView.vue
- [`132b32a9d3f6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/132b32a9d3f6b7183c1590c42725cedb2eba4cdd) Modify: UI
- [`e332e091c6aa`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e332e091c6aa074b709b80e70db88eed7c85ce6a) Update Cargo.lock
- [`2884e05fd470`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2884e05fd4707bac5e71b4869a851788cb96a756) Modify: UI
- [`13ecb64027d6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/13ecb64027d6286ec953e4524aaf45de4ae8bf99) Update render.rs
- [`0cfca53b10ca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0cfca53b10cad18938deb648fed194bbce3754e4) test
- [`a53c452ec80d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a53c452ec80dacb6e8df63779e32b1643024d3a5) fix: build error
- [`76427f55b271`](https://github.com/CMDBookDevelope/Phi-TKC/commit/76427f55b271a8d17769f31c7a419768d3cf1373) Update Cargo.lock
- [`84a9e6b3ff0e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/84a9e6b3ff0e1a08c77394598999de7f8a932ca3) Update version 0.1.63
- [`390390a07cdf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/390390a07cdf018f5a40179c61c869c670526511) Update version 0.1.63
- [`136a2bcf5709`](https://github.com/CMDBookDevelope/Phi-TKC/commit/136a2bcf5709b0a434a7621f540c70d6c53eeecc) Update version 0.1.63
- [`2e97977e7384`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2e97977e738417c01cc2d419915eae285dace3ea) Update Cargo.lock
- [`2722c38b229c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2722c38b229c47f27e24d55d952196db0fc5201e) Update Cargo.lock
- [`577b0b8c5a4a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/577b0b8c5a4a48711c8623401ad017ef0af154e8) Update Cargo.lock
- [`abf3f945812f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/abf3f945812f77ae2a8b8194b4122b8da66353e5) Update
- [`61fadc2fc53a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/61fadc2fc53ab1f162bf8afba1d629d7e721d4e1) Modify：disable\_loading
- [`d64a02e8a4e5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d64a02e8a4e546627f589b990530f15fc018d39d) Update Cargo.lock
- [`fd523f94ef5d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fd523f94ef5d61bfdf486e96a3fa7219d43197b7) Update Cargo.lock
- [`e610b95edcca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e610b95edcca1e0096da9fe4759f5d866cb089b7) Update Cargo.lock
- [`104f34261f59`](https://github.com/CMDBookDevelope/Phi-TKC/commit/104f34261f59e2ef99246daf0513b916eac9c8f2) Update Cargo.lock
- [`26be26d467ed`](https://github.com/CMDBookDevelope/Phi-TKC/commit/26be26d467edb7aec310d3e9755a1454ff01976f) Update Cargo.lock
- [`49379869b02e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/49379869b02e30575dde3dd5933860bd7f84f51e) Update Cargo.lock
- [`f915eb36a9db`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f915eb36a9db39b94a7f4d7a70986cc031f67aa1) Update Cargo.lock
- [`a30761d909f5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a30761d909f599e0aa0abd6dc9a7bda20a8e7150) Update ConfigView.vue
- [`9d2bb74f794d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9d2bb74f794d636b09d139fa51bc859c8138e1d0) Update ConfigView.vue
- [`317083ab1063`](https://github.com/CMDBookDevelope/Phi-TKC/commit/317083ab10639f0dc4e7a5789ea29970b2a0b213) Update model.ts
- [`e38c0af9de54`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e38c0af9de54b69511004193caba330c4b71f8a5) Update ConfigView.vue
- [`b7a2948fb3fd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b7a2948fb3fd90a7595d03b7c2d42d4af14321ec) Modify:params.config.ending\_length
- [`c3ca76bcc3fb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c3ca76bcc3fb4ae9242c1cf5cc0590a24c40d913) fix: tweak offset ui
- [`f25d098a2e83`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f25d098a2e8384d89418c5d6806e92d95f9d8b18) Add: EndingScene
- [`dfb5175921d8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dfb5175921d820c4ae67016fc5a341e6b37ba5bc) fix: ending
- [`2828ed81e0ce`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2828ed81e0ce697495557078dc76166399628677) Update render.rs
- [`80453cf9e662`](https://github.com/CMDBookDevelope/Phi-TKC/commit/80453cf9e6629c2f245f42ef0d70f85c1189d9de) Test: disable\_loading
- [`bd39f12a3c1c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bd39f12a3c1c24f24f6455c4c38ffe96020ca401) Update Cargo.lock
- [`ecadccbd3731`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ecadccbd3731e19fc20d83256a9d60650393b36f) Update Cargo.lock
- [`8ba089ec79a0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8ba089ec79a0ad50a8508f2242f610ea5cefbf0c) Update Cargo.lock
- [`910cad09603b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/910cad09603b5e72ee8ec6e7b743672c16a67f62) Update Cargo.lock
- [`d99cccb292c4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d99cccb292c4e7bd9b0db916a200b697f0da7f5f) Update Cargo.lock
- [`34dad18eb4b7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/34dad18eb4b73c1ada2878207e4a0aa3dd279aba) Update render.rs
- [`2056f617e2df`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2056f617e2dfc897a895183511ad2fa720b8176e) test
- [`940f48506239`](https://github.com/CMDBookDevelope/Phi-TKC/commit/940f48506239e4754817a5b0b9633309a427a6c2) test
- [`09ac52e20f3c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/09ac52e20f3c695516edf34fa2ba198180044c04) Update Cargo.lock
- [`96e684269875`](https://github.com/CMDBookDevelope/Phi-TKC/commit/96e68426987591dc80534b3f4091db4d8a675e54) 更新 ConfigView.vue
- [`d1284bf6b1e3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d1284bf6b1e32f72e73fdad0c927c1ba7cada4dc) 更新 model.ts
- [`07373a828e4a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/07373a828e4ab5a85fe72d1711d139e4b3b1d38d) fix:prpr bug
- [`408565f56a24`](https://github.com/CMDBookDevelope/Phi-TKC/commit/408565f56a24fba69aaa92c3807b8b53b072b992) Update tauri.conf.json
- [`290fe8f848cd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/290fe8f848cdf0e470906bded2bbc54168510e40) Update tauri.conf.json
- [`72a13d256747`](https://github.com/CMDBookDevelope/Phi-TKC/commit/72a13d2567475ad5e057f602aeefd914f86005fa) Update Cargo.lock
- [`379e08da6b53`](https://github.com/CMDBookDevelope/Phi-TKC/commit/379e08da6b53f7d382bbcfe5768b1a7d7095fc7d) Update package.json
- [`496cedbead5c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/496cedbead5cbd8bb530b62718ef6faafb5093c6) Update main.rs
- [`7452e84c1346`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7452e84c1346c43218cdc55d180359864396e2cd) Update package.json
- [`c6975bdb3c63`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c6975bdb3c63c2f27070c4a875c3ee3c8499f74a) Update pnpm-lock.yaml
- [`c8506a15a88c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c8506a15a88ca7de1abd6c760ba4021dbfbc723c) Update tauri.yaml
- [`ba03190a96d7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ba03190a96d741e486f20e6a61e6fc374e52e2ef) Update Cargo.toml
- [`c42eaf2a9d38`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c42eaf2a9d38085d2f1f25dab5edea8347d8a501) Update Cargo.lock
- [`078136fb5999`](https://github.com/CMDBookDevelope/Phi-TKC/commit/078136fb5999edcd0659e7b35f94dd98fb5a89ad) Update RenderView.vue
- [`10a93626071b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/10a93626071bf5850113a8af1e6e024fb20db0ec) Update App.vue
- [`e6f4d1aa96be`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e6f4d1aa96be3703c42af939ad5fc5e045c52072) Update AboutView.vue
- [`4636de36ae44`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4636de36ae445511f38615a43d5e57b7cc899d38) Update README.md
- [`32a210f14a1e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/32a210f14a1ef0cca067f12770970e5b21b46d7f) Update index.html
- [`56dbc8955b8f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/56dbc8955b8f33f04588cb78d81358b158c3c710) Update package.json
- [`f321bc1e05a2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f321bc1e05a25996ed9c9d6c72b4fcf0b264ff12) Update Cargo.lock
- [`0e369b352c44`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0e369b352c444911a6be6588d2621c113de44b7d) Update Cargo.lock
- [`fc6feb4036b8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fc6feb4036b8440f29d20e0427d8041336bdb51f) Update model.ts
- [`7e91a7e232f8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7e91a7e232f8fb561d614ae3fecb5cef0306c888) Update ConfigView.vue
- [`28aa05e049e1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/28aa05e049e1469850afafecc931b2e5bd8e29c9) Update ConfigView.vue
- [`b5ceca126bdf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b5ceca126bdf4cc37ad6dd34b0752f29a5ffe197) Update ConfigView.vue
- [`d24b9d8c4518`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d24b9d8c4518526c739192ecafe78b9ba517e6b9) Update ConfigView.vue
- [`cd39b4972895`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cd39b49728950cb22331fff72dcca979c86a942e) Update render.rs
- [`50febdaef8a6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/50febdaef8a6a34189ea8499b9de57db7653b8d6) add
- [`7bf31c308ab9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7bf31c308ab9feb31e9f81dedf3fca6db8c0e358) Update model.ts
- [`dc64bfbb3d90`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dc64bfbb3d90f6f107827cf71b453a78d20ddbce) Update Cargo.lock
- [`eb864ac3c798`](https://github.com/CMDBookDevelope/Phi-TKC/commit/eb864ac3c7988742b17fe14442fcd877dc985cfa) Update render.rs
- [`749f192b652d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/749f192b652d4289e3a2607591ff528bac33374c) Update render.rs
- [`c755a110eb63`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c755a110eb63f5bf207e9d632f4083c12267d225) Update render.rs
- [`40537f81be51`](https://github.com/CMDBookDevelope/Phi-TKC/commit/40537f81be51d7f24eead7c28dfc4a242a7a8761) Update render.rs
- [`6477902a6fca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6477902a6fcad565cbf3f463b973be16c81263a0) Update render.rs
- [`4cc30a7dfbb4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4cc30a7dfbb4398ff99842571305edcf9439e689) Fix test
- [`3fc5a31582f1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3fc5a31582f18056ebded344272572761893b782) Update render.rs
- [`ba5b430c98b5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ba5b430c98b5bb7bb936c1e12ebe9aeeda0f641a) Update render.rs
- [`ca4b9166e096`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ca4b9166e0963e4e9225a0011f21a78342ff1f80) nt
- [`285b51167f63`](https://github.com/CMDBookDevelope/Phi-TKC/commit/285b51167f6397b791065436b29371485e8d735f) Update render.rs
- [`da99e3427054`](https://github.com/CMDBookDevelope/Phi-TKC/commit/da99e3427054f2623cb915b872f66062b8af9aa8) Update render.rs
- [`957392b69fde`](https://github.com/CMDBookDevelope/Phi-TKC/commit/957392b69fde39eec45cbaf85938ef97ef760dfe) Update Cargo.lock
- [`3f8126189cc3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3f8126189cc352d2bf78791e4d18e05daa30fb29) test: momo sfx
- [`64b67d5e4968`](https://github.com/CMDBookDevelope/Phi-TKC/commit/64b67d5e49686e227369cc5588067bd034f47d17) Update preview.rs
- [`aee3230b8359`](https://github.com/CMDBookDevelope/Phi-TKC/commit/aee3230b8359522679437646dc3951ba90e5a374) Update render.rs
- [`7ccc67a262ab`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7ccc67a262ab5ad67bb38d647013da69d74e7183) Update Cargo.lock
- [`3ea2f23ab23e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3ea2f23ab23e2f781a0b13d099b18c34cb29df06) Update Cargo.lock
- [`ec951ad274f6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ec951ad274f6d7324ad235af8f3d2b3dcd9b1f3d) Update Cargo.lock
- [`faff1909a0f6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/faff1909a0f67bfaa63b04f94c88a2a47f6e7088) Update Cargo.lock
- [`b73172a69665`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b73172a69665b4c4ba1693c810fc6b87648e4f07) Update Cargo.lock
- [`b56222e9b700`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b56222e9b700502522cdfc3351b0ba2b7685879a) Update render.rs
- [`6d9992e54991`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6d9992e549912ebc9707c65d75d50ba33d59b5b1) Update render.rs
- [`3ca600b7ccf6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3ca600b7ccf62ae14e694443ba3eee8c9020a39d) Update Cargo.lock
- [`2f0548042307`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2f0548042307ac270aef9c70cb6ed6d13d63c289) Update render.rs
- [`508b651d4084`](https://github.com/CMDBookDevelope/Phi-TKC/commit/508b651d4084b3a38152a66a4e86004c649726e1) Update Cargo.lock
- [`ca6f876928fb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ca6f876928fb6847fa836a508b40e0fd02f7ed88) Update render.rs
- [`b875c32b009f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b875c32b009ff8eb457628b138217ece9e6d99d9) Update render.rs
- [`59feac7882ef`](https://github.com/CMDBookDevelope/Phi-TKC/commit/59feac7882ef5696061f240e59ecc12366420858) Update render.rs
- [`e756504ac587`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e756504ac587cdef4df4e439a0acd680997ec2f5) Update render.rs
- [`463281e8594c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/463281e8594ce955120632a012f4f7f42708751f) test
- [`9e76d4485fc0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9e76d4485fc00dd0e2a0e935ab1f317fabad3cd5) Update render.rs
- [`69e4e44954a5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/69e4e44954a54876e5b82b2981678d078c2baba8) Update render.rs
- [`c5237a440984`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c5237a440984f4a5bdf206c190eb3155bffc94d8) Update render.rs
- [`a166755fe136`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a166755fe136d8e09d2e4c06784a82753810c56f) Update Cargo.lock
- [`6c6cd8e4192c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6c6cd8e4192c95effa99c0b1a3e204d54516d32f) Update Cargo.lock
- [`a895e6edaa43`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a895e6edaa430c7a6be9261f3ad56cd1d86616c3) Update render.rs
- [`44f78a17ce0b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/44f78a17ce0be92eb2c6a827cda91af212b55e86) test
- [`d1fbf638bc15`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d1fbf638bc15e7bca842b2b93087d5557f8827eb) Update render.rs
- [`8053667ccf9e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8053667ccf9e8babb9f3f24c01b717e3ac5a3700) Update render.rs
- [`7b0b4c923c9a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7b0b4c923c9a53633ec599c065c49e36a3100208) Update render.rs
- [`40ea1e68b6bf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/40ea1e68b6bfa02a50d068583a911a2cf015127b) 回调262
- [`12c43195f909`](https://github.com/CMDBookDevelope/Phi-TKC/commit/12c43195f909c5a28da4f05a9a006f4dbbe25d8e) Update render.rs
- [`c7df21a70d60`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c7df21a70d6061d007fe6be1961813440b292c46) Update render.rs
- [`9e86c1e14fe1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9e86c1e14fe1c098ea14d49b06d45d8f417d9e3b) test
- [`e9f23143ce62`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e9f23143ce62668064ab97a08d5c3126aad4f13b) Modify:ending
- [`1a2b2d11ee3c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1a2b2d11ee3c1dcc4c5ba73de064d85e463c656c) test
- [`a301a6804f42`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a301a6804f4296088822d94132e20177f3bba454) Update render.rs
- [`6693ca17b1aa`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6693ca17b1aa00c7f74f1f6ceaaf0993699dade4) Update render.rs
- [`65569853f60f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/65569853f60ff16cd196ce346384aa247999db01) Update render.rs
- [`621976662cfa`](https://github.com/CMDBookDevelope/Phi-TKC/commit/621976662cfa2fbedfab0ac81bc6bbc05699b3d2) test
- [`f969d4d1bfd8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f969d4d1bfd89734fb6c01f41e2c695c0deae788) test
- [`e2311e52d7c3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e2311e52d7c31f61f209ae3ce782a1e717bc209c) test
- [`8c6898c089db`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8c6898c089dbcfb67b0cb43576b06b562b2f2dfe) Update render.rs
- [`4cd94a7f5fc4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4cd94a7f5fc442cae77969cef1620fb5d6ef839b) Update render.rs
- [`d44f1d8fe206`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d44f1d8fe20646067b56fa2f27311bfbcbf103bb) Update render.rs
- [`72c0f777d170`](https://github.com/CMDBookDevelope/Phi-TKC/commit/72c0f777d170aa6201a470d021a18a98c9e72222) Update render.rs
- [`8b5faf03050a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8b5faf03050aab7e03453b9eb0e1596366f2e35c) Update render.rs
- [`f406c9f95f4b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f406c9f95f4b98299cde988c7c15dd46a5d88366) Update render.rs
- [`7f07adb44172`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7f07adb44172d30ce8f9f7572ebe1195c2fdc234) Update render.rs
- [`8dcb173333d4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8dcb173333d4f1d6569f13b057adc4cbb3b56d5a) Update render.rs
- [`de63979cef49`](https://github.com/CMDBookDevelope/Phi-TKC/commit/de63979cef494ac47835a11c153a5578ec444abe) Update render.rs
- [`22f8f1509b43`](https://github.com/CMDBookDevelope/Phi-TKC/commit/22f8f1509b43f3cdbda5283eecfa52d7c44cfca7) Update Cargo.toml
- [`74eaf26d6fdd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/74eaf26d6fdd4e1710d1a7e79882b58754319483) Update Cargo.toml
- [`f8a76329c79b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f8a76329c79b696597c0742b7ae96f64ea9201d4) Update Cargo.toml
- [`1a418930d98d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1a418930d98d69d1924d70f7012323fd02f04fbf) Update render.rs
- [`1cefb182e2bd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1cefb182e2bd483a52ded1cdac300b9871df0f6f) test
- [`b4ca5d70f955`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b4ca5d70f9557220878a963c8e22cb8f85f9d199) Update render.rs
- [`182351521da4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/182351521da438b839ead6a07ca695375a0cf8c7) Update render.rs
- [`1d4d9238cb2e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1d4d9238cb2e989c40d1188efead5b4905632509) test：audio
- [`f00e965f39c0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f00e965f39c0dbe90af1d634c0d67096c87bc4fe) Update render.rs
- [`052e529d4ff1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/052e529d4ff1f4d49e8c942f2f01bd7363fdcd1f) Update render.rs
- [`d36714f194ac`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d36714f194acd729b0bc4542196761b1fca0f6bf) Update render.rs
- [`ed20cd3cefcc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ed20cd3cefccf29156e0804324220a1e1d31f622) Update render.rs
- [`f2abcbdda306`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f2abcbdda3068ffef3db45d022da2f31c86f073b) Update render.rs
- [`89ca7755fa7e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/89ca7755fa7eff0455cda60cca1ca1552af4d9b6) Update render.rs
- [`1a8f18accf5e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1a8f18accf5ee7ec88b1e08ee60f89b72d0a3dfb) Update render.rs
- [`f5ca571d1adc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f5ca571d1adc7018b612d8962928190dcad6ad26) Update render.rs
- [`ec592742336f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ec592742336f149d44cbaa27d4b78d0be135fb40) Update render.rs
- [`b135e39d2605`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b135e39d26055188e6f1ef7eb4d4bb9633c16c0b) Update render.rs
- [`fa4612ebd832`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fa4612ebd8322e7a535373f160306563ac33176d) Update render.rs
- [`44678d40d47a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/44678d40d47a94922be655cbe29be2bba3c3ecf3) Update Cargo.toml
- [`82665f85b562`](https://github.com/CMDBookDevelope/Phi-TKC/commit/82665f85b562374c1a85e6dd020e82d161fd0c71) Update render.rs
- [`a1fb9b9e179f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a1fb9b9e179f7a709afaa4fe5466905b70ddf4e7) Update render.rs
- [`b2db1a539a1a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b2db1a539a1adbbf59053316ab6c14a8353a7683) .
- [`4993c8489f97`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4993c8489f97288b2e0bed34008bb8ca971aff2c) Update render.rs
- [`1b205366fb30`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1b205366fb30641ba14988cc3c12c4001c6a7905) Update render.rs
- [`1b3d95d04175`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1b3d95d041752096e5e56032789f01a088e34e75) fix：build error
- [`a03946c8e23c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a03946c8e23c04f14879001cd483656a08627e96) Fix Test：many
- [`00278d14f90c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/00278d14f90c19af80dc28b3756e245263ce6501) Update Cargo.lock
- [`ad91f8c37b0c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ad91f8c37b0c8899a58f1eb85939e76d1f80ba2d) test
- [`318e6d9e2301`](https://github.com/CMDBookDevelope/Phi-TKC/commit/318e6d9e2301b26df91a5395d52095852401da7c) test
- [`cfde9ff27d45`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cfde9ff27d451b771eae44fbd3d7a8a68abf552a) Fix：Timeline sync error
- [`bca44cdd998a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/bca44cdd998a9058c07c1d141905a2b437d9aab2) Update Cargo.lock
- [`caee4b7c911f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/caee4b7c911f86f12edfdadbd2861a3d981680ec) Update Cargo.lock
- [`4291835c9e46`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4291835c9e466aeb3b5f18452b870d07a32288f1) Update preview.rs
- [`fe4b8f16fa85`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fe4b8f16fa8531bf78db8a295ef544cdfdab6136) Modify: Loading &amp;config
- [`96c038350693`](https://github.com/CMDBookDevelope/Phi-TKC/commit/96c038350693397b48097ea57441096bb4eae4ce) Update Cargo.lock
- [`66bf6dd5b726`](https://github.com/CMDBookDevelope/Phi-TKC/commit/66bf6dd5b7267b520785375babe4ed7d197c313c) Update Cargo.lock
- [`57d89caeca79`](https://github.com/CMDBookDevelope/Phi-TKC/commit/57d89caeca79b127000aa3cb83a77bd0863b7482) Update Cargo.lock
- [`992e4751b9dd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/992e4751b9dd16678ae870ce521a5891389ef929) Update Cargo.lock
- [`59c57a04efdd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/59c57a04efdd2352a7297db01f95686c71f6b46c) Update Cargo.lock
- [`28736a640813`](https://github.com/CMDBookDevelope/Phi-TKC/commit/28736a640813aaea70aafde3fc804f8c66136bc1) Update Cargo.lock
- [`7908bafcc34c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7908bafcc34cbdee4b6e8c5e451a40aa34caf90a) Update Cargo.lock
- [`8f3c589d067e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8f3c589d067eb0c8b284fb785c25caf980d9c3e1) Update Cargo.lock
- [`4e64b6714059`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4e64b67140593ad69abc59d40f8d52e785df3a0c) Update Cargo.lock
- [`95394068a560`](https://github.com/CMDBookDevelope/Phi-TKC/commit/95394068a5607d84ff27ebf666c1b0e4a1d687c1) Update Cargo.lock
- [`9e4533369196`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9e45333691969537b0bafbe751382be8958953e2) Update Cargo.lock
- [`209b3b74e3e6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/209b3b74e3e668bbb61754ae02e06b6a4d309943) Update Cargo.lock
- [`be0bd304f8e5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/be0bd304f8e58998937b04e6811b9d23a9f60437) Update Cargo.lock
- [`0ba1760c383c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0ba1760c383c7c714d5e861c56ca084b6791ff2b) Update Cargo.lock
- [`8f7ee8277722`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8f7ee8277722b596df5c160fdaf956f58c7a5969) Update Cargo.lock
- [`10e8919d146c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/10e8919d146ce16725173f0cdf89ba7fb6ab738e) Update Cargo.lock
- [`374d9d5ed75e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/374d9d5ed75ed2524d7e406b4ac60e2756005181) Update Cargo.lock
- [`b04ee560ab28`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b04ee560ab28d03045c25a52df68591f40640a8c) Update Cargo.lock
- [`3e01d0b459f4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3e01d0b459f477c7922a6987a4131e64c52a4749) Update Cargo.lock
- [`6ca259aeacc5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6ca259aeacc5ea24f86c1c79a33c19ca3fa90ea9) Update Cargo.lock
- [`98135bafcd19`](https://github.com/CMDBookDevelope/Phi-TKC/commit/98135bafcd19abda753311505fc6eaa7a93705a5) Update Cargo.lock
- [`a26b20c6e059`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a26b20c6e059d9e381cb9787c9e27ab7ce93cf96) Update Cargo.lock
- [`1d4608f11549`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1d4608f1154999e7b0f6fe6b99be40a163db9c70) Update Cargo.lock
- [`291847701ec1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/291847701ec1343217c5a8d5969fa57cb60b412d) Update Cargo.lock
- [`4d0ce72309ad`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4d0ce72309ad06f502908f52d5e4025721a9ad8f) Update Cargo.lock
- [`93a3e389368f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/93a3e389368f2dd64ac0fe0d2de92cf7e28f3257) Update Cargo.lock
- [`430792595dcf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/430792595dcfaa2ee4f3c1639dc067c94c2cba14) Update Cargo.lock
- [`471e758f8aee`](https://github.com/CMDBookDevelope/Phi-TKC/commit/471e758f8aee04192be8dfaa682b3637c9a3fa78) Modify: tar.gz
- [`c6f5f9614920`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c6f5f9614920f2a71609921db092eb0a6852c3c1) Update TasksView.vue
- [`3a6037e79093`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3a6037e7909365e550a544a570cc3fe9804a04dd) Modify：Audio processing
- [`c285fe99eee4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c285fe99eee4ba6e6a43095df75b440dcb7762cc) Modify：Support for new versions of RPE
- [`c97e2292a123`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c97e2292a12360622402bcbbd0411da23839c793) Update Cargo.lock
- [`0dd2d1a19446`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0dd2d1a194463240f107fb29155f4779228f29e8) Add files via upload
- [`fc2f21c81c86`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fc2f21c81c861f1a6fa1c97983d7465e9b7fefcb) README.md
- [`0ea10e64c181`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0ea10e64c181b077592351628deb673f5d600d3f) 优化音频处理
- [`e0de45e02bb3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e0de45e02bb34c6a44e2153eaf00eeb10e1b10e9) momo sfx
- [`143865f08033`](https://github.com/CMDBookDevelope/Phi-TKC/commit/143865f080335881d763b1818da11dc8e45f9784) Fixed some issues
- [`711a5b40a751`](https://github.com/CMDBookDevelope/Phi-TKC/commit/711a5b40a7513b1674a64803b2619b641d1a618d) Update render.rs
- [`06aae892a6db`](https://github.com/CMDBookDevelope/Phi-TKC/commit/06aae892a6dbe0b41815fafd1b90201361da620d) Update render.rs
- [`3d4668aff235`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3d4668aff235b910cbdb09f0cf590b9139223f80) Update Cargo.lock
- [`41c7a9ca226c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/41c7a9ca226cb08ca90ef6329c013c25caa16de2) Update Cargo.lock
- [`714611af1a24`](https://github.com/CMDBookDevelope/Phi-TKC/commit/714611af1a240563eb194400bd95f7356e522f8b) Update Cargo.lock
- [`31b26bd8a75a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/31b26bd8a75a3fba81b0d0873df9d83bcac4f9e8) Update Cargo.lock
- [`66302fd062bc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/66302fd062bc5602761058fae8561e8f3ecd7c56) Update Cargo.lock
- [`743546038361`](https://github.com/CMDBookDevelope/Phi-TKC/commit/743546038361fb669c442ef63dadaa45e11386be) Update Cargo.lock
- [`37309ee4c19f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/37309ee4c19fabbb3e8cf922719beb5641f4ea85) Update Cargo.lock
- [`14ba9019fc24`](https://github.com/CMDBookDevelope/Phi-TKC/commit/14ba9019fc24a0c7b91966919c415dc7b75191f3) Update Cargo.lock
- [`c5cc94013348`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c5cc94013348201f2ff75d81f9e8ea48a8475787) test
- [`5a974b515190`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5a974b515190ce836cefd9866fc067a26e0b5399) Add qsv
- [`6a7782dfe3ca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6a7782dfe3caeebc6b868cbe1d1a1da3bf8d06c6) Update render.rs
- [`5e570729f92c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5e570729f92c2ca458dc4c5e09f13583c5c4f9f9) Update Cargo.lock
- [`93d6fc517fec`](https://github.com/CMDBookDevelope/Phi-TKC/commit/93d6fc517fec22d8f8560479b4e486d90387783d) Update Cargo.lock
- [`ce18540bfaa3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ce18540bfaa3dfc70aa28f2756f7a1587bf6ec5c) Update task.rs
- [`5ad42b25ef6e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5ad42b25ef6eb566b6532a1047ba3e2357f89696) Update Cargo.lock
- [`87c9cc94932e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/87c9cc94932ee8d673e9e88da195c56988c3a58f) Update Cargo.lock
- [`9083ad9889ac`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9083ad9889ac42bb7cbc1d7ead44473ff5226db9) Update Cargo.lock
- [`75be3536d186`](https://github.com/CMDBookDevelope/Phi-TKC/commit/75be3536d1864ca240744705afa0dfdf9ce4e820) Update Cargo.lock
- [`2a600c012a7e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2a600c012a7ea54ee735d1f9789809cc966b26b8) Update Cargo.lock
- [`20be1a1dadb1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/20be1a1dadb1b6cb71094069c631f31003d0ca39) Update Cargo.lock
- [`ed9eb25a0c6a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ed9eb25a0c6af7d133e68616da286b6e315722ba) Update TasksView.vue
- [`80235983c092`](https://github.com/CMDBookDevelope/Phi-TKC/commit/80235983c092108723cbe62caa65d6c1583512fe) 6 channel output
- [`21f0626387d9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/21f0626387d97355925022ff620f6c32a37ed373) Update ConfigView.vue
- [`cc8caa2bae68`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cc8caa2bae6876e04777b7454f688f1a72e62f3e) Update App.vue
- [`789fea10e3dc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/789fea10e3dcbd235c95aa253ac1c8172065caec) Update Cargo.lock
- [`3996c0168ac9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3996c0168ac961afcd6204aa2202425184e1163e) Update Cargo.toml
- [`632c872dc118`](https://github.com/CMDBookDevelope/Phi-TKC/commit/632c872dc118e133efbc5b19c808ec0dcd8de47d) Update tauri.conf.json
- [`d26445b257d6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d26445b257d615946f8343b3ac0fcc60e2a86ef0) Update App.vue
- [`7e1eb5d1e821`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7e1eb5d1e821ba4934c7a52f9ddccdd025561c40) Update tauri.conf.json
- [`1d7ea06f8143`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1d7ea06f81431e106dc169421c33d508dafd5858) Update Cargo.toml
- [`f930d2a63312`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f930d2a63312111fcfc6b9b600035c02639c9566) Update Cargo.lock
- [`561a82a389f8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/561a82a389f85f90885f8612a4a87887f31e3ffe) Update Cargo.toml
- [`007ec786413b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/007ec786413bbf6718780a955b281a9e2978b5e7) Update Cargo.lock
- [`f8adf14e3a55`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f8adf14e3a55a5bcf7022450f4cdc6754abc05df) Update Cargo.lock
- [`69d03eadf39c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/69d03eadf39c29dfdfdf07527ef1878edd79f7f5) Update Cargo.lock
- [`1f97ab514a5d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1f97ab514a5d55df6f9209cec926068f1ed26402) Update Cargo.lock
- [`cef5aa60f34e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cef5aa60f34e2dd5817979fc301ef882dde7fd50) Update Cargo.lock
- [`48f1d6863952`](https://github.com/CMDBookDevelope/Phi-TKC/commit/48f1d686395215c757bf562722ea7688c71afd59) Update Cargo.lock
- [`32e9e139cb49`](https://github.com/CMDBookDevelope/Phi-TKC/commit/32e9e139cb4975324066fa64fd35a5569734f45a) Update Cargo.lock
- [`21d8049f7901`](https://github.com/CMDBookDevelope/Phi-TKC/commit/21d8049f79016344437fc09f003731cde95edfb8) test
- [`1c14c45a2f54`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1c14c45a2f54c8360c2868913d05bfad5062f143) Update Cargo.lock
- [`289d983023c2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/289d983023c2e9dec88ae7680012a9ff92d1cc08) Update Cargo.lock
- [`a819fc41d871`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a819fc41d871ee2a74c69e5e9290dda10739fea5) Update Cargo.lock
- [`48fa62d26352`](https://github.com/CMDBookDevelope/Phi-TKC/commit/48fa62d26352369e338bea29eef995c412d1360f) Update Cargo.lock
- [`632b554c2f38`](https://github.com/CMDBookDevelope/Phi-TKC/commit/632b554c2f38674e9f3c82ae2ef7851e30865968) Update Cargo.lock
- [`58cd0d7731d8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/58cd0d7731d81a9793a27c69c998a3229792df54) Update Cargo.lock
- [`63d8162fd4d0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/63d8162fd4d0fd65984a21fc38dca9f5e030eecf) }
- [`7c04d67e3f9e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7c04d67e3f9e05f935b2061d8b2f2a822329f574) Update model.ts
- [`36a7f685d458`](https://github.com/CMDBookDevelope/Phi-TKC/commit/36a7f685d4581452a128d3c1a7880bac62b46bb4) optimization music&amp;sfx performance&amp;Fix
- [`1bff8864d77e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1bff8864d77e914cba9c70ea420832f81a777413) optimization music&amp;sfx performance
- [`be18d2a98893`](https://github.com/CMDBookDevelope/Phi-TKC/commit/be18d2a98893fd15d099685383ee6ab15039949f) Update Cargo.lock
- [`5c2ff5060389`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5c2ff50603894b8ee1b538f7a5174f336b3fec34) Update Cargo.lock
- [`5c9e16a5cfd6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5c9e16a5cfd663f769a4b8dd7da8c58e32d41df2) Update Cargo.lock
- [`58029f89ef2d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/58029f89ef2d56a3df7f20c88349545bcfc1b6cf) Update Cargo.toml
- [`83c0960ed523`](https://github.com/CMDBookDevelope/Phi-TKC/commit/83c0960ed5235858ea113aeb305b68e8c0e69563) Update Cargo.toml
- [`45db0408c540`](https://github.com/CMDBookDevelope/Phi-TKC/commit/45db0408c540b084377b90314eab639ef07760e9) Update Cargo.lock
- [`973986754347`](https://github.com/CMDBookDevelope/Phi-TKC/commit/973986754347cb1b405357850775fe7ed36e641d) Update Cargo.toml
- [`fcd9e1040e86`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fcd9e1040e86462db5d5ca571c8be8ecfe86f8f9) Update Cargo.lock
- [`550670bbf313`](https://github.com/CMDBookDevelope/Phi-TKC/commit/550670bbf313df99ba663fba16e8a58b5d8e256b) Update Cargo.lock
- [`763e33f2af8c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/763e33f2af8c1dd21fdc63b1206213647923005a) Update Cargo.lock
- [`e8c80d6bf3de`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e8c80d6bf3deca234263c46681b2ff6c750e8de8) Update Cargo.lock
- [`c0a6767ed894`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c0a6767ed89457bd8092e34ed0664702a79809bb) Update Cargo.lock
- [`2cc0112e08ae`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2cc0112e08aeb1caee6205470db690df25fee74d) Update Cargo.lock
- [`ea7ba6f13ab4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ea7ba6f13ab4d9f3f95c768d9cfada6f27d6cc9f) Update Cargo.lock
- [`12f99893745d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/12f99893745d99323dec96f1955e633d68bf61d4) Update Cargo.lock
- [`047886e6b82e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/047886e6b82e9cd3dd0c63d6e6c9cdec27291579) Update Cargo.lock
- [`86285e8f88d4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/86285e8f88d45596695b8838ffabcd51f7d412f4) Update Cargo.lock
- [`8166a90b9c93`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8166a90b9c936b7144785ddb0a144a8764b7d910) Update Cargo.lock
- [`0993186752c7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0993186752c7e4fa99339fc031e608e88773ff12) Update Cargo.lock
- [`1f2b91a6255a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1f2b91a6255a782db4a1ee92d9b1e93a9946f989) Update Cargo.lock
- [`e223afa9c775`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e223afa9c775772f81e12a85f167aad9ec01b823) Update Cargo.lock
- [`d890ec09070c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d890ec09070cf0a2c09c81aac5973109227563ee) Update Cargo.lock
- [`4438a87bb288`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4438a87bb288a3179ec2987470e7b28372f11047) Update Cargo.lock
- [`a61b90b0455b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a61b90b0455b1caaca4a006fcf2d33d2d156472d) Update Cargo.lock
- [`20ab2d605498`](https://github.com/CMDBookDevelope/Phi-TKC/commit/20ab2d6054986c3411cf8d0f1b6df432798540a8) Update Cargo.lock
- [`0ba6cab94eea`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0ba6cab94eea509a62767183e9e88d8ce7291f9e) Update Cargo.lock
- [`61626b14ad9b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/61626b14ad9bdb1d94f802ca331eedcf7352e467) Update Cargo.lock
- [`4f41fb6d866c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4f41fb6d866c818a37d6ff54b863431fe81ce08b) Update Cargo.lock
- [`182c77ac7f28`](https://github.com/CMDBookDevelope/Phi-TKC/commit/182c77ac7f28157b48f800daf3d83cdee5a4eec3) Create LICENSE
- [`fce76945e2e8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fce76945e2e8f642998886168bb5029e6abeaeea) Update theme.ts
- [`7105e7ca0ad4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7105e7ca0ad417be7479742c4d9a9a5db03bcb9e) Update tsconfig.node.json
- [`f859af7e78ce`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f859af7e78ce89ae7749b4a5774595a7470094a8) Update tsconfig.app.json
- [`8f43eb8fa3ce`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8f43eb8fa3ceaf612ee6e88ca74799e5ae9b2a14) Update tsconfig.app.json
- [`28e2947485da`](https://github.com/CMDBookDevelope/Phi-TKC/commit/28e2947485da8921bf3ad7dcecb972bd878252f0) Update tsconfig.node.json
- [`201af2480b8b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/201af2480b8b067902d88792b9350deed63843de) Update theme.ts
- [`c4f39851f519`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c4f39851f519f0de71f4ff90761daac8b5fd7213) Update theme.ts
- [`de2ea349004c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/de2ea349004ca3f32ef065e69a77df4e31d28ef1) window.matchMedia
- [`72417e5bc973`](https://github.com/CMDBookDevelope/Phi-TKC/commit/72417e5bc973e8cbf5b32666d14d5d825395c073) v-toolbar
- [`5b0e5ff6a158`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5b0e5ff6a158bae2bd5a1a8d944b5d3bd93c10f6) 0.1.5
- [`a00639d6d91d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a00639d6d91df6737226f3cee5156282f93f0c39) Update Cargo.toml
- [`7fc5c42b9cbf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7fc5c42b9cbf929e0476b7c8659e8182d89bd89a) Update render.rs
- [`33b08c29ea4e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/33b08c29ea4edc1f129e981a705f0b8c209db305) Update Cargo.lock
- [`db5e185a7915`](https://github.com/CMDBookDevelope/Phi-TKC/commit/db5e185a7915121210ddc4a2f7df17ac910542fc) Update Cargo.lock
- [`2c77a9880f0f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2c77a9880f0faf78e2bdb4189f7cf35f61b0b1b0) Update Cargo.lock
- [`7191e7f07884`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7191e7f07884fb1085bd27c3121e6ac119e7a0e3) Update render.rs
- [`5762f201746e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5762f201746e6fb3419e0586f15e11f0f8ddf75b) Update Cargo.lock
- [`0139de372e1d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0139de372e1d437b308be3b66afd75642d44f12f) Update render.rs
- [`951f1b97891d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/951f1b97891d100d2691cbbbc690ed14859b35d7) Update tauri.yaml
- [`b8ac16decfab`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b8ac16decfaba95dd44dff8e69a6384e2a8e034e) Update tauri.yaml
- [`784c43676068`](https://github.com/CMDBookDevelope/Phi-TKC/commit/784c43676068fe5d0f1d997c934cf49f0c79d833) Update tauri.yaml
- [`4d9135a60538`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4d9135a605383e6b16f8dd077d27e24483fffc3a) Update Cargo.lock
- [`704977bc5262`](https://github.com/CMDBookDevelope/Phi-TKC/commit/704977bc5262c3f97eb47aecb9ca253d32a7a382) Update tauri.yaml
- [`3ac8e16fd033`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3ac8e16fd033098b1d3db193168518c98d8d7d02) Update tauri.yaml
- [`9ce823334c59`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9ce823334c5979b2049d8ec13a4231845763b1e0) Update Cargo.lock
- [`3a3169ecf9cd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3a3169ecf9cd7e431c6c2648037df31f325dedb5) Update ConfigView.vue
- [`a4876911760b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a4876911760bd22f850e834373e94593334a1f6e) Update ConfigView.vue
- [`4553dc62995b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4553dc62995bfac07f63bd8d294655253c8745f0) Update ConfigView.vue
- [`fafbf08d7866`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fafbf08d7866d0cdfa18c30b547f51ec7af8271c) Update Cargo.lock
- [`fa01e3f25db1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fa01e3f25db175823e9206444a04d852b9dfbdc3) Update ConfigView.vue
- [`5f0e63ae0612`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5f0e63ae0612a123090021e87c45f636dfb34034) Add flid\_x
- [`fb319f9e6a12`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fb319f9e6a12cd48dbbe775505e91097206569ff) Add flid\_x
- [`762791590253`](https://github.com/CMDBookDevelope/Phi-TKC/commit/762791590253e1e332fc7b0e98d03ed1540de6f7) Add flid\_x
- [`980c245a3c02`](https://github.com/CMDBookDevelope/Phi-TKC/commit/980c245a3c02aaab3aa5eadad9ee880fb626ea20) Update render.rs
- [`28fd9c253a67`](https://github.com/CMDBookDevelope/Phi-TKC/commit/28fd9c253a67782da3448d6af9567b7cb17702e3) Update render.rs
- [`dc3a653f8716`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dc3a653f871685cf27fa5e665bb38d32801780b9) Update Cargo.lock
- [`908f8ea6cd69`](https://github.com/CMDBookDevelope/Phi-TKC/commit/908f8ea6cd69fc3a0209813bcf4909affc483f6c) Update model.ts
- [`0a1984e3b7e9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0a1984e3b7e9aecb9ce791f559c2c9e0fa69d9cc) Update ConfigView.vue
- [`e9019ea152c2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e9019ea152c27327f588e4f570fad2259a25ce6a) Update render.rs
- [`a6e540216633`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a6e54021663304d6485d608875c35c804dd46314) Update preview.rs
- [`7fa83ddf4e72`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7fa83ddf4e728ade220380149e06adf0805e19c2) Update preview.rs
- [`12b5b310ea2b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/12b5b310ea2bf551fdb4bb82490fc3e74a45d33c) Update render.rs
- [`1995b403e0dd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1995b403e0dda183405175d6f027428c02afb707) Update preview.rs
- [`56978bd799ca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/56978bd799ca92dc5431ff9ca1b3c4c9e1ab825c) Update preview.rs
- [`efafd4173a4d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/efafd4173a4df377cd6e6c1e99be7a1a778b5f29) Update render.rs
- [`461f9b54641f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/461f9b54641fb5c9c235b8434e326009fbe401bc) Update ConfigView.vue
- [`3513ba14a873`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3513ba14a8735b73ffa9901cfc399377883cc7b2) Update render.rs
- [`a47144034f9c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a47144034f9cbdef2b17ac3c50643eff925444fc) Update render.rs
- [`71f02f5822c3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/71f02f5822c3d2a74530ccbcba0298ceafac9fb4) Update preview.rs
- [`7a0736c74376`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7a0736c74376d44178b7bfcbe5b1b1c0d800aac5) Update render.rs
- [`7527160d380b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7527160d380b2c2a833af00f7c95b534159696b7) Update Cargo.lock
- [`3f816457d72b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3f816457d72bf028fb6fd01d31d229d7d56aeb8a) Update ConfigView.vue
- [`62c5eea27225`](https://github.com/CMDBookDevelope/Phi-TKC/commit/62c5eea27225d19f2e301496ebc555e4ca0fcd82) ?????
- [`1e2226f35674`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1e2226f3567423d52b6b349fd09f19afb6fa03bf) Update model.ts
- [`996e83c70e29`](https://github.com/CMDBookDevelope/Phi-TKC/commit/996e83c70e29365dc63315fbfe02867b964d101b) Update Cargo.lock
- [`6b80e7604f83`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6b80e7604f83c8ddc4ebc77153acbc74e4bc4c24) Fix Bug
- [`d156a27fb95e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d156a27fb95e2260fae2faec6b5d17432e316be7) Fix Loading Time
- [`f80f663b66a8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f80f663b66a8623b71127f6fd17a08ff35a2b543) ?\!
- [`12f06dfaf901`](https://github.com/CMDBookDevelope/Phi-TKC/commit/12f06dfaf901b832060795aad169641aace30873) Add COMBO\_name
- [`4d08cb7c11ff`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4d08cb7c11ff6610bf3356e5d450a2feba01c363) Update render.rs
- [`415b10d7543b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/415b10d7543b80fe1cd6a79b217fb1e01647e06d) Update ConfigView.vue
- [`6e94c5f34729`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6e94c5f347297c5e430e3e0d24dd8967c8eeac78) Update Cargo.lock
- [`164cc447832d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/164cc447832dc32367fe6a343cf7b57742f05911) Update Cargo.lock
- [`f21b79fc058d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f21b79fc058d2ecb05f60e785c83b7220238922a) Update Cargo.lock
- [`0c0d5b6d70a6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0c0d5b6d70a6a2f0e91134a1696b0e295fcf97bd) Update Cargo.lock
- [`e17036df9324`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e17036df93248d044faa905c841a3adfcc817265) Update Cargo.lock
- [`ab8d66c9c682`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ab8d66c9c6825a5ad59be9083966f9892e98ebd2) Update Cargo.lock
- [`fd00f94a94ff`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fd00f94a94ffc5dfa54e353d88c6243eed402801) Update Cargo.lock
- [`60f8a6f3a50d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/60f8a6f3a50d0216bd8c6bd5fb00fda5b5b154b5) Update Cargo.lock
- [`b0a3946d19a8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b0a3946d19a8e4860e5eb12b31745221fd9dd815) Update render.rs
- [`183449eb87b2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/183449eb87b2996b3abd305713e1d3e4e898b1a9) Update Cargo.lock
- [`6d6808d65568`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6d6808d655684cf79cda585a61876674d8faee66) Update Cargo.lock
- [`fa814f27766d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fa814f27766d28fcbed6b832f2c7c891538a7ae5) Update Cargo.toml
- [`03352af8559d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/03352af8559d1b0222b3d2272b755c25af08a53f) Update ConfigView.vue
- [`05b9830d9fa5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/05b9830d9fa529eaf0eb5831808e6431d727496d) Update render.rs
- [`3ef7645e428b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3ef7645e428b20a917d0e3626efb887464a95b60) Update render.rs
- [`b3359484ef04`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b3359484ef048eb53844f9685eb4c5859f11f867) Update ConfigView.vue
- [`652531c3ead6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/652531c3ead6506bfafe3578b71b69df00bf291a) Update render.rs
- [`013919908032`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0139199080324f106125304bd2aecda880657425) 11
- [`c3000badef2b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c3000badef2b889fea7c589535e143cec732baf0) Update README.md
- [`f218962073da`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f218962073da02e1cd030687cabffd79239a88b2) test prpr
- [`f116832a0ff2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f116832a0ff2c53f203b77acf8878ff4af5f0d53) Update common.ts
- [`c3f65fe055eb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c3f65fe055eba715b2bdcd9c20a5a63dc9824250) Update RenderView.vue
- [`b8cfc1f825b2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b8cfc1f825b270bac565f8905d7fa7655173347a) TK
- [`6a2883a49b93`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6a2883a49b939337b99a3237e1fc0582a7cc426f) Update AboutView.vue
- [`5c49e600666a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5c49e600666a17dc057869340bd5715e693d5874) Update index.html
- [`4dcb414a20b2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4dcb414a20b2a6f2404f5ff986867486e1577e62) Update main.rs
- [`cbbf232e48dd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cbbf232e48ddb6dabc423509ad01e5adf8a9cccc) emmm
- [`605825dffb7b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/605825dffb7b7771679d907c56c9dffe0d31ac74) Update AboutView.vue
- [`47536be9ca11`](https://github.com/CMDBookDevelope/Phi-TKC/commit/47536be9ca1150a8ffde1c301b73dffa78c65e42) Update ConfigView.vue
- [`c21166f6f443`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c21166f6f443337d826b531d81d5900d160f505a) Update ConfigView.vue
- [`49f0be1ceb7e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/49f0be1ceb7e4feac6cdca9a909eca8e685fa80c) Update RenderView.vue
- [`00268a462005`](https://github.com/CMDBookDevelope/Phi-TKC/commit/00268a462005fe3cc14c2cb0f63e93c5e18c28c2) ?
- [`90fd3a0062d4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/90fd3a0062d4cbf45e5f4d6044ef4477688d06f7) step 128
- [`b47e11a1fb69`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b47e11a1fb6906c4fd9b7f7084c1220d21130869) Update render.rs
- [`f1b84292bc26`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f1b84292bc266e477e22e86694f3242ca028145f) 🤯
- [`0dc6de345779`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0dc6de34577992c7bb61cc15791ad67769854a0e) Update render.rs
- [`7d582250690e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7d582250690e16585da88d85d36eeecacc672ed8) Update ConfigView.vue
- [`373c345a0e22`](https://github.com/CMDBookDevelope/Phi-TKC/commit/373c345a0e22caf02664f947d7f43cc4f449d482) Update model.ts
- [`61cc85146c54`](https://github.com/CMDBookDevelope/Phi-TKC/commit/61cc85146c54cabdbcfc7c4b6869e7de22f34595) Update ConfigView.vue
- [`e256fb639969`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e256fb6399692dbfc3e7f8c8f32e8d6a01fadd6f) Add buffer\_size
- [`5328c78e955f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5328c78e955fcc41d422e221b0c0be994ea94f21) up
- [`90ae617514c5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/90ae617514c5ba0adc92d29f12a8b404ab9d4491) 更新 pnpm-lock.yaml
- [`cf85700b22c4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cf85700b22c4ca50cd2e6655edb70eebc7db3523) 更新 package.json
- [`52383f011197`](https://github.com/CMDBookDevelope/Phi-TKC/commit/52383f011197fa6762ac4e7f3f0eede793e33a78) 更新 Cargo.toml
- [`beb1a9db3b8c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/beb1a9db3b8c9f57c28b6e5da64aaecb6e437b9f) 更新 tauri.conf.json
- [`7f636fb63be4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7f636fb63be405166b308d1c64bc3daeeb2f5016) 更新 tauri.conf.json
- [`04afa7fa6297`](https://github.com/CMDBookDevelope/Phi-TKC/commit/04afa7fa62973a0332621672852b83c4189729be) 更新 tauri.conf.json
- [`926ece099528`](https://github.com/CMDBookDevelope/Phi-TKC/commit/926ece099528f97589e6a1d45d1f06251e15bec5) 🤔
- [`105472250f0c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/105472250f0c4e5368b1969290b053d2715bf463) Phigros-TK
- [`e06e21dbd3f7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e06e21dbd3f7d1d47a3e5bea5699cf54188f1f15) Phigros-TK
- [`087556bfe404`](https://github.com/CMDBookDevelope/Phi-TKC/commit/087556bfe4041ee0602c740823803d717fbae69b) 更新 tauri.yaml
- [`b8640f042982`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b8640f0429825b9ddc2ebd8460dc7f445caa8f95) 更新 package.json
- [`79c73e6e1f91`](https://github.com/CMDBookDevelope/Phi-TKC/commit/79c73e6e1f914df29d0e74f3affd6be80ea3a428) Phigros-TK
- [`3108232bfc0c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3108232bfc0ce61abef0cab38b4f0ae35dd08c8b) Phigros Tk
- [`aa8331620e0a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/aa8331620e0abf608f8361c14524f6c615ab0d10) TK
- [`0e535b0737c0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0e535b0737c0f4c33ab056318429cfc38f5efe4a) Gear back.
- [`48d7364cef4d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/48d7364cef4de61f360758b08b43c213da0962d4) 🤔
- [`2bf58ed4eca1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2bf58ed4eca166486120d8d90687253a601246ed) Better compatibility or update
- [`834f5a28f45d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/834f5a28f45d932413b0d8858593038cf5b7e9a3) 更新 Cargo.lock
- [`e7610d794966`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e7610d7949668a4112f71765aaf7d22a2e59b01f) Add...
- [`c06feab33a62`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c06feab33a62b5e2f04a632f0b2acbb007ded210) 更新 RenderView.vue
- [`39b2c61faee6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/39b2c61faee681d764cb9e6b0275e3c4dc85b11a) 更新 RenderView.vue
- [`0ae7e400cfee`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0ae7e400cfee39de920a822747f300767e3706f5) 更新 RenderView.vue
- [`d5eb6d31e03c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d5eb6d31e03c93e8996c72da3b01bcfa8a7e2785) 更新 RenderView.vue
- [`d74b59c63dd8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d74b59c63dd8ed4bea096e3d33ad0b3e6ca5345c) 更新 RenderView.vue
- [`78c44735be41`](https://github.com/CMDBookDevelope/Phi-TKC/commit/78c44735be419baaba99e74057e3d3828d625619) 更新 ConfigView.vue
- [`e8bc556f4911`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e8bc556f4911d0554c0e1733a40cb386695b4034) 更新 RenderView.vue
- [`497ca1279e1e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/497ca1279e1eedb62e89eb912ffc14b34eee205a) test
- [`b2c257c49ddd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b2c257c49dddffd27793e6351e8f3076ec349cd6) 更新 main.rs
- [`48c9d42a60b4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/48c9d42a60b4b75b1f9c53ced69b7b8ec8a35643) 更新 main.rs
- [`ea23ae126da0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ea23ae126da0ab26e6806e6b50f98c77cc35bb35) 更新 main.rs
- [`2ec073487cf2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2ec073487cf21b8c68a4d5bfe3e0644f6d7c6b04) 更新 render.rs
- [`0a1cc73cc2dc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0a1cc73cc2dcd52a0575da8e1a070b73c0e69272) 更新 main.rs
- [`a816732c1b8a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a816732c1b8a9dd7438a37d23af264167142f1e6) test
- [`11cce3c5e0e3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/11cce3c5e0e3defe6c09f1c1597246eddf6dba9a) 更新 main.rs
- [`160655f1047e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/160655f1047e479a768fec88706d6d601ea17ffd) Update main.rs
- [`f69f0b74a234`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f69f0b74a23479793ea9b60db66050ac05fd829c) 更新 main.rs
- [`1c212601b091`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1c212601b091b3168c8e47d182b0080e85fb169c) 更新 main.rs
- [`d502f57268ea`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d502f57268ea26b067b2f7bb0abdc156ee0d8028) 更新 main.rs
- [`497e8836f81c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/497e8836f81cca5543888e6af09fe4fdb9fd2a32) 更新 main.rs
- [`e87f168d1d41`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e87f168d1d411d08cd9c9e81b4245d988abc85c0) 更新 main.rs
- [`f90097207890`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f90097207890e940d96b7242358c905602f3afa1) 更新 main.rs
- [`f3a18991f303`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f3a18991f30343043d5a505a334aee1be6d44656) 更新 task.rs
- [`cd82852d5449`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cd82852d5449c7e3bae21f5154dbb086fcfefc35) 更新 main.rs
- [`6489eea07633`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6489eea07633a55f8e4b1305266223c4cb86cebf) 更新 main.rs
- [`a3b4f3d10dfc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a3b4f3d10dfc94647e737e8918583e33beddb282) 更新 main.rs
- [`ca06ad04db4d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ca06ad04db4dc711055670b47bd2fc362c02e038) 更新 main.rs
- [`006a73de3649`](https://github.com/CMDBookDevelope/Phi-TKC/commit/006a73de36496c9c20977f70321cc16b10b99051) 更新 main.rs
- [`a77e83454ef7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a77e83454ef7fb01a3819697edd6f76b121f4e9c) 更新 main.rs
- [`ffd7eb53c87f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ffd7eb53c87fa0a3cae6134d6baf932c5431b9c1) 更新 main.rs
- [`62dec9751def`](https://github.com/CMDBookDevelope/Phi-TKC/commit/62dec9751defc2f240ce1fd0b5ff2157651f094b) 更新 task.rs
- [`9aaa98f17449`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9aaa98f174492dcf1a321a9a0f8c222833e77589) 更新 task.rs
- [`1928f7c7bfca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1928f7c7bfca97ba6104a9c065de633e44329f3f) 更新 task.rs
- [`5356d401536d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5356d401536dfe30da6b423036ff70de9dfab200) .
- [`0b1260bfb956`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0b1260bfb956daffc71d92aea15e9776d9a3eba8) 更新 task.rs
- [`9eaa41cf9730`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9eaa41cf97308e7414c2e4351c2bf9412cb53798) 更新 main.rs
- [`a68bc40deda5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a68bc40deda5d953c540bfd4a36fb7dfdde29f33) Update task.rs
- [`f705705d0df9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f705705d0df994f7a7ff567263787d0f7ad9b553) Update task.rs
- [`73b5ccac8f70`](https://github.com/CMDBookDevelope/Phi-TKC/commit/73b5ccac8f70686c533ed6ebd7a0f722a80b26f8) Update task.rs
- [`513fb35130e7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/513fb35130e72c2b0bb529b2ddb4aa2a8af9ef4e) Update task.rs
- [`7e127ec60f56`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7e127ec60f567d6bcb6475de58a469b7b5384b8b) Update task.rs
- [`e51cd17d3d88`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e51cd17d3d88906b084ebd2c4acb1446702e75b2) Update main.rs
- [`164e83184865`](https://github.com/CMDBookDevelope/Phi-TKC/commit/164e831848652b09676ed40c6cb10c2ef760f846) Update main.rs
- [`72cd50d4f09f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/72cd50d4f09ffa19562f32af4d2f3d1119d03d08) 更新 main.rs
- [`9c92c784c995`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9c92c784c995ed453dade53d4ba408e3e692af8f) 更新 main.rs
- [`22b050f72687`](https://github.com/CMDBookDevelope/Phi-TKC/commit/22b050f72687a11b2b3759ac08cb02bffe3a3f7b) 更新 preview.rs
- [`c03f406857a4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c03f406857a48199e8bb03367b7df377a3883779) 更新 main.rs
- [`8e61e218f1be`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8e61e218f1be9f292e26ee4718747643c0f76a57) 更新 main.rs
- [`ef684c635867`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ef684c635867ff7c50aa797e7f912f3e481a20cc) Text Parallel rendering
- [`2f2cc6b5fc34`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2f2cc6b5fc34adbcf3456ab9445894b74bb3c17c) 更新 main.rs
- [`ec9c0d837063`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ec9c0d837063560f0822234a00656ab707dd18ef) 更新 main.rs
- [`567c5706d72a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/567c5706d72a98e4f6713897c07fc8b0404ac8bc) 更新 main.rs
- [`60a972e07ee8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/60a972e07ee82ea2bb71a7840ac10775c8b74bf4) test
- [`278e25d9bb07`](https://github.com/CMDBookDevelope/Phi-TKC/commit/278e25d9bb07f707ccc82f1ccbd7740a813d940d) test
- [`060f7ef3032b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/060f7ef3032bff54423115e250f1c841ae3f446a) 更新 main.rs
- [`4e3af11d9a37`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4e3af11d9a37729bf8275d1786985e50159f85a4) 更新 main.rs
- [`cf0f4ad2d0ca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cf0f4ad2d0caf64f7c4b4f251de1f229e4e24c54) test
- [`ed6242988519`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ed6242988519eb8fe86b5e3ff9a9caea83d0da03) 更新 main.rs
- [`33832c527add`](https://github.com/CMDBookDevelope/Phi-TKC/commit/33832c527addab1b587fa64385f8aecf0d0bb1be) 更新 main.rs
- [`6a2d365076b6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6a2d365076b60f95a91963ad438556449a34877f) 更新 main.rs
- [`406a2c27080d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/406a2c27080d8a207c141c6035ec659a9528a15b) 更新 main.rs
- [`f88c1b430733`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f88c1b4307331cf5dc9f48e7f2f043f262c73737) 更新 main.rs
- [`91001ba88a2c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/91001ba88a2c11dd36d424ac4c9a6124f9a31d15) test
- [`a828bdc6e52c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a828bdc6e52caf35df9636b134947aa96e453425) 更新 preview.rs
- [`e90a57a85823`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e90a57a85823bedf96fbb07e858e1772dc1920e2) Update preview.rs
- [`d8f16d971440`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d8f16d971440de7f795ae0c5a625e144734663ca) 更新 preview.rs
- [`9e8abf6c59b3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9e8abf6c59b37529b98c8e3dd17b99cc0ea5abee) 更新 preview.rs
- [`64438997a30f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/64438997a30f062354a17b39ef7c68571c2669dc) 更新 preview.rs
- [`2a6eb6e1c723`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2a6eb6e1c7237a29ef9738e267f48b7e4a63a4e0) 更新 preview.rs
- [`e8794d1fa454`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e8794d1fa4542e06b1f7b11e1b8dd769cebf1f80) 更新 preview.rs
- [`de8be9d24970`](https://github.com/CMDBookDevelope/Phi-TKC/commit/de8be9d24970816c28c379e7c279109edc87d61f) 更新 preview.rs
- [`27e55fc2ad1c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/27e55fc2ad1c4d7173f58da76f32bbfa27bc4866) Update preview.rs
- [`e5728fb09be4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e5728fb09be42b6cfcfaaaa5322870d0b5ebe925) Update preview.rs
- [`cee35295d131`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cee35295d131c415878295643ab6b25f55b15101) Update preview.rs
- [`86b7d798429b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/86b7d798429b54e85c27320802754f067b3732e7) 更新 preview.rs
- [`c3399b01bbb2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c3399b01bbb2703f5479a776e2c574ea7a93f2c5) 更新 preview.rs
- [`f119eb98bb1b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f119eb98bb1b4719848f8941c3b08a919d56a416) 更新 preview.rs
- [`f3693e3543ef`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f3693e3543efe7e4c47cc4dfacd76bc645041d4a) 更新 preview.rs
- [`dafd208ff54f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/dafd208ff54f48074755f23e8a91eac0f58ad9ae) 更新 preview.rs
- [`d9adc3970ba4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d9adc3970ba41a653c1ff5b3b087c1c4d80c2513) 更新 preview.rs
- [`2c83c8e1e176`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2c83c8e1e176ee9a5e135800c1778343b51ad2eb) 更新 render.rs
- [`1bc8f6256f47`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1bc8f6256f47664021d5226f186ad28e60942211) Update preview.rs
- [`0e7bae1dd903`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0e7bae1dd903dc36ae519e23cb758eadce0c432e) Update render.rs
- [`7d7dc1a4e21b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7d7dc1a4e21b54214a9131cdc969394b7c1ff694) Update render.rs
- [`f16fcd32b25c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f16fcd32b25c70eb2c68ebcbf4dbac25a5a905c4) Update preview.rs
- [`e7700ac1b1a4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e7700ac1b1a4290eff53427b5e39960578db5469) test
- [`e0d80c477d31`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e0d80c477d31da16e381dcc1bdbb771d6316ae7e) Update render.rs
- [`501ed64cfaeb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/501ed64cfaeb8590c86e1baebbf6c7307ccf3aec) Update render.rs
- [`845a0a78eeb9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/845a0a78eeb9fce6e0ae7b0318507d6ebd2beb2e) Update render.rs
- [`1a5ebe65555e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1a5ebe65555e789951245eaad65ff55c167b1fa1) Update render.rs
- [`845f2c6a203c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/845f2c6a203c7057fa88bdd9cfe50523ff2a7480) Update preview.rs
- [`fcc6baa6e740`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fcc6baa6e740ecda60ad7c21ae97fa1cfd707959) Update preview.rs
- [`f0086e6fc530`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f0086e6fc5307df59712fbe184ce651c93871efb) Update render.rs
- [`fea3088bde39`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fea3088bde3949323aefea4ce601cd9bfc24bf2f) test
- [`b8b0fcd89a46`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b8b0fcd89a462944cfc36639081177d0cec1b4af) Update preview.rs
- [`ddad9cb88c3a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ddad9cb88c3a10bf2cea8da39015b156402ccf46) Update preview.rs
- [`e6617fe5756e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e6617fe5756e84fce369bc1ca33c33abca6c8648) Update preview.rs
- [`068089581b2a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/068089581b2ae98862ba51b05a63126ccf0f6a63) test
- [`ff60bedef73c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ff60bedef73ce8659f6f40c128130055fef73241) Update TasksView.vue
- [`639d895734a0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/639d895734a0e6d87cbaba53445bd22d21d2251a) Update TasksView.vue
- [`1ed25e99c106`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1ed25e99c106eeb8bd5a7e9b6e1355938fce4305) test
- [`39e2c291da03`](https://github.com/CMDBookDevelope/Phi-TKC/commit/39e2c291da03cc19303464275fd990c4d00cd00c) Update TasksView.vue
- [`c32452881391`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c32452881391d74ed64069551ee3ead76fb53954) Update TasksView.vue
- [`989382cb204d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/989382cb204dfe3f99f136e5c9624c6f4328b1a4) Update task.rs
- [`3e78f550df02`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3e78f550df02c3bbd6cd99fc65dfc875a52e5f3d) Update task.rs
- [`7cdfe9384125`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7cdfe9384125e5aff14713ebde791e55b71646b9) Update ConfigView.vue
- [`0d9c16066d8a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0d9c16066d8a3cfb3d8ee7a85eb71eb6862eb3e5) Update model.ts
- [`cd0d931842de`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cd0d931842dee0876412a33fa589a1c96caa88ea) Update TasksView.vue
- [`8ad1ae8919bb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8ad1ae8919bb07dabfea5de5b583905ed5d146da) Update task.rs
- [`96bee10f97e6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/96bee10f97e6041e4bfde105951115052e89cbf0) Update task.rs
- [`f70a3bf5764c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f70a3bf5764c7856cc42e14d6f28884ce414b87f) Update task.rs
- [`7c4aac4c956f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7c4aac4c956f32b4bc31b1c3bbabd5147b1f0c73) Update task.rs
- [`694ce4f49786`](https://github.com/CMDBookDevelope/Phi-TKC/commit/694ce4f497867de0bc5e7cef1778bdbcb43b338c) Update task.rs
- [`364d1387cbd9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/364d1387cbd9a66dd22ae1a18110b21f422ccb3d) Update task.rs
- [`daf2901ea7f6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/daf2901ea7f6ebb253097b5d7479bdd2e32d1529) Update Cargo.toml
- [`298ae860ccae`](https://github.com/CMDBookDevelope/Phi-TKC/commit/298ae860ccae99945aea2b835fe1a730e70ce481) Update Cargo.toml
- [`6af53ad09c6a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6af53ad09c6a601beb977b84db39fb024d50bcf3) Update task.rs
- [`2f60961c93d5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2f60961c93d56569f62b5d4ca5f04e01755b365c) Update Cargo.toml
- [`f910c9c91fd4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f910c9c91fd48463759363ec9186b8531113c599) Update task.rs
- [`547c9b46a542`](https://github.com/CMDBookDevelope/Phi-TKC/commit/547c9b46a54280e5848864b0c39506732cc7544e) Update Cargo.toml
- [`1a6f0b11dd68`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1a6f0b11dd68dc5ba35406179f954b5087ab650d) Update Cargo.toml
- [`464082a3fb92`](https://github.com/CMDBookDevelope/Phi-TKC/commit/464082a3fb927bf7d481ca94cc67f1fbf38a5095) add full
- [`fa9f9190def6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fa9f9190def67ff4e6ecb7d3ff19804224ebc555) Update task.rs
- [`129caa94bb54`](https://github.com/CMDBookDevelope/Phi-TKC/commit/129caa94bb54ee6255d2b47f82cd6afe966485f1) Update task.rs
- [`9bf31a1a67c1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9bf31a1a67c17cf6c25ba764616c2d1d52ae37b0) Update task.rs
- [`9f0140c2ff8f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9f0140c2ff8fc5f0fc1b2e7e20241bdaab2a6d88) Update task.rs
- [`4df2ddf92f66`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4df2ddf92f669c6d378c5ca5bafb390c0681c1c8) Update task.rs
- [`958168f6fd29`](https://github.com/CMDBookDevelope/Phi-TKC/commit/958168f6fd29a527415cc31ed3e1af8217912dcf) Update task.rs
- [`fc3f3f79c42c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fc3f3f79c42c834c133eff58b779cf77bcd3c569) Update render.rs
- [`5bf8b950b53e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5bf8b950b53ece7687182a47e8ce6cefb9cf1ccd) Update render.rs
- [`f760683693ca`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f760683693ca6a5e83b8468c71125c144d6de955) test
- [`0b5bc6a22ac4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0b5bc6a22ac46f7dfff6f6eda205a2fdff6aa6fb) test
- [`2ac8c18ba813`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2ac8c18ba813751c1cd0e26e5c08b5a114f1cd05) Update render.rs
- [`d2a3eced6c76`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d2a3eced6c76199cc304d76fffc07b5bf5ba5f26) Update preview.rs
- [`1716297dd180`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1716297dd180c70a7225a49b78614cc7d416be72) Update preview.rs
- [`9182e4446e85`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9182e4446e85cfcfa97eec26b3d57e599e429e7f) Update model.ts
- [`ba4929803b57`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ba4929803b575edd9e37a73ae0438249b778ce53) test
- [`21e8213ea150`](https://github.com/CMDBookDevelope/Phi-TKC/commit/21e8213ea1505c3eb56ef12dc21b254b61b99225) Update model.ts
- [`a4b6fb12a9fb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a4b6fb12a9fb8fdf30d1e69c1da8bf1d23f2f653) Update TasksView.vue
- [`4b29ce3e8ab6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4b29ce3e8ab612473af00b6ab52fc32d97413d46) Update model.ts
- [`b0c8e9163518`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b0c8e9163518a1b3a6915f0b5a8ec20e0fe680d1) Update TasksView.vue
- [`b619197ff590`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b619197ff590bf3106b87ac1589c33b6971bde96) Update preview.rs
- [`c43bd3dd6101`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c43bd3dd6101eb85af7d599d459368d6fe7e52d6) Update preview.rs
- [`5bab1b79e9a7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5bab1b79e9a71685117cfbd8e44b5ab8b41c569b) Update preview.rs
- [`d03e7db7afbf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d03e7db7afbf3bf0a92559c2879da4d50bb3300f) Update preview.rs
- [`7bb37aeccdc3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7bb37aeccdc3c4aea51e3d4d9554932fb0790ae4) Update preview.rs
- [`a0412e7104d7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a0412e7104d7094eaada3c49e61449e42b9f5ecc) Update preview.rs
- [`409d4212b050`](https://github.com/CMDBookDevelope/Phi-TKC/commit/409d4212b05059bea21c41ad1e3150f2df648a4c) Update Cargo.toml
- [`2557d3ab663c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2557d3ab663c23a626f1f7117199ff86818bf9db) Update theme.ts
- [`8440d2af413b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8440d2af413b2e98f4fc6e4837eabad1f6f7b2a2) Egg
- [`c8a0e24259d6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c8a0e24259d6fd534ff66bebe182608e0568b971) Update task.rs
- [`8d0ca8e2e59a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8d0ca8e2e59ad260da170e4e7b91c12202fb429b) ues mov
- [`19cdaa013a52`](https://github.com/CMDBookDevelope/Phi-TKC/commit/19cdaa013a5211387df60b619e3f9ac6530cc1a6) use mkv
- [`fb34d75ca857`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fb34d75ca857dd8b7d6b7d9e932e050596375853) use mkv
- [`e237f88d5ef2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e237f88d5ef25c4e5e1fcc9c1dbe3ccd06442b7d) 0.1.4
- [`eac26c26ecf7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/eac26c26ecf71aa0a97ad2277504cfd6f8968f66) 0.1.4
- [`f22f62ef893a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f22f62ef893a5e1227e5a1b9eed9f6be90ec32cc) Update Cargo.toml
- [`05ffdf93ac24`](https://github.com/CMDBookDevelope/Phi-TKC/commit/05ffdf93ac24fc195dfd58e29cb7b57bdf0d91e6) off dark
- [`f30f335f7dd4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f30f335f7dd4d9716a74f6e543a8695afba12cd6) egg
- [`e21f75c5ee62`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e21f75c5ee62b8ab6d5ba74f2ccabb4d05d5c50e) Update README.md
- [`10d9f6ea5c4e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/10d9f6ea5c4ea33cddceb15b9de8d20082669b71) Add files via upload
- [`0c380a7a38d9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0c380a7a38d97f68f9e4310b2fa63e66a0cc5542) Update render.rs
- [`cb928a6c9973`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cb928a6c9973f2fe7ec57d00b97339dc3e8c9dab) Update render.rs
- [`838e5c23f5f4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/838e5c23f5f46df7cd02d2160ab3128c5739ca6d) Update render.rs
- [`a56d7ebc99b0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a56d7ebc99b070a6b0560bc519f6f046f83f0106) Add files via upload
- [`ec46aa14066c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ec46aa14066cec704d632383fa9483170011e427) Add files via upload
- [`3f5019ef30d5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3f5019ef30d57cfd909528b4fa460335545981d0) Add files via upload
- [`2ca21bf97954`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2ca21bf9795438c025d120ceb3666adc86ceda1e) Update model.ts
- [`feb6b1b993fb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/feb6b1b993fbfa6cf824038c980e0b602d27d3b6) Add files via upload
- [`f908f1d220eb`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f908f1d220ebf026c2cfb14127d375f99567aa3e) Update ConfigView.vue
- [`004d610f234c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/004d610f234c61a3e201a61975c2b98ba0659d13) Update model.ts
- [`c5c1694228e3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c5c1694228e3d9913520f39342ac493d525075b9) Add files via upload
- [`d235bbbff34e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d235bbbff34e7adaed1f33fa54e30e47a6ce16e8) Update task.rs
- [`0b9b0f8da91b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0b9b0f8da91bff7f0592fce1230eccc24bed02b2) Add files via upload
- [`cc39ec88f1cf`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cc39ec88f1cf19163745b9afc66731d3fb14f163) Update task.rs
- [`1aeacbcff158`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1aeacbcff1585ce0a9a44064dfe595b213e55165) use mkv
- [`945425d90831`](https://github.com/CMDBookDevelope/Phi-TKC/commit/945425d908313f6bfef498fb454dc1f4edd00757) .mov
- [`4d5fd452dc6a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4d5fd452dc6a39a38d6f1235521b3dd46725999a) Add Intel QSV
- [`93ed9382479a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/93ed9382479a3c0b31c754593e79d6cfa8e9e607) Add Intel QSV
- [`5b55754d83fa`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5b55754d83fac6eccc3b98c87fd91b0a3ac404a3) Add files via upload
- [`9fefaff0ccdd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9fefaff0ccddf69cb3e204651fefa57b92eb43e9) hv
- [`455acc5db05e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/455acc5db05e0a18495481e59986e3809601b32f) 😋
- [`79234e33f622`](https://github.com/CMDBookDevelope/Phi-TKC/commit/79234e33f622d1d61de87c6108d4fb1eb5cc6e91) Update vite.config.ts
- [`0be4848d814b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0be4848d814b7928364902b127f9ece23341a3e9) Update render.rs
- [`6136777a5da4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/6136777a5da4209d6e554072859e28f726c2bb3a) Update render.rs
- [`8ae43fbc0b26`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8ae43fbc0b2646378c40678da160bb7350e6e79b) Update render.rs test use pcm\_64le
- [`8fd39c05c721`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8fd39c05c7215632f309bd0f1f9ae5576d5e04c6) Update task.rs
- [`c645c7e5adb9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c645c7e5adb9f08bde3c4dbdf21e27fa65954952) Update render.rs
- [`d503ff7b9cb0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d503ff7b9cb0dd1eced9d4478169b4cf1f1357b8) Add files via upload
- [`836419f4e63a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/836419f4e63a072ffaf10d0ca4289551e64fafae) Delete src-tauri/assets/flick.ogg
- [`7b100ff3381e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7b100ff3381e5a709786d17769d467417884bc6d) Add files via upload
- [`8a39cc81adb2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8a39cc81adb2d6409599d0ee8e98d7587f3a2f14) Delete src-tauri/assets/flick.ogg
- [`491723690e28`](https://github.com/CMDBookDevelope/Phi-TKC/commit/491723690e28e31bc3dae2aea2ec027ae27d0d3f) Delete src-tauri/assets/drag.ogg
- [`e951522a1b14`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e951522a1b14863f358e59852a00b346f4f0adeb) Delete src-tauri/assets/click.ogg
- [`ce48ff769645`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ce48ff769645d4e3b4b9f3805bdeba18b1cb5f60) Update render.rs
- [`a1eb8da41291`](https://github.com/CMDBookDevelope/Phi-TKC/commit/a1eb8da412915dd2bb6db2ed35785efa55ff6234) Add files via upload
- [`9e5d0ec214bd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9e5d0ec214bd5a0f6c7a4846bc0a234092c42670) Add files via upload
- [`4d3473caa792`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4d3473caa792a15baf712c31125539031275b6a8) Delete src-tauri/assets/switch.ogg
- [`7f2f8684752f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7f2f8684752f4bea908ae3b81d80a8bf423479a4) Update render.rs
- [`cd669366590f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cd669366590f4931c02a7ab50fbf4e1d74541b55) Delete src-tauri/assets/ending.mp3
- [`f3c4c272ca0e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f3c4c272ca0ee77b370aec20bbe6b4a3b51510fe) Add files via upload
- [`722e11a77549`](https://github.com/CMDBookDevelope/Phi-TKC/commit/722e11a775491793f7d1f597653c07967b92a8db) Delete src-tauri/assets/ending.ogg
- [`83adbf2543e5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/83adbf2543e52d02b1caa737277d171f8e211d27) Add files via upload
- [`386e520dd184`](https://github.com/CMDBookDevelope/Phi-TKC/commit/386e520dd184628c8c79e775df00b4af0375102c) Update Cargo.toml
- [`18404bc1a920`](https://github.com/CMDBookDevelope/Phi-TKC/commit/18404bc1a9207ccc91869d6f03c266f875bb4b09) Delete src-tauri/src/render.rs
- [`ca61631227b7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ca61631227b75a9fce4979df76a1f8f531b18d2b) Add files via upload
- [`7a54bd3604f6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7a54bd3604f6eb8eff6f40c5dd55c25e019d952e) Delete src-tauri/src/render.rs
- [`22987cb327ef`](https://github.com/CMDBookDevelope/Phi-TKC/commit/22987cb327efac8d01f29161d04e909c2f2a6483) Update Cargo.toml
- [`41fd2d4a7c64`](https://github.com/CMDBookDevelope/Phi-TKC/commit/41fd2d4a7c645340da20a22e5e6e2a67f893222a) Add files via upload
- [`53f17e1caf4c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/53f17e1caf4cf03536256ec1c1f4ab32d6858c1a) Delete src-tauri/src/render.rs
- [`124c3011cd2d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/124c3011cd2d62028ca53b680f8f9149b2100d9f) Update Cargo.toml
- [`b82bd63bb3f2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b82bd63bb3f2dadcf5f2dd9d883551791d9ea74c) Update Cargo.toml
- [`97ab52f39441`](https://github.com/CMDBookDevelope/Phi-TKC/commit/97ab52f394418bead907209febfc7a677f51e570) Update ConfigView.vue 4:3
- [`ed2237edc0f9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ed2237edc0f9202bf8c4379d8e6c30421d2cdff8) Update conf.yml
- [`0b4cb6466e81`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0b4cb6466e812e4ec921c40192290718e07c7177) Update Cargo.toml
- [`79e6d3728fa7`](https://github.com/CMDBookDevelope/Phi-TKC/commit/79e6d3728fa7c194f8302fb39d3e7f1f9d3a4740) Update AboutView.vue
- [`4d1985126710`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4d19851267104dedd6edfc29e3c8cb46f9ba8adb) update
- [`ce05e9fffa85`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ce05e9fffa8541e0fe8690d8ef476ecb9825898b) Update render.rs
- [`217c6fa1fd94`](https://github.com/CMDBookDevelope/Phi-TKC/commit/217c6fa1fd940e22918c1e1358a53aaca3481f59) sample\_rate
- [`435073aac8fd`](https://github.com/CMDBookDevelope/Phi-TKC/commit/435073aac8fddba4a02d31c4c3339606ea5d3fff) Update render.rs
- [`3dea3df7cc16`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3dea3df7cc169787da95e2193b647ecd6c29afb3) sample\_rate
- [`7db0ab4e5979`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7db0ab4e59799942aaeec61cb15bce77d1dcf54a) print log
- [`3afe7916a1e0`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3afe7916a1e08af281e9b8f969fb2a31947e51df) Update render.rs
- [`fedfb735e6b2`](https://github.com/CMDBookDevelope/Phi-TKC/commit/fedfb735e6b2d0a8b8be0f2e43da750c6b950bae) Update render.rs
- [`65ddb668c227`](https://github.com/CMDBookDevelope/Phi-TKC/commit/65ddb668c227aab2729983b692aeea68d3f43e6b) Update render.rs
- [`db5b2719dd13`](https://github.com/CMDBookDevelope/Phi-TKC/commit/db5b2719dd13b2674f2545a4572a236234ba076a) time = 0.15
- [`879849840f9b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/879849840f9b291584d9dbd5859ec7fe5ac63a67) use flac audio
- [`cb6eb94c48c1`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cb6eb94c48c132d5b2fa2d947ce95539455a770c) Update render.rs
- [`63492cfdc25e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/63492cfdc25e78e2778bd333886643a38aa2ea52) Update ending.mp3
- [`49d4f19cf558`](https://github.com/CMDBookDevelope/Phi-TKC/commit/49d4f19cf558f38ed7280652e7234306d9270584) Create ending.mp3
- [`4bafc9df00d9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4bafc9df00d93c8d7384ba3ab26718171ade8256) Change the sampling rate to 48000Hz
- [`082e81f8cc8a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/082e81f8cc8a1f490d95522d80ab45c1d7a5cc95) Hold......
- [`9df77eeb232c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9df77eeb232c6b6f5a78fd8d2ce826ac81f26868) Update Cargo.toml
- [`8099479fea90`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8099479fea90c1f94f83171a100ae9d8019a0f92) Update tauri.yaml
- [`4938ad4d9992`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4938ad4d999295d8b0b520dd4a7181731547e52a) Update Cargo.toml
- [`e7bfb087835d`](https://github.com/CMDBookDevelope/Phi-TKC/commit/e7bfb087835df91f1d78086713e9cfd26ab6dc0c) Update Cargo.toml
- [`be28045c8d3e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/be28045c8d3ee10dc7c2c1e342d3c878cb626c12) use phira-main
- [`5e9d451390b6`](https://github.com/CMDBookDevelope/Phi-TKC/commit/5e9d451390b6966c3b6f82355d95cf71ac92e2e2) Test phira
- [`c6d417843dac`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c6d417843daca9162a58530809612c1efda4ca82) player-name can be empty
- [`046e95d42d4a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/046e95d42d4aa1e46dee9fd3971697164f28dc7f) Update RenderView.vue
- [`0d61f2e1a6f9`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0d61f2e1a6f9bd9c3eded43f71e3de623af7d207) chartInfo.charter can be empty
- [`7d708185a1a8`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7d708185a1a8ff2620ac6726955cad0c8975f70d) add default playerName
- [`4c6f1db7301f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4c6f1db7301f2be54e64c36574ccd8e1efaba6fc) endingLength: -2.0
- [`4c8d9f3cde72`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4c8d9f3cde723bc8f0e960e292fc4411627a16a2) remove LoadingScene
- [`3562f797fbce`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3562f797fbce96cbd0ae0e75c66d10e47179991b) back
- [`c112c7cadb5e`](https://github.com/CMDBookDevelope/Phi-TKC/commit/c112c7cadb5e222c80ef2fe059bd3bfff9105c43) Update Cargo.toml
- [`3e6809f821da`](https://github.com/CMDBookDevelope/Phi-TKC/commit/3e6809f821daa65bef528048f23ef4c84f8dd227) Test Cut Video
- [`687120a5ca5c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/687120a5ca5ca7dd8c8cbf12e7f3f1c768401acc) hold fix
- [`7c840219045b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/7c840219045bc61ee9e49f5027fcfe297d2c304f) Add files via upload
- [`9a5299f48202`](https://github.com/CMDBookDevelope/Phi-TKC/commit/9a5299f48202f3cb073d284ea21524f63ac8b984) Update render.rs
- [`0db4500ab77b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/0db4500ab77ba755124ad0dca88e59c892680af0) Update render.rs
- [`4b98067d56f3`](https://github.com/CMDBookDevelope/Phi-TKC/commit/4b98067d56f3f5c13880999d28c9f04584790867) Update render.rs
- [`cbda380525ec`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cbda380525ec31ef24c9ae92e3caf7f8b0f68d6e) aac
- [`8aa734ed5887`](https://github.com/CMDBookDevelope/Phi-TKC/commit/8aa734ed588798b3afc3d8b6a0cc409d4acc68d1) Update render.rs
- [`d737cee6be7c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d737cee6be7c4751d7beabdc2a4e6bb904d05b82) pcm\_f32le
- [`b3849f50e5dc`](https://github.com/CMDBookDevelope/Phi-TKC/commit/b3849f50e5dcbe00d5a5b90453cf3c077d663d91) PCM no 32bit...
- [`185e736f589f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/185e736f589fc0a98f99a0bb3095fa5fbefc90a1) Update render.rs
- [`58dcf4769ab5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/58dcf4769ab55925e65c439d0733ccd9fd490d9a) assertion \`left == right\` failed
- [`522104e3ea2c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/522104e3ea2c90f0d0076f9cb26923e5fa9012cf) sample\_rate = 48000
- [`d7342c4cf58c`](https://github.com/CMDBookDevelope/Phi-TKC/commit/d7342c4cf58cc96a2c126a4d3384b82ef3cf64ae) ending-length
- [`cbc2c0cfc33f`](https://github.com/CMDBookDevelope/Phi-TKC/commit/cbc2c0cfc33f92a8e05baa018813a2fe43f506a2) sample\_rate
- [`1891dccbf75a`](https://github.com/CMDBookDevelope/Phi-TKC/commit/1891dccbf75a36a8e5bccec274ed75551524760b) Merge branch 'main' of https://github.com/2278535805/phira-render
- [`77305efef8be`](https://github.com/CMDBookDevelope/Phi-TKC/commit/77305efef8be0870b848725402d0b4fa17294fb4) Update tauri.yaml
- [`f0f0ad79be83`](https://github.com/CMDBookDevelope/Phi-TKC/commit/f0f0ad79be831c1cc4b7d47b1ce1e191f4308443) update
- [`2257d4617822`](https://github.com/CMDBookDevelope/Phi-TKC/commit/2257d46178224124d42e059cb7dc233a250246d4) Update tauri.yaml
- [`091cd0f68cd4`](https://github.com/CMDBookDevelope/Phi-TKC/commit/091cd0f68cd4de9bc492e2ae40076ce0eca336dd) Add files via upload
- [`30f159aca70b`](https://github.com/CMDBookDevelope/Phi-TKC/commit/30f159aca70bc4f49b4a9208ef681986d669143e) chore: update README
- [`81fc8d085667`](https://github.com/CMDBookDevelope/Phi-TKC/commit/81fc8d0856675c9868481702f4120315861da540) tweak: fix warning
- [`ac2ae0d2dcb5`](https://github.com/CMDBookDevelope/Phi-TKC/commit/ac2ae0d2dcb5ea87d47e2efb159b5bd28bcb27c5) initial commit

