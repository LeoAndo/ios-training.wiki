# Q1: 実機のiPhoneにアプリをインストールしたところ以下のようなエラーが発生する (ビルドは成功)


<img width="431" alt="スクリーンショット 2022-04-24 12 58 21" src="https://user-images.githubusercontent.com/16476224/164955920-f9bf5123-a1b4-422b-8cb1-ac5ceb0b8a88.png">

検証環境:<br>
```
iOS 15.4
Xcode 13.2.1
```

## 対処方法:  使っているXcodeのバージョンがi PhoneのOSバージョンに対応しているか確認し、対応してなければXcodeをバージョンアップする

[サポートページ](https://developer.apple.com/jp/support/xcode/)にアクセスして、Xcodeの対応状況を確認します。<br>
今回の例だと、Xcode 13.3にアップデートする必要があります。<br>

<img width="1050" alt="スクリーンショット 2022-04-24 13 03 09" src="https://user-images.githubusercontent.com/16476224/164956096-29a458d4-1bb8-41d8-8edf-27ebb6a1c531.png">

