# RxSwiftの学習1（RxSwiftの概要について）

## リアクティブプログラミング

通知されてくるデータを受け取るたびに関連したプログラムが反応(リアクション)して処理を行うようにする考え方で宣言型のプログラミングである。

宣言型のプログラミング
```
x = a + b;
```
という式の意味は、`xはaとbの和である`となる。
aとbの値が変化すればxの値も変化する。

時間・イベント・非同期の処理の３要素でプログラムを構成する。

<img width="514" alt="2019-03-05 17 24 46" src="https://user-images.githubusercontent.com/28621480/53796205-ff188a80-3f76-11e9-94c5-387ba61e721f.png">
-  [RxSwiftでiOSアプリ開発～リアクティブプログラミングを導入する](https://codezine.jp/article/detail/11000?p=1)より

### Rxを導入するメリット

- ソースコードの結合度を低くすることができる
- UI別の処理を書けることで、よりインタラクティブに記述できる

IBActionを利用するRxを使わない例
```Swift
class UIButtonViewController: UIViewController {
  
  @IBAction func onPush(_ sender: Any) {
    print("ボタンを押しました")
  }
}
```

IBActionを利用するRxを使用した例
```Swift
class UIButtonRxViewController: UIViewController {

  @IBOutlet weak ver button: UIButton!
  let disposeBag = DisposeBag()

  override func viewDidLoad() {
    super.viewDidLoad()

    button.rx.tap.subscribe(onNext: {_ in
      print("ボタンを押しました")
    }).disposed(by: disposeBag)
  }
}

```
<img width="522" alt="2019-03-05 20 02 53" src="https://user-images.githubusercontent.com/28621480/53801137-b61a0380-3f81-11e9-8cc6-c20468d80843.png">

-  [RxSwiftでiOSアプリ開発～リアクティブプログラミングを導入する](https://codezine.jp/article/detail/11000?p=2)より

#### それぞれの違い

- RxSwiftを使わない例では、画面上のUIとソースコードの処理が1対1で強く結合している。
- RxSwiftを使う例では、画面上のUIと結合するのは、ソースコードのプロバティのみで、UIと処理を分離して管理することが可能


delegateを利用するRxを使わない例

```Swift
class UITextFieldViewContoller: UIViewController {
  @IBOutlet weak var textField1: UITextField!
  @IBOutlet weak var textField2: UITextField!


  // UITextFieldDelegate内で入力欄1と2の処理を定義
  extension UITextFieldViewController: UITextFieldDelegate {
    func textFieldDidBegiEditing(_ testField: UITextField) {
      switch textField {
        case textField1:
          print("入力欄1で入力を開始しました")
        case textField2:
          print("入力欄2で入力を開始しました")  
        default:
        break
      }
    }
  }

}
```

delegateを利用するRxを使用する例
```Swift
class UITextFieldRxViewController: UIViewController {

  @IBOutlet weak var textField1: UITextField!
  @IBOutlet weak var textField2: UITextField!
  let disposeBag = DisposeBag()

  override func viewDidLoad() {
    super.viewDidLoad()

    textField1.rx.controlEvent([UIControlEvents.editingDidBegin]) // 入力欄１に対する処理を定義
      .asDriver().drive(onNext: {_ in
        print("入力欄1で入力を開始しました")  
      }).disposed(by: disposeBag)

    textField2.rx.controlEvent([UIControlEvents.editingDidEnd]) // 入力欄２に対する処理を定義
      .asDriver().drive(onNext:{_ in
        print("入力欄2で入力を開始しました")
        }).disposed(by: disposeBag)  
  }

}

```

#### それぞれの違い

- RxSwiftを利用しない場合は、UIに対応するdelegateのメソッドを呼び出すことで処理を行うため、処理の記述がVCと離れがちになる。また、複数の同UIが存在する場合も、呼び出されるdelegateメソッドは1つなので、delegateメソッド内でどのUIに対する処理か分岐して記述する必要がある。
- RxSwiftを利用すると、各UIの直後にイベント処理を定義することができる。また、UI単位で処理を記述できるため、UIに対する処理か分岐する必要はない。

![2019-03-06 16 09 31](https://user-images.githubusercontent.com/28621480/53862310-49a70f00-402a-11e9-9940-9cf7e6403809.png)

-  [RxSwiftでiOSアプリ開発～リアクティブプログラミングを導入する](https://codezine.jp/article/detail/11000?p=2)より


## iOS開発で利用させることの多いアーキテクチャについて

### MVC

- スマートフォンアプリでは、ViewとControllerがWebアプリの場合より密接な関係にあるため、Controllerに肥大化は避けられない

### MVVM

- ViewとModelの間にViewModelという構造を挟むモデル

MVVMモデルにRxSwiftを採用すると、すべての過程で、イベントから非同期処理の流れを同じように記述できソースコードの管理が非常に楽になるというメリットがある。

#### MVVMモデルの構成要素の役割

- Model: オブジェクトに関する操作
- ViewModel: ModelとViewの橋渡し
- View: UIで発生するイベントの管理/画面上の表示

## 参考サイト

- https://codezine.jp/article/detail/11000
- https://codezine.jp/article/detail/11000?p=2