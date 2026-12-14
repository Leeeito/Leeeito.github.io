# ハクメイの栞 / NPRToonRenderer　プログラムの工夫と検証

2026年12月14日更新。タイトル演出は12月12日版、後半の描画基盤のコード例とGPU計測は11月19日掲載時のものです。

[実機映像と場面別の再生](https://leeeito.github.io/works/nprtoonrenderer/#hakumei-film)

## 写真に残る雪、手のひらで消える雪

冒頭は雪の降る林道を映します。5秒で景色を写真に閉じ込め、澪が歩き始める11.85秒から90秒のループに入ります。36.6秒に手のひらに落ちた雪は39.1秒までに溶けます。公開映像は導入を含む最初の90秒です。実機では2周目から撮影の導入を繰り返しません。

時間の定義は `src/Game/Cinematics/titleFilm.h` にまとめました。撮影には `titlePhone.cpp` の `TitlePhone::Capture` を使います。GPU上でシーンをコピーし、写真に写った雪だけを止めます。

### 一枚の写真から、澪の肩越しへ

実際に降っている雪の位置を、そのままスマホの写真に残したい。開始5秒で描画結果をGPU上のテクスチャにコピーし、スマホに表示します。カメラは画面の正面から肩越しへ、4つの制御点で定めた三次ベジェ曲線に沿って引きます。スマホの中の雪だけが止まり、その周りでは雪が降り続けます。

`src/Game/Cinematics/titleFilm.cpp / Bezier / Shot`

```cpp
XMFLOAT3 Bezier(XMFLOAT3 a,XMFLOAT3 b,XMFLOAT3 c,XMFLOAT3 d,float t){
    return Mix(Mix(Mix(a,b,t),Mix(b,c,t),t),Mix(Mix(b,c,t),Mix(c,d,t),t),t);
}
```

```cpp
f.eye=Bezier(start,nearGlass,Offset(actor,1.23f,1.79f,-.41f),shoulder,t);
auto focus=Offset(actor,.14f,1.37f,.60f);
f.target=Mix(phone.center,focus,t);f.up=Mix(phone.up,{0,1,0},t);
```

Mix は2点の線形補間です。制御点の間を3段階で補間し、カメラ位置を求めます。注視点も同時に手元から進行方向へ移します。

### 一粒の雪を、動く手のひらに合わせる

肩から手首までの距離と腕の長さから、余弦定理で肘の位置を求めます。腕のポーズを決めた後で手のひらの位置をワールド座標に変換し、その位置に雪を落とします。手を上げる動きに合わせて、雪の着地点もついてきます。

### 歩みに少し遅れて揺れる毛先

髪の揺れを大きくすると、着地のたびに短い前髪まで細かく震えました。首の上に置いた基準点の位置を2段階で平滑化し、ばねに渡す加速度を求めます。上下方向の入力は1割に抑え、根元から毛先に向かって慣性を強めました。歩行中の横揺れは約0.9 pxから約5.2 pxへ。頭の動きを差し引くため、ばねを切ったときとの位置の差を測りました。

`src/Engine/Graphics/Model/modelReferenceSecondary.inl / HairMotion`

```cpp
const float k=-std::expm1(-13.f*dt);
const auto d1=Sub(anchor,hairAnchorFast),d2=Sub(hairAnchorFast,hairAnchorSlow);
const float rate=k/dt;
auto accel=Mul(Sub(d1,d2),rate*rate);
hairAnchorFast=Add(hairAnchorFast,Mul(d1,k));
hairAnchorSlow=Add(hairAnchorSlow,Mul(Sub(hairAnchorFast,hairAnchorSlow),k));
// Reject most of the vertical foot-strike impulse. Soft-limit sudden
// turns so they cannot throw the short face guides against their stops.
accel.y*=.10f;
```

1080pで18〜20.5秒を比較。物理更新は60 Hz、記録は30 fps。髪の25,670頂点それぞれで画面上の左右の振れ幅を求め、その95パーセンタイルを比較しました。

### 反射の動きで、雪解け水の流れを見せる

雪と空の色が近く、水の表面が凍って見えました。異なる方向の波を重ね、高さを求めた式を微分して水面の傾きを計算します。反射には画面内の景色を使い、画面外は空のキューブマップで補います。波の山を追って光が動きます。岸や川底の石は動かさず、泡を下流に流して水の向きを見せました。

`shader/Environment/titleMeltwater.hlsl / StreamWave`

```hlsl
float3 StreamWave(float2 uv,float t){
    // Derive the reflection normal from exactly the height used by MeltVS.
    float2 a=float2(3.8,8.2),b=float2(-7.2,14.8);
    float2 phase=float2(dot(uv,a),dot(uv,b))+float2(a.y*currentSpeed,b.y*.94)*t;
    float2 amplitudes=float2(.0078,.0038);
    float2 derivative=amplitudes*cos(phase);
    return float3(a*derivative.x+b*derivative.y,dot(amplitudes,sin(phase)));
}
```

戻り値の xy が傾き、z が高さです。高さの sin と傾きの cos に同じ位相を使うことで、形状と反射の動きがそろいます。

### 接地と足跡のずれを確かめる

靴底の頂点から輪郭を求め、足裏の位置と向きに合わせて雪面をへこませます。歩行速度を積分した移動距離と足を運ぶペースを同期させ、タイトル収録時に蹴り出し直前を除く支持中の足と足跡の水平ずれを測りました。最大約2.9 mmはこの収録での値です。

- `src/Engine/Graphics/Model/modelSoles.inl` の `InitializeSoles` で靴底の凸包を取得
- `src/Game/Effects/snowFootprints.cpp` の `SignedDistance` で足跡の縁からの距離を計算
- `src/Game/Characters/playerTitlePose.cpp` の `PoseForTitle` で歩行に合わせて姿勢を更新

## 描画基盤

シーンの色は線形HDRのRGBA16Fで保持します。雪の明部や空の光を計算した後、`ToneMapHDR` で表示範囲に収め、最終的にはRGBA8のSDRで出力します。通常のリリース版では編集UIを非表示にし、開発中はImGuiで画角や材質、描画負荷を確認します。

## 光の成分ごとに、NPRとPBRを混ぜる

**課題**：単純な切り替えでは、顔・服・背景の見え方を同時に調整しづらい。

**実装**：共通の設定を定数バッファb10で渡し、拡散反射と鏡面反射をそれぞれ補間します。物体の種類別に割合を上書きし、NPR専用のリムなどはPBR側へ近づくほど弱めます。

**効果**：全体の絵柄を1本のスライダーで変えながら、材質ごとの差と個別調整を残せます。

参照：`shader/Environment/worldMaterial.hlsli / WorldLight`

```hlsl
float diffuse=lerp(lerp(LookNpr.z,1,ramp),saturate(nl),mix);
float visibility=lerp(lerp(.35,1,1-shadow),1-shadow,mix);
float3 diffuseTerm=(1-f)*(1-metal)*base*diffuse*tint*LookComponents.x;
float toonLobe=smoothstep(.65,.78,pow(saturate(dot(n,h)),lerp(100,4,rough)))*saturate(nl);
float3 specular=lerp(f*toonLobe,LookGGX(n,v,l,rough,f0)*LookPi,mix)*LookComponents.y;
return (diffuseTerm+specular)*visibility;
```

実コード抜粋。mixが融合率、roughが粗さ、metalが金属度。色は線形空間で計算します。

## 同じモデルを、材質とLODごとにまとめて描く

**課題**：樹木や草花を1個ずつ描くと、配置数に合わせてCPUの描画命令が増える。

**実装**：空間クラスターで候補を絞り、見えるインスタンスをシェーダー割り当てと詳細／遠景モデルで分類。共通メッシュとインスタンス用バッファを使ってまとめて描きます。

**効果**：種類ごとの見た目を変えてもインスタンシングを維持できます。描画回数は物体数ではなく、モデルのサブセットとグループ数に依存します。

参照：`src/Game/World/natureAssets.cpp / NatureAssets::Draw`

```cpp
if(reason!=VisibilityDebug::Reason::Submitted)return;
auto mode=shadow?SceneMaterials::Shader::Inherit:SceneMaterials::Resolve(b.handles[index]);
r.shaderInstances[size_t(mode)+(proxy?SceneMaterials::ShaderCount:0)].push_back(i);
```

別位置の抜粋：

```cpp
ctx->DrawIndexedInstanced(sub.IndexNum,count,sub.StartIndex,0,0);
```

実コードの分類部分と、別位置にある描画呼び出しを抜粋。proxyは遠景モデルの判定です。

## GPUが読み終わるまで、資源を解放しない

**課題**：CPUが地形を読み替えても、GPUは前のフレームのデータを使用している可能性がある。

**実装**：3組のフレーム資源とフェンスを使い、描画に使ったリソースの参照を保持。同じ組を再利用するときに完了を確認してから、保持参照や転送領域をリセットします。PSOは設定の組み合わせでキャッシュします。

**効果**：ストリーミングや設定変更を、実行中のGPU処理と衝突させずに扱います。DirectX 12で必要な寿命管理を描画基盤に集約しました。

参照：`src/Engine/Graphics/DX12/graphicsDevice.cpp / NativeDevice::ResetFrame`

```cpp
auto& f=Frame();Wait(f.fence);f.retained.clear();f.retainedSet.clear();f.samplerCache.clear();f.constantCache.clear();f.resourceCache.clear();f.queries.clear();
```

実コード抜粋。Wait(f.fence)の完了後に保持参照をクリアする順序が要点です。

## AOを小さく計算し、奥行きを見て拡大する

**課題**：高解像度では、全ピクセルで周囲の深度を何度も調べるAOの負荷が増える。

**実装**：縦横半分の画像にAOと奥行きを保存します。拡大時は奥行きの違うサンプルを弱め、適切なサンプルがない細い輪郭ではフル解像度の計算へ戻します。背景は手前から描き、不透明物と草のシェーダー入口を分離しました。

**効果**：キャラクターの縁へ背景の暗さが混ざるのを抑えつつ、計算量を削減。ImGuiでON/OFFを切り替え、画質とGPU時間を比較できます。

参照：`shader/PostEffects/animeScreen.hlsl / UpsampleAo`

```hlsl
float2 tap=HalfOcclusion.Load(int3(at,0));
float weight=(x?f.x:1-f.x)*(y?f.y:1-f.y);
weight*=exp2(-abs(tap.y-p.z)/max(.02,AO.x*.08));
sum+=tap.x*weight;total+=weight;
```

別位置の抜粋：

```hlsl
[branch]if(total>1e-4)return sum/total;
return Occlusion(uv,p,Normal(uv,p));
```

実コードの重み付けとフォールバックを抜粋。完全に同じ画素にはならない近似なので、比較用の切り替えを残しています。

## 描画と歩行判定で、地形の式を共有する

**課題**：GPU用とCPU用に地形を別々に実装すると、修正のずれが足の浮き・埋まりにつながる。

**実装**：道の制御点と高さ関数を1つのHLSLヘッダーに置き、C++からも読み込みます。言語による宣言の違いだけを条件分岐。橋の床面は別に優先し、足IKと雪の足跡へも伝えます。

**効果**：地形を調整するときの二重修正を減らし、画面に見える地面と歩く高さの整合を保ちやすくしました。

参照：`src/Game/World/snowCountry.h / shader/Environment/snowCountryTerrain.hlsli`

```cpp
#include "../../../shader/Environment/snowCountryTerrain.hlsli"
```

別位置の抜粋：

```cpp
#ifdef __cplusplus
#include <cmath>
struct SCNode { float x,y,z,w; };
#define SC_INLINE inline
#define SC_TABLE inline constexpr
#define SC_NODE(x,y,z,w) {x,y,z,w}
#else
#define SCNode float4
#define SC_INLINE
#define SC_TABLE static const
#define SC_NODE(x,y,z,w) float4(x,y,z,w)
#endif
```

実コードの読み込み側と共通ヘッダーの宣言を抜粋。足元では、描画メッシュの三角形に合わせた高さ補間も使っています。

## 限定条件でのGPU計測

|内部描画サイズ|両方OFF|両方ON|GPU時間の削減|
|---|---:|---:|---:|
|1920 × 1080|3.431 ms|3.174 ms|約7.5%|
|3840 × 2160|6.224 ms|5.715 ms|約8.2%|

既存の同一実行ファイルによるON/OFF測定。RTX 5060 Ti / Ryzen 7 5700X、Release x64、ゲームの起点付近、最高画質、MSAA 4x＋SMAA Ultra、時刻10時。100フレーム以上のウォームアップ後、120フレームを3巡計測し、各巡の平均GPU時間の中央値を比較しています。

VSync・自動解像度・DX12デバッグレイヤーはOFF。全条件で描画インスタンス数20,654。雪国追加前の限定したシーンの結果で、最新マップ全域や他GPUで同じ改善率を保証するものではありません。

生ログ：`tools/pipeline_tests/out/gpu-opt-benchmark-final.log`

## 制作範囲と使用素材

描画基盤、ゲーム側の動き、演出、エディターを制作しました。キャラクターモデルには外部素材を使用しています。顔のSDFや材質マスクを持たない部位には近似処理を使います。

- 歩行モーションは [Carnegie Mellon University Motion Capture Database](https://mocap.cs.cmu.edu/) のデータを使用。The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.
- 自然物は Quaternius「Stylized Nature MegaKit Standard」と Poly Haven の配布素材を使用。
- 住宅、塀、電柱には yarenkrmn の [Japanese Street](https://yarenkrmn.itch.io/low-poly-japanese-houses) を使用。
- 駅周辺は「[3D都市モデル（Project PLATEAU）札幌市（2020年度）](https://www.geospatial.jp/ckan/dataset/plateau-01100-sapporo-shi-2020)」（札幌市／国土交通省）を加工して作成。建物を抽出し、位置・縮尺・方向・用途を変更して架空の町に配置しています。
- シャッター音は [ulose2piranha の録音](https://freesound.org/people/ulose2piranha/sounds/231286/) を加工して使用（CC0）。公開映像には風の環境音とシャッター音を収録しました。
