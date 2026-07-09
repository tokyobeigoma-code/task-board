# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## Git運用ルール

- コードに変更を加えたら、その都度コミットしてGitHubにプッシュすること。
- 変更をローカルに溜め込まず、都度反映する。
- コミットメッセージは変更内容が分かるように簡潔に記述する。

## デプロイ先

https://tokyobeigoma-code.github.io/task-board/

- `main`ブランチへのpushをトリガーに、`.github/workflows/deploy.yml`が自動でビルド・デプロイする(GitHub Pages, GitHub Actions経由)。
- Viteの`base`は`/task-board/`に設定済み(リポジトリ名のサブパスで配信されるため)。

## 技術スタック

- React 19 + Vite 8(`@vitejs/plugin-react`)
- 素のCSS(App.css / index.css)。UIライブラリやCSS-in-JSは未導入。
- Lintはoxlint(`npm run lint`)
- 状態管理はReactの`useState`/`useEffect`のみ。外部の状態管理ライブラリは未導入。
- データ永続化は`localStorage`(`STORAGE_KEY`で管理)。バックエンド/APIは未導入。
- テストフレームワークは未導入。動作確認はPlaywrightで手動実行している。

## コンポーネントの命名規約

- コンポーネントファイルはPascalCase(例: `App.jsx`)、対応するスタイルは同名の`.css`を同じディレクトリに配置する(例: `App.css`)。
- コンポーネント本体の関数名・エクスポート名もPascalCase。
- イベントハンドラや内部関数はcamelCaseの動詞始まり(例: `addTask`, `toggleTask`, `deleteTask`)。
- 画面上のテキストは日本語。`aria-label`など補助的な属性も日本語で記述する。
- 今後コンポーネントを分割する場合は`src/components/`配下にPascalCaseのファイル名で追加する。
