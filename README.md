[한국어](README.ko.md) | [English](README.en.md) | **日本語**

# TSMP Codec RGB20

RGB20 は RGB チャンネルをより高密度に使い、1 フレームにより多くの payload を格納する TSMP codec です。キャプチャと受信経路が色を安定して保持できる場合に使用します。

## 特徴

- RGB ベースの 20-bit TSMP シンボル
- RGB16 より高い payload 密度
- 色再現性が安定した配信/受信経路に適合
- 大きな状態 packet や多数の network component を使う TSMP 構成に有用
- `TSMPSetup` の Codec タブで自動検出

## 要件

- TSMP Core: https://github.com/kibalab/TSMP-Core
- `com.kibalab.tsmp.core` 1.2.0-beta.1
- `com.kibalab.tsmp.codec.luma4` 1.1.1-beta.1
- Unity 2022.3
- VRChat で使用する場合のみ Worlds SDK 3.9.0 以降が必要です。通常の Unity には不要です。

## インストール

VRChat Creator Companion で VPM リポジトリを追加します。

```text
https://vpm.kiba.red/index.json
```

VCC の Settings → Packages で **Show Pre-Release Packages** を有効にし、RGB20 2.2.0-beta.1 を選びます。上記のベータ依存パッケージも VPM がインストールします。

通常の Unity では、Unity Package Manager の **Add package from disk** で Core 1.2.0-beta.1、Luma4 1.1.1-beta.1、RGB20 2.2.0-beta.1 の `package.json` を順に追加します。

## 使い方

1. Core パッケージの `Packages/com.kibalab.tsmp.core/Samples/TSMPController.prefab` をシーンに配置します。
2. `TSMPSetup` の Codec タブで自動検出された `RGB20` を選択します。
3. 通常の Unity と VRChat の両方で codec と material が自動準備されます。変換メニューは不要です。

## リリース状態

[RGB20 2.2.0-beta.1](https://github.com/kibalab/TSMPCodec-RGB20/releases/tag/v2.2.0-beta.1)ではネイティブ送信時にフレームバッファを再利用します。直前の正式版は [RGB20 2.1.0](https://github.com/kibalab/TSMPCodec-RGB20/releases/tag/v2.1.0) です。

## ライセンス

MIT License. Copyright (c) 2026 KIBA_Labs.

## 準備 API の互換性

このリリースには Core 1.2.0-beta.1 のコーデック準備・出力 API が必要です。コーデックをインストールする前に Core を更新してください。準備マテリアルがない場合は従来のシェーダー経路を使用できますが、互換性のない Core API を補うことはできません。

UPM と VPM はどちらも上記のベータ版を指定します。ローカルまたは Git からインストールする場合は、プロジェクトの依存関係に Core と Luma4 を直接指定してください。VRChat Worlds SDK は VPM のみの依存関係です。
