アプリのアーキテクチャは以下のガイドラインを意識しています。<br>
https://developer.android.com/topic/architecture<br>
<img width="1075" alt="スクリーンショット 2023-01-03 21 27 05" src="https://user-images.githubusercontent.com/16476224/210357177-07092ed4-eca5-408d-8b34-eef176be1329.png">

## 実装メモ
- 各環境への切り替えはproduct flavorを使って制御します [PR](https://github.com/LeoAndo/AndroidGithubSearch/pull/50)
- stub環境でのテスト [PR](https://github.com/LeoAndo/AndroidGithubSearch/pull/54)
- API KEYなどの秘匿情報は、 `local.properties`で管理する運用にしています。
- ui layer
  - ComposeのPreviewを行いやすくするために、StatelessなComposableを作成しています。
  - Composableの引数にListなどの不安定な型の値を渡さない設計にする 理由は[ここ](https://github.com/LeoAndo/development-conference-memo/issues/322#issuecomment-1556570578)
  - XXXEffect関数内で直接ラムダ式を呼び出すのは安全でないため、必ず[rememberUpdatedState](https://developer.android.com/jetpack/compose/side-effects?hl=ja#rememberupdatedstate)を使う
    - https://github.com/LeoAndo/android-jetpack-compose-training/issues/69#issuecomment-1289922905
  - シンプルなロジックであればViewModelで直接Repositoryを呼び出します。
  - エラーハンドリング(try catch)はViewModelで行います。
  - [Threading](https://developer.android.com/jetpack/guide/ui-layer#threading-concurrency)
  - ViewModel はStateHolderに該当します。シンプルな画面であれば、ViewModelなしで、`androidx.compose.runtime.saveable.rememberSaveable`を使う手もありかもしれない。

- domain layer
  - Android Platform API(packageがandroid.xxで始まるもの)に依存しない運用にしています。
  - [Threading](https://developer.android.com/jetpack/guide/domain-layer#threading)
  - Usecaseは、Dispatchersに(Default Thread)を使う運用にします。
  - Model(必要に応じてSerialize)はこのレイヤで持つ. Parcelable使う場合、Android APIに依存するので..。
  - ViewModelで同じロジックを作成したり、複数のRepositoryを呼び出してViewModelの処理が肥大化する場合はXXXUseCaseクラスを作成し処理を切り分ける運用にする。
    - https://www.youtube.com/watch?v=gIhjCh3U88I

- data layer
  - 小規模アプリでは、`domain entity` と `mapper`は不要かもしれない。`data entity`を直接UIレイヤーで使う。
    - https://www.youtube.com/watch?t=79&v=cfak1jDKM_4&feature=youtu.be
  - 異常系は、シールドクラスで作成したカスタムExceptionをthrowさせる。シールドにしておくとUIレイヤー側でチェック漏れを防げる。
    - [link](https://github.com/LeoAndo/AndroidGithubSearch/pull/85)
  - [Threading](https://developer.android.com/topic/architecture/data-layer#threading)
  - Repository or DataSourceには、Dispatchersに(IO Thread)を使う運用にするが、RoomやKtorなどのメジャーなライブラリには不要。詳しくは上記Threadingに詳しく書かれていて、Roomで実験済み[PR](https://github.com/LeoAndo/AndroidQuizApp/pull/20)
- Proguard / R8
  - Stableのライブラリを使わないと、本番リリース時に思わぬトラブルを招くので、alpha版のライブラリは極力使わない。
  - 以前、Navigationライブラリのalpha版利用時に痛い思いをした。https://github.com/LeoAndo/AndroidAppTemplate/issues/40#issue-925121453