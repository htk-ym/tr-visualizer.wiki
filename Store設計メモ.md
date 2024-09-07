# app/_store  
状態管理ライブラリにRecoilを使用する  
ローカルストレージに永続化する状態はlocalStoragePersistenceEffectをAtomのEffectに設定する  

## 外部設計  
**Point**
* 各ストアには状態を変更するMutatorsカスタムフックと状態を参照するSelectorsカスタムフックを定義する
* exportするのはこれらのカスタムフックに留め、RecoilのAtomは隠蔽する
* exportしたカスタムフックはViewModelでAction/Stateを作成するときに使用する
* SelectorでDomainを利用してビジネスロジックを実装する

```mermaid
classDiagram
    direction RL
    class Store {
        +Mutators...
        +Selectors...
        -Atom
        -AtomFamily
        -Recoil's Selector
    }

    class ViewModel {
        +State
        +Action
    }

    class Domain{
    }

    Store <-- ViewModel
    Domain <-- Store

```

## 内部設計  
**Point**
* AtomFamilyに渡すパラメータIDの管理には配列のAtomを使用する。
* Atomの変更に反応して演繹的に新たな情報を作り出すにはRecoilのSelector,SelectorFamiliyの利用を検討する
* レンダリングを考慮して適宜Familyを利用する

### ViewState.ts
画面構成に関する状態
* Atom
  * isCustomAddRowDialogOpenAtom(bool)
    * カスタム行追加ダイアログが表示されているか？
  * isSidebarOpenAtom(bool)
    * サイドバーが展開されているか？

### PageState.ts
ページ切り替えに関する状態  
ページはサイドバーから選択または追加できる
* Atom 
  * PageId(number[])
    * ページIDリスト、AtomFamilyパラメータ用
  * SelectedPageID(number)
    * 選択中のページID
* AtomFamily
  * PageTitle(String, PateState.PageId)
    * ページタイトル
* Selector
  * DefaultSelectedPageID(String)
    * SelectedPageIDアトムのデフォルトセレクタ
  * PageIDNameMapSelector({pageID, name}[])
    * pageIDとページタイトルのペアのオブジェクトのリスト


### ViewRangeHourState.ts
時間帯表示範囲に関する状態  
選択リスト制御や時間帯計算時に使用する
ページ毎に管理するため基本的にAtomFamilyを使用する。パラメータはPateState.tsのPageIdアトム
* AtomFamily
  * viewRangeHourStartTimeAtom(number, PateState.PageId)
    * 表示範囲の開始時間
  * viewRangeHourEndTimeAtom(number, PateState.PageId)
    * 表示範囲の終端時間
* Selector
  * viewRangeHourSelector(number)
    * 表示範囲の時間を計算する
  * viewRangeHourStartTimeOptionsSelector(string[])
    * 選択できる開始時間のリストを作成する
  * viewRangeHourEndTimeOptionsSelector(String[])
    * 選択できる終端時間のリストを作成する

### TRRowsState.ts
時間帯グラフ1行分の管理、AtomFamilyで複数行管理する
時間帯グラフは分割されることがあるためそれら1つ1つを時間帯バーと呼称する
* Atom
  * outputLayerDefinitionAtom({operandTR1Index: number, operandTR2Index: number, operator: OperatorType, outputTRIndex: number}[])
    * 計算行の計算定義のリスト
* Selector
  * outputLayerDefinitionSelector({operandTR1Index: number, operandTR2Index: number, operator: OperatorType, outputTRIndex: number}[])
    * set時にrowTimeRangeAtomFamilyの再計算を行う
    * TODO: 本来ならここで行追加処理をするべきな気もするが現在はViewModelがMutator経由で行っている
  * rowIDNameSelector( id: number, name: string }[])
    * 行IDと行タイトルのマップ配列
* AtomFamily
  * rowIDsAtom(number[], PateState.PageId)
    * 選択中ページの行IDリスト, AtomFamilyパラメータ用
  * rowTimeRangeAtomFamily(number[], TRRowsState.rowIDsAtom)
    * 時間帯グラフ1行分の時間帯バーの情報
  * rowNameAtomFamily(string, TRRowsState.rowIDsAtom)
    * 行のタイトル
  * rowColorAtomFamily(string, TRRowsState.rowIDsAtom)
    * 行の時間帯バーのカラーコード
  * draggingBarIndexAtomFamily(number, TRRowsState.rowIDsAtom)
    * ドラッグされている行ID
  * draggingBarAtomFamily(boolean, TRRowsState.rowIDsAtom)
    * バーがドラッグ状態か？
  * draggingBarRightAtomFamily(boolean, TRRowsState.rowIDsAtom)
    * バーの右端がドラッグ状態か？
  * draggingBarLeftAtomFamily(boolean, TRRowsState.rowIDsAtom)
    * バーの左端がドラッグ状態か？
  * draggingBarOriginXAtomFamily(number, TRRowsState.rowIDsAtom)
    * 時間帯バーの操作時にドラッグ開始時のX座標
* SelectorFamily
  * **rowTimeRangeSelector(number[], TRRowsState.rowIDsAtom)**
    * set時に計算定義に則って関連するrowTimeRangeAtomFamilyアイテムを再帰的に更新するメイン処理
  * rowNameSelector(string, TRRowsState.rowIDsAtom)
    * 特に処理なし、冗長かもしれないので削除するかもしれない
  * rowColorSelector(string, TRRowsState.rowIDsAtom)
    * get時に計算定義毎にカラーコードを選択する






