## 1.TailScaleの公式サイトから、TailScaleをダウンロード
<img width="927" height="685" alt="スクリーンショット 2025-11-02 181121" src="https://github.com/user-attachments/assets/14aa05fb-6a66-4836-8686-1b299f7eb8c8" />
https://tailscale.com/download

## 2. インストーラーを実行する
ダウンロードした「tailscale-setup-XXX.exe」を実行する

## 3. ウィザードに従って進める
Next->Next->Install->Finishを順にクリックする。

<img width="495" height="387" alt="スクリーンショット 2025-10-28 173916" src="https://github.com/user-attachments/assets/3424b708-d03e-44bf-a9da-249479ee2476" />
<img width="495" height="387" alt="スクリーンショット 2025-10-28 173924" src="https://github.com/user-attachments/assets/2262b009-205a-4660-b330-d6081b15077c" />
<img width="495" height="387" alt="スクリーンショット 2025-10-28 173935" src="https://github.com/user-attachments/assets/0ef9422f-79d3-403f-8a25-10643738e9a3" />
<img width="495" height="387" alt="スクリーンショット 2025-10-28 174008" src="https://github.com/user-attachments/assets/0972aef9-a103-41bb-bd26-4ae96c024226" />

## 4.TailScaleを実行する
WindowsのメニューからTailScaleを探して実行する。PC外から使用する時、TailScaleは常に起動しておくこと。
<img width="583" height="96" alt="image" src="https://github.com/user-attachments/assets/b409acd6-f3d4-48ad-aaa9-2835f2e4171f" />

## 5.アカウントを設定する（初回のみ）
"Get Started"->"Sign in to your Network"の順にクリック。ブラウザが開くので、認証に使いたいサービスを選ぶ。

TailScaleのサイトでアカウントを作成してログインすることも出来るが、後ほどリモートの端末からログインする手間を考え、認証サービスの利用を強く推奨する。
<img width="786" height="593" alt="スクリーンショット 2025-10-28 174014" src="https://github.com/user-attachments/assets/e9ecb676-a704-4eae-9b25-e23d3674d241" />
<img width="786" height="593" alt="スクリーンショット 2025-10-28 174021" src="https://github.com/user-attachments/assets/f62e4733-9322-450b-ac9f-2f9032e291e7" />
<img width="619" height="906" alt="image" src="https://github.com/user-attachments/assets/2cbd024a-3bdc-4712-8873-c7e8c37a1f1a" />

アカウントの設定まで終わったら、TailScaleのサイトは閉じておいてよい。

## 6.TailScaleの上の設定
タスクトレイからTailScaleのアイコンを見つけて右クリック、「Connected」になっていることを確認。
<img width="234" height="194" alt="image" src="https://github.com/user-attachments/assets/9c3f2a50-532d-4434-a40f-cef0c7989426" />
<img width="404" height="250" alt="image" src="https://github.com/user-attachments/assets/3c9a92dd-5523-4a77-9f85-7d00c321f486" />

## 7.リモート端末側のTailScaleをインストールする
基本的にはWindows側と同じ設定を行う。ここではAndroidの例を示すが、iOS等でもやることはほぼ同じ。マーケット or サイトからTailScaleを探してダウンロードする。

注意点として、**必ず配布元が「Tailscale.Inc」のものを選ぶこと！**他の配布元の同名アプリがあるが、別サービスや詐欺の可能性が高い。
<img width="720" height="1604" alt="Screenshot_20251102-183127" src="https://github.com/user-attachments/assets/2b0e7c45-3be8-4e7c-8f4a-1ba3ffb42dcb" />

## 8.リモート端末側のTailScaleを起動する
Windows側の設定とほぼ共通なので、共通部分は割愛する。「接続リクエスト」という確認がでるが、「OK」を押す。

<img width="720" height="1604" alt="Screenshot_20251102-183207" src="https://github.com/user-attachments/assets/7a7037dd-8f34-47e2-b98c-9de17032acc0" />

Windows側と同じようにアカウント設定まで終わったら、"Connect" というボタンを押す。次回の起動からはこの画面になる。

<img width="720" height="1604" alt="repaint_Screenshot_20251102-183246" src="https://github.com/user-attachments/assets/321f7c06-72f0-4d41-b4b3-890d5868d326" />

すると、今操作しているリモート端末と、NexusArkを起動したPCのリストが見える。NexusArkを起動したPCの行をタップする。

<img width="720" height="1604" alt="リペイント＿スクリーンショット 2025-11-02 184858" src="https://github.com/user-attachments/assets/a2045833-130a-4de3-9113-3f058bde3218" />

"IPv4"とある列の右側のコピーボタンを押し、IPアドレスをコピーする。

<img width="720" height="1604" alt="リペイント_Screenshot_20251102-183352" src="https://github.com/user-attachments/assets/cf084134-51c7-47a6-9e18-c3dd137d02b6" />

## 9. リモート端末のブラウザを開く

リモート端末のブラウザを開き、アドレスバーをクリックする。

先ほどコピーしたIPアドレスをアドレスバーに張り付け、その後ろに":7860"と入力、このURLのサイトを開く。すると、NexusArkの画面が表示される。

## 10. リモート端末のTailScaleで切断する
リモート端末側のTailScaleを起動し、"Connected"と出ているスライドボタンをタップし、"Not Connected"に変える。

**※この処理をしないと、リモート端末はずっとNexusArkネットワークが接続したままになる！無駄な通信費用が発生するので、NexusArkとの会話が終わったら必ず切断すること！**


[[ホームへ戻る|Home]]