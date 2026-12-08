鳴き声システム

- 初期設定ではインターネット経由でOGG音源を再生します。
- 音源URLテンプレート: https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/{version}/{id}.ogg
- {version} は latest（現行）または legacy（旧作）、{id} はPokéAPIのポケモンIDです。
- 旧作音源が見つからない場合は現行音源に自動フォールバックします。
- 鳴き声ファイルはZIPに同梱していません。
- サウンド設定からURLテンプレートを変更できます。
- BGMは利用者が用意したファイルのパスを設定してください。

参考: https://www.pokeos.com/ja/db/pokemon-cries
音源データ構成の参考: https://github.com/PokeAPI/cries


Battle sound effects: UI and battle SFX are synthesized locally with the Web Audio API. No separate SFX files are required. Enable/disable and adjust SE volume in サウンド設定. BGM, Pokémon cries and SE have independent volume controls.
