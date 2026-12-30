# 34 free VRM animations for SillyTavern, one for every feeling

![A 3D character for each of the 28 feelings: admiration, amusement, anger, annoyance, approval, caring, confusion, curiosity, desire, disappointment, disapproval, disgust, embarrassment, excitement, fear, gratitude, grief, joy, love, nervousness, neutral, optimism, pride, realization, relief, remorse, sadness and surprise](images/feelings.jpg)

SillyTavern reads one of 28 feelings in each reply, and its [VRM extension](https://github.com/SillyTavern/Extension-VRM) plays the animation with that feeling's name. These are all 28 as `.vrma` files with the names it looks for, plus answers to a click on the head, a hand, a leg or a foot. Copy one folder, press reset once, and your 3D character reacts to the chat.

Free for any use, without credit (CC0). **[See every one of them move](https://founden-bot.github.io/sillytavern-vrm-animations/)** in your browser.

[中文](#中文) ・ [日本語](#日本語)

## Put them in SillyTavern

1. In the extensions panel, open **Download Extensions & Assets** and install **VRM**.
2. Copy your character's `.vrm` into `data/default-user/assets/vrm/model`.
3. Download **[almighty-vrm-feelings.zip](https://github.com/founden-bot/sillytavern-vrm-animations/raw/main/almighty-vrm-feelings.zip)** (1.8 MB), unpack it and copy the folder `animation` into `data/default-user/assets/vrm`.
4. In the VRM settings, turn the extension on, choose your character and its model, and press the **reset** button beside the model. Every feeling then finds its animation by its name.
5. Turn on **Character Expressions**, so that SillyTavern reads the feeling in each reply. Without it, the character stands and breathes.

`default-user` is the user SillyTavern starts with. If you made another, use that name.

## The animations

| File | What it does | Length |
|---|---|---|
| [`admiration.vrma`](animation/admiration.vrma) | Claps | 1.5 s |
| [`amusement.vrma`](animation/amusement.vrma) | Laughs behind one hand | 3.8 s |
| [`anger.vrma`](animation/anger.vrma) | Throws both fists down and glares | 3.4 s |
| [`annoyance.vrma`](animation/annoyance.vrma) | Folds the arms | 2.5 s |
| [`approval.vrma`](animation/approval.vrma) | Nods | 2.5 s |
| [`caring.vrma`](animation/caring.vrma) | Hand on the heart, the other reaching out | 4.2 s |
| [`confusion.vrma`](animation/confusion.vrma) | Shrugs, head tilted to one side and the other | 3.6 s |
| [`curiosity.vrma`](animation/curiosity.vrma) | Hand at the chin, leans in for a closer look | 4 s |
| [`desire.vrma`](animation/desire.vrma) | Hands together, sways hopefully | 4 s |
| [`disappointment.vrma`](animation/disappointment.vrma) | Breathes in, then sinks | 4.4 s |
| [`disapproval.vrma`](animation/disapproval.vrma) | Shakes the head | 2.5 s |
| [`disgust.vrma`](animation/disgust.vrma) | Turns away behind raised hands | 3.6 s |
| [`embarrassment.vrma`](animation/embarrassment.vrma) | Turns shyly, eyes on the floor | 4.4 s |
| [`excitement.vrma`](animation/excitement.vrma) | Fists up, bouncing | 3.2 s |
| [`fear.vrma`](animation/fear.vrma) | Flinches and pulls the arms in | 3.8 s |
| [`gratitude.vrma`](animation/gratitude.vrma) | Bows | 3.8 s |
| [`grief.vrma`](animation/grief.vrma) | Sinks into both hands | 5.4 s |
| [`joy.vrma`](animation/joy.vrma) | Cheers with both arms up | 1.6 s |
| [`love.vrma`](animation/love.vrma) | Hands on the heart, swaying | 4.4 s |
| [`nervousness.vrma`](animation/nervousness.vrma) | Fidgets with the hands and looks around | 4.4 s |
| [`optimism.vrma`](animation/optimism.vrma) | One fist up: we can do this | 3.2 s |
| [`pride.vrma`](animation/pride.vrma) | Hands on the hips, chest out | 4.2 s |
| [`realization.vrma`](animation/realization.vrma) | A finger up: got it | 3.4 s |
| [`relief.vrma`](animation/relief.vrma) | Lets out a long breath | 4.4 s |
| [`remorse.vrma`](animation/remorse.vrma) | A deep, slow bow | 5 s |
| [`sadness.vrma`](animation/sadness.vrma) | Head down, shoulders low | 5 s |
| [`surprise.vrma`](animation/surprise.vrma) | Jumps, hands up | 3 s |
| [`neutral1.vrma`](animation/neutral1.vrma) | Stands and breathes | 2.5 s |
| [`neutral2.vrma`](animation/neutral2.vrma) | Stands with a hand on the hip, listening | 1.6 s |
| [`neutral3.vrma`](animation/neutral3.vrma) | Shifts the weight, looks around | 5 s |
| [`hitarea_head.vrma`](animation/hitarea_head.vrma) | Head touched: ducks and shakes it shyly | 3 s |
| [`hitarea_hands.vrma`](animation/hitarea_hands.vrma) | Hand touched: waves hello | 4.9 s |
| [`hitarea_leg.vrma`](animation/hitarea_leg.vrma) | Leg touched: leans down to look | 2.8 s |
| [`hitarea_foot.vrma`](animation/hitarea_foot.vrma) | Foot touched: hops back | 2.6 s |

Every one begins and ends standing still, so the extension's short fade between two files does not show. `neutral` comes three times: files that differ only in their number are one group, and the extension picks one of them each time.

[`animations.json`](animations.json) lists them for programs.

## Three whole dances, with their songs

![Five original idols in white stage dresses doing the same dance step side by side](images/dances.jpg)

The same dance in every format: `.vrma` for VRM apps and three.js, and a zip with the MikuMikuDance motion, its camera, its lip sync, the song as `.wav` and the `.vrma`. The songs are ours too, so the whole of it is free for any use, without credit.

| Dance | Tempo | Length | VRM animation | Everything |
|---|---|---|---|---|
| **First Step** | 128 BPM | 43 s | [first-step.vrma](dances/first-step.vrma) | [first-step.zip](https://github.com/founden-bot/sillytavern-vrm-animations/raw/main/dances/first-step.zip) (8 MB) |
| **Sunday Walk** | 104 BPM | 43 s | [sunday-walk.vrma](dances/sunday-walk.vrma) | [sunday-walk.zip](https://github.com/founden-bot/sillytavern-vrm-animations/raw/main/dances/sunday-walk.zip) (8 MB) |
| **Run Run Run** | 150 BPM | 40 s | [run-run-run.vrma](dances/run-run-run.vrma) | [run-run-run.zip](https://github.com/founden-bot/sillytavern-vrm-animations/raw/main/dances/run-run-run.zip) (7 MB) |

- **MikuMikuDance:** drag the `.vmd` files from the zip onto your model and the camera, then load the `.wav`.
- **Mate Engine (X4 or newer):** Mods, Load Mod, and choose the dance `.vmd`. Keep the files of the zip in one folder.
- **For your own song:** this free [dance maker](https://almighty.you/mmd-dance-maker) finds the beat of any song and writes a dance to it in the browser, as `.vmd` and `.vrma`. The song is not uploaded.

## In other apps

The files are VRM Animation (`VRMC_vrm_animation` 1.0), the format of the VRM standard, and play in apps that read `.vrma`.

**[AITuberKit](https://github.com/tegnike/aituber-kit)** plays one file while the character waits: put `neutral1.vrma` in place of `public/idle_loop.vrma`, under that name.

In three.js, with [@pixiv/three-vrm-animation](https://www.npmjs.com/package/@pixiv/three-vrm-animation) and a character you loaded as `vrm`:

```js
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
import { VRMAnimationLoaderPlugin, createVRMAnimationClip } from "@pixiv/three-vrm-animation";

const loader = new GLTFLoader();
loader.register((parser) => new VRMAnimationLoaderPlugin(parser));

const url = "https://raw.githubusercontent.com/founden-bot/sillytavern-vrm-animations/main/animation/joy.vrma";
const { userData } = await loader.loadAsync(url);
const mixer = new THREE.AnimationMixer(vrm.scene);
mixer.clipAction(createVRMAnimationClip(userData.vrmAnimations[0], vrm)).play();
```

[`docs/index.html`](docs/index.html) is a whole page that does this for every feeling, with the change of face and the way back to standing.

## A character to go with them

- **Free:** [five original characters](https://github.com/founden-bot/free-vrm-avatars) as `.vrm`, all tested with the extension's own code.
- **Your own:** [turn a character card or any picture into a VRM](https://almighty.you/sillytavern-vrm). It talks, blinks and moves, takes about 3 minutes, and costs $5, which you pay only if you keep it after seeing it in 3D. This is our own service.
- **By hand:** [VRoid Studio](https://vroid.com/en/studio) is free. Export the character as `.vrm`.

## When a VRM does not open

If the browser's console says `removeUnnecessaryVertices: InterleavedBufferAttribute is not supported`, the file stores its shape in an order the extension cannot read yet. Save it once more with this free [VRM version converter](https://almighty.you/vrm-version-converter). It runs in your browser and uploads nothing.

## 中文

34 个免费的 VRM 动作，对应 SillyTavern（酒馆）能识别的 28 种情绪，再加上点击头、手、腿、脚时的反应。文件是 `.vrma` 格式，名字就是 VRM 扩展要找的名字。

1. 在扩展面板里打开 Download Extensions & Assets，安装 VRM。
2. 把角色的 `.vrm` 复制到 `data/default-user/assets/vrm/model`。
3. 下载 [almighty-vrm-feelings.zip](https://github.com/founden-bot/sillytavern-vrm-animations/raw/main/almighty-vrm-feelings.zip)，解压后把 `animation` 文件夹复制到 `data/default-user/assets/vrm`。
4. 在 VRM 设置里启用扩展，选择角色和模型，再按模型旁边的重置按钮。
5. 启用 Character Expressions，让 SillyTavern 识别每条回复里的情绪。

另有[三支带歌曲的完整舞蹈](#three-whole-dances-with-their-songs)，包含 MikuMikuDance 用的 .vmd（动作、镜头、口型）和 .vrma。

可用于任何用途，无需署名（CC0）。[在浏览器里看每个动作](https://founden-bot.github.io/sillytavern-vrm-animations/)，或者[把角色卡做成 3D 身体](https://almighty.you/zh/sillytavern-vrm)。

## 日本語

SillyTavernが返信から読み取る28の感情に合わせた、無料のVRMアニメーション34個です。頭、手、足をクリックしたときの反応も入っています。形式は`.vrma`で、VRM拡張機能が探す名前になっています。

1. 拡張機能パネルの「Download Extensions & Assets」で「VRM」を入れます。
2. キャラクターの`.vrm`を`data/default-user/assets/vrm/model`に入れます。
3. [almighty-vrm-feelings.zip](https://github.com/founden-bot/sillytavern-vrm-animations/raw/main/almighty-vrm-feelings.zip)を展開し、`animation`フォルダを`data/default-user/assets/vrm`に入れます。
4. VRMの設定で拡張機能をオンにし、キャラクターとモデルを選んで、モデルの横のリセットボタンを押します。
5. 「Character Expressions」をオンにすると、返信ごとに感情が読み取られます。

[曲付きのダンス3本](#three-whole-dances-with-their-songs)も入っています。MikuMikuDance用の.vmd（ダンス、カメラ、口パク）と.vrmaのセットです。[好きな曲からダンスを自動で作る](https://almighty.you/ja/mmd-dance-maker)こともできます。

用途は自由で、クレジットも不要です（CC0）。[ブラウザで動きを見る](https://founden-bot.github.io/sillytavern-vrm-animations/)・[キャラクターカードから3Dの体を作る](https://almighty.you/ja/sillytavern-vrm)

## Terms

CC0 1.0, for the animations, the dances and their songs: use, change and share them, in paid work too, without credit. The full text is in [LICENSE](LICENSE). Some are made on animations that are CC0 themselves, by [Quaternius](https://quaternius.com) and [Mesh2Motion](https://mesh2motion.org).

Made by [Almighty](https://almighty.you), which turns pictures into 3D characters. Not affiliated with SillyTavern.

Is a movement wrong on your character? Open an issue here with the name of the file, or write to hello@almighty.you.

## Create Custom Rigged VRM Avatars (See-It-First)

- **Single Rigged VRM 1.0 / 0.x Avatar ($5):** Inspect spinning and animated in 3D with 52 ARKit blendshapes before paying at [almighty.you/image-to-vrm](https://almighty.you/image-to-vrm?utm_source=github&utm_campaign=vtuber_dec30).
- **Multi-Character Casts & Monthly Plans:** **4 for $15** ($3.75 each), **10 for $30** ($3.00 each), or **$9/mo Characters Monthly** (2 rigged characters/month) plus **$2 first Studio models** and **$15 Maker 10-model packs** at [almighty.you/pricing](https://almighty.you/pricing?utm_source=github&utm_campaign=vtuber_dec30).
