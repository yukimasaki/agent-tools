# Changelog

## [0.1.10](https://github.com/yukimasaki/agent-tools/compare/v0.1.9...v0.1.10) (2026-12-02)


### Features

* **memgate:** graph で空きメモリ・スワップ・PSI・workspace 別の使用量を ASCII のグラフにする ([#37](https://github.com/yukimasaki/agent-tools/issues/37)) ([63eb9c3](https://github.com/yukimasaki/agent-tools/commit/63eb9c36e0fd35b279343680800a79155bb064e5))


### Bug Fixes

* **agent-graph:** start が Claude Code の入力欄を、下の行の文字に頼らず見分ける ([1594130](https://github.com/yukimasaki/agent-tools/commit/1594130da065b06da58eb23e8ca01a9823dc18eb))
* **agent-graph:** start が Claude Code の入力欄を、下の行の文字に頼らず見分ける ([7327281](https://github.com/yukimasaki/agent-tools/commit/732728152ef8d33ae731b7c46759c6bdcab9ada0))

## [0.1.9](https://github.com/yukimasaki/agent-tools/compare/v0.1.8...v0.1.9) (2026-11-18)


### Bug Fixes

* **agent-graph:** [#34](https://github.com/yukimasaki/agent-tools/issues/34) 足元の行が「1 shell, 1 monitor」の作業役を、シェル待ちと判断する ([#35](https://github.com/yukimasaki/agent-tools/issues/35)) ([434aef4](https://github.com/yukimasaki/agent-tools/commit/434aef458d51501a6b8ba262940407d9d49fecf9))

## [0.1.8](https://github.com/yukimasaki/agent-tools/compare/v0.1.7...v0.1.8) (2026-11-18)


### Features

* **agent-graph:** [#31](https://github.com/yukimasaki/agent-tools/issues/31) watch.sh が lead のコンテキストの使用率を見張り、閾値を超えたら引き継ぎを促す ([#33](https://github.com/yukimasaki/agent-tools/issues/33)) ([73d661e](https://github.com/yukimasaki/agent-tools/commit/73d661e24a53e813ece7dc6782a58e952c26c41d))
* **agent-graph:** [#31](https://github.com/yukimasaki/agent-tools/issues/31) コンパクションのあと、lead に聞き直す前の記録の確認を知らせる hook を足す ([#32](https://github.com/yukimasaki/agent-tools/issues/32)) ([79fe90d](https://github.com/yukimasaki/agent-tools/commit/79fe90d902994bcc669148e263cc5e7d5be9ab93))


### Bug Fixes

* **agent-graph:** [#28](https://github.com/yukimasaki/agent-tools/issues/28) Codex 0.167.1 の起動直後の入力欄を見分ける ([#29](https://github.com/yukimasaki/agent-tools/issues/29)) ([6943b9f](https://github.com/yukimasaki/agent-tools/commit/6943b9f4d620197972566e0dfc146f349949b215))

## [0.1.7](https://github.com/yukimasaki/agent-tools/compare/v0.1.6...v0.1.7) (2026-10-26)


### Features

* **agent-graph:** [#24](https://github.com/yukimasaki/agent-tools/issues/24) マシンの設定の branch_prefix で、生成するブランチ名の先頭を人ごとに変えられるようにする ([#25](https://github.com/yukimasaki/agent-tools/issues/25)) ([e9b1d87](https://github.com/yukimasaki/agent-tools/commit/e9b1d8734d2a85656bae28ff64c4447767b77a01))

## [0.1.6](https://github.com/yukimasaki/agent-tools/compare/v0.1.5...v0.1.6) (2026-10-25)


### Features

* **agent-graph:** OpenCode の作業役の起動と受け取りの確かめに対応する ([#20](https://github.com/yukimasaki/agent-tools/issues/20)) ([10dfee6](https://github.com/yukimasaki/agent-tools/commit/10dfee6e2619f6023e3548408d004a98bbb36a61))

## [0.1.5](https://github.com/yukimasaki/agent-tools/compare/v0.1.4...v0.1.5) (2026-10-24)


### Features

* **agent-graph:** Issue番号から作業開始と承認済みPRのマージを行う ([#15](https://github.com/yukimasaki/agent-tools/issues/15)) ([81c302e](https://github.com/yukimasaki/agent-tools/commit/81c302e32cc6cfd9eeb3aff126b4f34895676a54))


### Bug Fixes

* **agent-graph:** 起動直後の折り返した足元を見分け、見分けられない画面は少し待つ ([#18](https://github.com/yukimasaki/agent-tools/issues/18)) ([1b1fb06](https://github.com/yukimasaki/agent-tools/commit/1b1fb06577ffbb3205e11fa2e09409c660e4892b))

## [0.1.4](https://github.com/yukimasaki/agent-tools/compare/v0.1.3...v0.1.4) (2026-10-09)


### Features

* **memgate:** loop が新しい lead に取り決めを送り、新しい作業役を調整役に知らせる ([#10](https://github.com/yukimasaki/agent-tools/issues/10)) ([ffe2e39](https://github.com/yukimasaki/agent-tools/commit/ffe2e39c4a2df8a70fd4280c8575ad4755c6de4d))

## [0.1.3](https://github.com/yukimasaki/agent-tools/compare/v0.1.2...v0.1.3) (2026-10-08)


### Bug Fixes

* **memgate:** git worktree だけを開いているとき、本体と共用の Docker を残置の疑いにしない ([#8](https://github.com/yukimasaki/agent-tools/issues/8)) ([13c81a7](https://github.com/yukimasaki/agent-tools/commit/13c81a7e657a08c406b180c6afc8b65bc4b3a451))

## [0.1.2](https://github.com/yukimasaki/agent-tools/compare/v0.1.1...v0.1.2) (2026-10-08)


### Bug Fixes

* **memgate:** 空きが十分あるときの PSI の一瞬の山で、WARN にも gate の拒否にもしない ([#7](https://github.com/yukimasaki/agent-tools/issues/7)) ([6827e41](https://github.com/yukimasaki/agent-tools/commit/6827e41b5182deb90dac41793e0e8f7767d4fbbf))
* **memgate:** 起動して間もない Docker コンテナと --rm の一時コンテナを、残置の疑いにしない ([#5](https://github.com/yukimasaki/agent-tools/issues/5)) ([659feb2](https://github.com/yukimasaki/agent-tools/commit/659feb291c65381aee3742d1208a003e91e364d5))

## [0.1.1](https://github.com/yukimasaki/agent-tools/compare/v0.1.0...v0.1.1) (2026-10-08)


### Features

* エージェントグラフの道具集 agent-tools を公開する ([1f6bf33](https://github.com/yukimasaki/agent-tools/commit/1f6bf336e7483d9a9632d90ac6f95c83853c1335))
