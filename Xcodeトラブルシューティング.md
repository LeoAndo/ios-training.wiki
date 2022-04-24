# Q1: 実機のiPhoneにアプリをインストールしたところ以下のようなエラーが発生する (ビルドは成功)


<img width="431" alt="スクリーンショット 2022-04-24 12 58 21" src="https://user-images.githubusercontent.com/16476224/164955920-f9bf5123-a1b4-422b-8cb1-ac5ceb0b8a88.png">

検証環境:<br>
```
iOS 15.4
Xcode 13.2.1
macOS 11.5.2
```

## A1: 使っているXcodeのバージョンがi PhoneのOSバージョンに対応しているか確認し、対応してなければXcodeをバージョンアップする

[サポートページ](https://developer.apple.com/jp/support/xcode/)にアクセスして、Xcodeの対応状況を確認します。<br>
今回の例だと、Xcode 13.3にアップデートする必要があります。<br>

<img width="1050" alt="スクリーンショット 2022-04-24 13 03 09" src="https://user-images.githubusercontent.com/16476224/164956096-29a458d4-1bb8-41d8-8edf-27ebb6a1c531.png">

Xcode 13.3を使用するには、macOS 12以降のバージョンでにする必要があります。必要に応じてmacOSのアップデートを行う。<br>
<img width="448" alt="スクリーンショット 2022-04-24 13 40 00" src="https://user-images.githubusercontent.com/16476224/164956934-cbcc90c1-06d7-4850-9b8a-318160d93c16.png">

