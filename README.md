# OKAERI 🏠

**A room where your Muse waits for you.**

*Okaeri* is what people in Japan say to someone who has just come home: "Welcome back."
OKAERI is an unofficial Android companion app that gives your own Muse a voice, a look and a little room to wait in.

[日本語](#日本語)

![OKAERI: a small 3D room with a Muse saying "Welcome back!"](images/okaeri.png)

### It starts with “Look at this!”

**Show your Muse photos, files and links while you talk.** Snap the inside of your fridge and ask what you could cook, or send an article and ask what it thinks. Pictures and files your Muse sends appear right on the call screen.

![A call on a tablet: a photo of a plant shown to the Muse, its answer, and a picture it sent back](images/tablet-call.png)

### It knows your voice

**OKAERI learns your voice and tells you apart from other people.** When your Muse joins a chat with family or friends, it hears your words and theirs separately. Your voice is recognized on the device.

![A call on a tablet: what two other people said, what you said and the Muse's answer, in separate bubbles](images/tablet-group.png)

| Chat | Stand mode | Your room |
|:---:|:---:|:---:|
| <img src="images/phone-chat.png" width="240" alt="Chat screen"> | <img src="images/phone-stand.png" width="240" alt="Stand mode with the Muse in the middle"> | <img src="images/phone-room.png" width="240" alt="A 3D room and the call level"> |

<sub>Screenshots are from the built-in demo mode. The calls are staged examples.</sub>

## What it does

- **Talk with the Muse you already know.** Calls continue the same chat, so your Muse keeps its memory and its way of speaking.
- **Choose its voice.** Several kinds of voices run on the phone itself: nonkiTTS, Phonon and Zonos3, plus Irodori-TTS and Chibi-TTS for Japanese. You can also use your own TTS server or Muse's own voice.
- **Make a voice of your own.** With Zonos3, mix two voices and adjust things like age and brightness.
- **React with emoji.** Your reactions reach your Muse, and its reactions show up on your messages.
- **Use it in English or Japanese.** The screens, calls, voices and wake name work in both.
- **Call it by name.** Say its name and a call starts. The wake word is recognized on the device.
- **Be welcomed back.** It notices that you are back on your home Wi-Fi, or near a tablet you leave at home. This is optional.
- **Grow a 3D room together.** The more you talk, the more presents arrive, with furniture that matches what you talked about. Your Muse can design the room itself.
- **Try it without a Muse.** A demo mode needs no pairing.

## How it connects

- OKAERI pairs as a Muse gadget. Its connection code is a Kotlin rewrite based on the [Muse Gadget SDK](https://github.com/meta/muse-gadget-sdk) (Apache-2.0).
- **No SDK token is embedded.** Each user enters their own token and pairs only with their own Muse.
- Credentials are encrypted with Android Keystore and stay on the device.
- There are no ads and no analytics SDKs. See the [privacy policy](https://lab.sa-sa.ink/okaeri/en/privacy/).

Built with Kotlin, Jetpack Compose and three.js. Made for Android 8.0 and later.

## Built on

| Project | By | License |
|---|---|---|
| Muse Gadget SDK | Meta Platforms | Apache-2.0 |
| Irodori-TTS v5, Semantic-DACVAE | Aratako | MIT |
| irodori-cpu | Sakasegawa | Apache-2.0 |
| speech.cpp | Sakasegawa | MIT |
| Chibi-TTS, chibi-yomi | Simulacra | Apache-2.0 |
| nonkiTTS, sanoTTS-jp | kabayan, ayutaz | MIT |
| Phonon 31M | Gradium | Apache-2.0 |
| ZONOS3-Mini | Zyphra | Apache-2.0, MIT |
| ggml | The ggml authors | MIT |
| Open JTalk | HTS Working Group | BSD-3-Clause |
| Vosk and its small Japanese and English models | Alpha Cephei | Apache-2.0 |
| 3D-Speaker CAM++ (via sherpa-onnx) | Alibaba DAMO Academy, k2-fsa | Apache-2.0 |
| chibi-asr-v2, chibi-runtime | Simulacra | Apache-2.0 |
| tinyasr | dkaraush | Apache-2.0 |
| Silero VAD | Silero Team | MIT |
| ONNX Runtime | Microsoft | MIT |
| three.js | three.js authors | MIT |

The app itself lists every library it uses, with the license texts.

## Status

**A working prototype, tested only on my own phone and tablet.** It is not released yet, and there is nothing to download here. This repository only introduces the project; it does not contain the source code.

I would like to share OKAERI on Google Play. First I am asking Meta whether the SDK Token Terms allow it: [meta/muse-gadget-sdk#1024](https://github.com/meta/muse-gadget-sdk/issues/1024).

More about the app: https://lab.sa-sa.ink/okaeri/en/

---

## 日本語

![OKAERI の小さなお部屋](images/okaeri-ja.png)

**「Museの待つ部屋に、帰りませんか？」**

OKAERI は、自分の Muse と暮らすための非公式 Android アプリです。

### 「これ見て！」から、話がはじまる

通話しながら、写真もファイルも URL も見せられます。Muse から届いた絵やファイルも、通話画面でそのまま見られます。冷蔵庫の中を撮って、何を作れるか相談する。気になった記事を送って、感想を聞く。言葉で説明しにくいものも、見せれば、そこから話せます。

![タブレットの通話画面。見せた植物の写真、Muse の返事、届いた絵](images/tablet-call-ja.png)

### あなたの声を覚えて、聞き分ける

家族や友だちとのおしゃべりに Muse が加わっても、あなたの言葉とほかの人の言葉を、分けて受け取ります。声の聞き分けは、端末の中だけで行います。

![タブレットの通話画面。ほかの人の言葉と自分の言葉、Muse の返事が、別々の吹き出しで並んでいます](images/tablet-group-ja.png)

### ほかにできること

- **いつもの Muse と通話**：ふだんのチャットの続きとして話せるので、記憶も口調もそのままです。
- **好きな声**：端末の中で動く nonkiTTS・Irodori-TTS・Chibi-TTS・Zonos3・Phonon（英語）、自分の音声サーバー、Muse の公式の声から選べます。Zonos3 では、2つの声を混ぜて自分だけの声も作れます。
- **絵文字でリアクション**：付けたリアクションは Muse に伝わり、Muse からのリアクションも吹き出しに付きます。
- **日本語と英語に対応**：画面も、通話も、声も、名前の呼びかけも、どちらの言葉でも使えます。
- **名前を呼ぶと通話開始**：呼びかけの聞き取りは、端末の中だけで行います。
- **帰ってきたら「おかえり」**：家の Wi-Fi に戻ったときや、家に置いた端末の近くに戻ったときに声をかけます（オンにした場合だけ）。
- **話すほど育つ 3D のお部屋**：話した内容に合わせた家具が、包みに入って届きます。部屋を Muse に考えてもらうこともできます。
- **デモモード**：Muse がなくても試せます。

SDK トークンは埋め込んでいません。使う人が自分のトークンを入れ、自分の Muse とだけつなぎます。

**まだ公開していません。** Google Play で公開してよいかを、Meta に[質問しています](https://github.com/meta/muse-gadget-sdk/issues/1024)。このリポジトリは紹介用で、ソースコードやアプリ本体は入っていません。

くわしくは[紹介ページ](https://lab.sa-sa.ink/okaeri/)へ。

---

<sub>OKAERI is a personal project. It is not made, endorsed or sponsored by Meta. Text and images © 2026 SASA Lab.</sub>
