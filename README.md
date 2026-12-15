# Spanish B2 media

One folder per day. Each day holds what its own `manifest.json` and `SHA256SUMS` declare: `1080.mp4` (joined from the declared part files in name order), `720.mp4`, `480.mp4`, `ar.vtt`, `manifest.json`, `SHA256SUMS`, and `lines/*.mp3`.

Derived file: `1080.mp4` is not in `SHA256SUMS` as a physical object; it is the byte concatenation of the declared `1080.mp4.part01..partNN` in name order, and its SHA-256 is recorded below and in the commit that added the day.

The release set for each day is the set its manifest declares, item by item: the three renditions, the caption and the line clips, plus the two record files. Nothing else in a staging folder is part of the release, even when it is listed and hashes correctly.

Day 30 carries two renditions, 720p and 480p, and no 1080p, and that is deliberate rather than an omission. Its 1080 is 106,023,072 bytes, which is 101.11 MiB against GitHub's 100 MiB repository file limit, so it cannot be a blob here; its digest is 158962e8d86d2ff183169df4c938b5d514fc8ae71bd6c85409d7f956a460cf1d. The 720 at 65.52 MB and the 480 at 45.45 MB are both present and both verified. A release asset was tried, tagged to d088e91, and verified to serve those exact bytes, and was rejected because it sends no access-control-allow-origin header on either the 302 or the 200 while raw.githubusercontent.com does and the app fetches renditions cross-origin, so it would have played for nobody; the release and its tag were then deleted. LFS would serve a pointer rather than the media, a re-encode would change accepted bytes, and object storage would cost egress. The app's quality list is the ordered 480p, 720p, 1080p, 240p and it picks the first rendition present, so a learner on day 30 gets 480p by default exactly as on every other day and can choose 720p.

| day | line clips | 1080.mp4 sha256 (derived) | video sec |
|---|---|---|---|
| day01 | 10 | 4efcfe53ab5c9f001fe9c39e74d323047a9ca5cb73931015af1f1122724810af | 316.867 |
| day02 | 10 | 797555867c172ac1555a10e43be894587268d1682780aa0def3de4edc4c43d90 | 296.1 |
| day03 | 10 | d612143dd4b33e0b84d9c011e77dfffd06801ccf1fc3a865d5192d763376a844 | 292.8 |
| day04 | 10 | c5ac495972481b03662128f15786aaf7df7436a245f922b5d98247cdf1fc4e5c | 304.7 |
| day05 | 10 | 450386efc3c9bc9a0bdf4596c5c8be45d4b8759305fe8f6451f541487c66846a | 304.6 |
| day06 | 40 | 84a5644d34d32fd6b954a5bcf0bf8d996ed25ceb1cac0db59d4d02dc66698c77 | 384.4 |
| day07 | 10 | c9509ddf90a99ff1dd67713d0a102fadd8cd2b3236cdf1189b9f0f9650b89bd6 | 314.266667 |
| day08 | 10 | 1a6752c96bb99bc80b0c09523e584b133e8e6cffb0df7f5aa2397d8b0948fe5f | 312.433008 |
| day09 | 10 | 047b8fd3ae3323e6a077bb71ea218522757ec95bb13404761b13a7c984862f6b | 324.033008 |
| day10 | 10 | 27bde09849ace1278ef557752c24ad7268ee1dc38ca57b7f65abef1306d30e60 | 297.9 |
| day11 | 10 | 5c335e4e4aef36f397677666eb950b8f228a24a140930bc4c4b6025a05aaaef7 | 293.166667 |
| day12 | 36 | 73ff2f8cb4a8070b52369969ff552c0db41e1b325c93730d7e135c17c7b913e2 | 360.433333 |
| day13 | 10 | 280b156c7f5b899a82bebcf47897694a3595879feab5fe390bc8fcbd6b56d9f1 | 289.533008 |
| day14 | 10 | 0f43a043f2e62577ee8a745deb1ad9364b4cf52ffb84e87a4886efb9dc504a32 | 295.566667 |
| day15 | 10 | bf61ad497b79e58f07e1d8a20a2329cc812081c33bec796013c878f5815b0d27 | 306.833333 |
| day16 | 10 | cedc26353c3a3c71ffb61329476d698abf4e83638988e161c67a27cddb0fb3d3 | 313.8 |
| day17 | 10 | 1ff50f5f66adb59c2d9d1168731431a79f7df44884d6221d9bc310e8a3d81229 | 305.766667 |
| day18 | 36 | 5320e19a1b0e5b96a781f652af784cc5e33b743a010112c020eda3053c2a0ad4 | 367.733333 |
| day19 | 10 | 4441573b8b18883123df2d62cdf9f84e1675743e9c1668198c534f0f928aba65 | 311.066016 |
| day20 | 10 | e56ba579e777122fbb30231fa26ff1c98a9819e61cf87701b4dc7641b0ef512f | 320.966667 |
| day21 | 10 | 2c5d41c7e7128a1478afad21c00e04500f15cbbd49a1c4477dbd474521b50d83 | 301.6 |
| day22 | 10 | ac4334f3a788bd0f7193e7141328c72c1231b0bf909bece79eaac373c5494295 | 316.333333 |
| day23 | 10 | abcf3e75c52c6f0f8c875867352fbc0b1fecee4788c2d052de131bf79b4c2243 | 291.2 |
| day24 | 40 | 81ee1f3b43248db3214ad4559691aeba55e075900f6ca2ecb7e60eb86cfa1101 | 391.8 |
| day25 | 10 | c86083be8755cb0eadbc36a3f705e20249640c2ccfe8def0c90d1cb3cde53262 | 331.166667 |
| day26 | 10 | 247b756d9a57b7e64ab27c8ccd204ea4b6a4981032e6484934d4fc5628141b8d | 285.333333 |
| day27 | 10 | 0a578674f0517ca46583d8427822e4c3aee64d3990c157d76581a762bf20dd4a | 317.533333 |
| day28 | 10 | 4a8a1ddd31dccfc197e42e093100d0aba0a0a0f32ceb5309f9cb5e30f58e7217 | 289.633008 |
| day29 | 10 | ffc81829dc8f8b917ae9d34e60e765d5432104113d5f60e82ea01a45adfa71ed | 291.833333 |
| day30 | 164 | 158962e8d86d2ff183169df4c938b5d514fc8ae71bd6c85409d7f956a460cf1d | 1440.2 |
