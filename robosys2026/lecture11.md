---
marp: true
---
<!--
style: |
  section {
    line-height: 1.15;
  }
-->

<!-- footer: "ロボットシステム学第11回" -->

# ロボットシステム学

## 第11回: Pythonのクラスとオブジェクト

鈴木 太郎（千葉工業大学）

<span style="font-size:70%">オリジナル: 上田 隆一（千葉工業大学）[ロボットシステム学 2025](https://github.com/ryuichiueda/slides_marp/tree/master/robosys2025) を改変</span>

<br />

<span style="font-size:70%">This work is licensed under a </span>[<span style="font-size:70%">Creative Commons Attribution-ShareAlike 4.0 International License</span>](https://creativecommons.org/licenses/by-sa/4.0/).
![](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)

---

<!-- paginate: true -->

## 今日やること

- 作ってきたROS 2のパッケージのコードをクラスで整理
    1. オブジェクトとクラスの説明
    2. クラスの作成（`talker.py`の書き換え）
    3. まとめ

---

## 1. オブジェクトとクラス

---

### Pythonのオブジェクト

- ドットをつけると持っている変数や関数が使える
    - 例:
        - `msg.data = n`
        - `pub.publish(msg)`
    - オブジェクトの持っている変数や関数（メソッド）は、まとめて<span style="color:red">属性</span>（attribute）と呼ばれる<br />　
- ひとつのオブジェクトで関連する属性をまとめて管理可能
    - ROS 2のノードと同様、機能をうまく切り分けていくと分かりやすいソフトウェアに

---

### オブジェクトの作り方

- クラスを使ってオブジェクトを作る
    - 例: `node = Node("talker")`
        - `Node`という<span style="color:red">クラス</span>にオブジェクトの定義が書いてあって、それにしたがって`node`オブジェクトができる
        - C言語の「`struct 構造体の名前 変数の名前;`」に相当
        - カッコの中の文字列`"talker"`は、オブジェクトの初期化のときに渡す引数<br />　
- 注意
    - うまくクラスを使えるようになるには豊富な経験が必要
    - 人のコードを使うときに、どういう属性のまとめ方をしているか観察を

---

## 2. クラスの作成

- `talker.py`をクラスを使った記述に変更
    - 第10回の続き（`lesson10`ブランチ）で作業
    - `~/ros2_ws/src/mypkg/mypkg/talker.py`を編集
    ```bash
    $ cd ~/ros2_ws/src/mypkg
    $ git branch          #* lesson10 と表示されればOK
    ```

---

### クラスの作成と初期化（その1）

- `Talker`というクラスを作成し、パブリッシャと変数を属性として持たせる
    ```python
    import rclpy
    from rclpy.node import Node
    from std_msgs.msg import Int16


    class Talker(Node):                #変更: Nodeクラスの機能を受け継いだクラスを作成
        def __init__(self):            #オブジェクトができたときに呼ばれる
            super().__init__("talker") #Nodeのオブジェクトとしての初期化
            self.pub = self.create_publisher(Int16, "countup", 10)
            self.create_timer(0.5, self.cb)
            self.n = 0
    ```
    - `self`: オブジェクト自身のこと
    - `self.pub`、`self.n`: オブジェクトに持たせたパブリッシャと変数
    - `rclpy.init()`、`node = ...`、`pub = ...`、`n = 0`の行は消す

---

### クラスの作成と初期化（その2）

- コールバック関数をメソッドにし、`main`で`Talker`のオブジェクトを作成
    ```python
        def cb(self):             #変更: コールバックをメソッドに（classの中に書く）
            msg = Int16()
            msg.data = self.n     #変更: 属性には必ずselfをつける
            self.pub.publish(msg) #変更
            self.n += 1           #変更: global nは不要


    def main():
        rclpy.init()              #変更: ここで初期化
        node = Talker()           #変更: Talkerのオブジェクトを作成
        rclpy.spin(node)          #あとは__init__が呼ばれてすべてが動き出す
    ```

---

### 動作確認

- ビルドして実行（`Listen: 数字`と表示されればOK）
    ```bash
    $ cd ~/ros2_ws        #必ず~/ros2_wsで
    $ colcon build
    $ source ~/.bashrc
    $ ros2 launch mypkg talk_listen.launch.py
    ```
- 第10回のテストも通ることを確認
    ```bash
    $ bash ~/ros2_ws/src/mypkg/test/test.bash
    $ echo $?             #0と表示されればOK
    ```
- コミットしてpush（GitHubの「Actions」タブで<span style="color:green">$\checkmark$</span>を確認）
    ```bash
    $ cd ~/ros2_ws/src/mypkg
    $ git add -A
    $ git commit -m "Use class in talker"
    $ git push
    ```

---

## 課題

- `listener.py`もクラスを使って書いてみましょう
    - 書き換えたらテストを通してpush

---

## 3. まとめ

- Pythonのクラスを作成
    - クラスの中にパブリッシャの機能を整理して実装
- 今後は「構造」に注目してプログラミングを！
