# GameDistribution 提出キット

GameDistribution（ゲームサイトにゲームを配って、広告収入を分けてくれるサービス）用の zip です。
`python3 tools/build-gd.py` で作り直せます（新作を足したら毎回）。

## ヒロキさんの手順（1本あたり数分）
1. https://gamedistribution.com/ の Developer で無料登録（初回だけ）
2. 「Add game」→ タイトル・説明・カテゴリを入力（下の表をコピペ）
3. Upload タブで `<名前>.zip` をアップ
4. 同じ画面のプレビューでゲームを開き、PLAY を押して広告（テスト広告）が出ることを確認
5. 「Request Activation」を押す → 審査結果がメールで来る
6. リワード広告（広告を見て続ける）を使うには、ゲームの設定で Rewarded ads をオンにする

※ ゲームIDは自動で読み取る作りです。プレビューで広告が出ないときは、そのゲームのID（Upload タブに出ている英数字）を Claude に送ってください。gamedistribution/ids.json に入れて作り直します。
※ サムネイルは itch/ フォルダのカバー画像（630×500）や games/img/ の画像を使えます。必要なサイズが違えば Claude が作ります。

## 入っている広告
- PLAY ボタン：プレロール広告
- ゲームオーバー：ミッドロール広告（SDK が間隔を自動調整）
- 「広告を見て続ける」：リワード広告（最後まで見たときだけ続行）
- 広告中はゲームを止めて音を消す

## ゲーム一覧（148本）
| zip | タイトル | ジャンル | 説明（日本語。英語は itch/README.md） | カバー |
| --- | --- | --- | --- | --- |
| shodo-quest.zip | Shodo Quest | RPG / 書き初めバトル | 書き初めで戦うRPG。光る筆の線を指でなぞると術が出て、ていねいなほど強い。線の終わりの「とめ・はね・はらい」を決めると会心の一筆でダメージ2倍！ 全8ステージ。 | itch/shodo-quest-cover.png |
| jump-rope.zip | Jump Rope | アクション / 縄跳び | なわが足もとに来た瞬間にタップでジャンプ。長押しして離すと高く跳んで二重跳び（得点3倍）！ テンポアップ、大なわ、フェイントも。何回跳べるかな？ | itch/jump-rope-cover.png |
| bean-sling.zip | Bean Sling | アクション / パチンコ投げ | パチンコを引っぱって豆を飛ばし、鬼に当てたりブロックを崩したりして退治しよう。豆は地面や石ではねて、はねるたびに倍率×2！ バンクショットで高得点。全10ステージ。 | itch/bean-sling-cover.png |
| karuta-quest.zip | Karuta Quest | RPG / かるたバトル | かるたで戦うRPG。読み手がお題を色→絵（または絵→色）の順に少しずつ出す。敵より先に札を取ると攻撃、お手つきは敵の攻撃。まだ読み終わる前に1枚に決まった瞬間に取ると「決まり字」でダメージ2倍！ | itch/karuta-quest-cover.png |
| fuku-warai.zip | Fuku Warai | アクション / 福笑い | 左右に動く顔のパーツをタップで落とし、もう一度タップで止めてお手本の位置へ。2つ目からは目かくし！ 記憶と勘で置いて、最後に目かくしを外すと珍顔が…？ 8つの顔に挑戦。 | itch/fuku-warai-cover.png |
| spin-tops.zip | Spin Tops | アクション / コマバトル | 引っぱって離してコマを発射、ドラッグで操作。相手をはじき出すか、先に回転が止まった方が負け。外側の金のレールを走ると回転が回復してラッシュがたまる！ 7人のライバルに勝とう。 | itch/spin-tops-cover.png |
| amida-quest.zip | Amida Quest | RPG / あみだくじ | あみだくじで戦うRPG。金の横線を1本足してからスタート地点を選ぶと、勇者がくじを下りて着いたマスの技が出る。敵が足してくる赤い横線をかわして、ほしいマスへ道をねじ曲げよう！ 全8ステージ。 | itch/amida-quest-cover.png |
| joya-bell.zip | Joya Bell | アクション / 除夜の鐘 | 長押しで撞木を引いて離すと鐘をつく。ゲージの金色で離すとゴーン！ 響きの波が金の輪に重なった瞬間につくと共鳴して倍率アップ。108回ついて煩悩をはらおう。 | itch/joya-bell-cover.png |
| arrow-hit.zip | Arrow Hit | アクション / 矢投げ | タップで矢を投げて回る的に全部刺そう。刺さった矢に当たるとアウト。矢のすぐとなりギリギリに刺すとニアミスボーナスで倍率アップ！ 5ステージごとにボス。 | itch/arrow-hit-cover.png |
| roulette-quest.zip | Roulette Quest | RPG / ルーレットバトル | ルーレットで戦うRPG。回る針をタップで止めると、そのマスの技（剣・炎・盾・回復）が出る。敵の攻撃が書かれた赤いマスで止めるとパリィして2倍で返す！ 勝つたびにルーレットを強化。 | itch/roulette-quest-cover.png |
| cork-shooter.zip | Cork Shooter | アクション / 射的 | 縁日の射的。タップしたところにコルクを撃って景品をたなの後ろへ落とそう。上をねらうほど倒れやすい。ドラに当てるとたな全体がゆれて、ぐらついた景品がまとめて落ちる連鎖ボーナス！ | itch/cork-shooter-cover.png |
| curling-cup.zip | Curling Cup | スポーツ / カーリング | 石から下へ引っぱって投げ、画面をこすってスイープ。中心に近い石の数で得点。スイープした氷はそのエンドの間ずっとツルツルの高速レーンに！ 5人のライバルに勝とう。 | itch/curling-cup-cover.png |
| dart-quest.zip | Dart Quest | RPG / ダーツバトル | ダーツで戦うRPG。ゆれる照準を見てタップで投げ、当たった点数がそのままダメージ。毎ターン光る弱点ナンバーで2倍、弱点のダブル・トリプルかブルなら敵がひるむ！ 全8ステージ。 | itch/dart-quest-cover.png |
| kendama-pro.zip | Kendama Pro | アクション / けん玉 | タップで玉を打ち上げ、ドラッグでけん玉を動かして光るお皿で受けよう。玉はいつもふりこのようにゆれていて、タップのタイミングで飛ぶ向きが決まる。小皿・けん先・風も登場。 | itch/kendama-pro-cover.png |
| homerun-derby.zip | Homerun Derby | スポーツ / 野球ホームラン競争 | ボールがホームに来た瞬間にタップでスイング。早いと左、遅いと右へ飛ぶ。フェンスの金の看板に当てると3倍ボーナス！ チェンジアップ、カーブ、消える魔球をこえて5ラウンド優勝をめざそう。 | itch/homerun-derby-cover.png |
| memory-quest.zip | Memory Quest | RPG / 神経衰弱バトル | 神経衰弱で戦うRPG。同じ絵の2枚をそろえると剣・炎・盾・回復の技が発動、そろえばもう1回。はずすと敵の攻撃。敵は攻撃のあと裏のカードを入れかえるので目で追いかけよう。全8ステージ。 | itch/memory-quest-cover.png |
| daruma-drop.zip | Daruma Drop | アクション / だるま落とし | 針がブロックと同じ色のゾーンに来たらタップして、いちばん下のブロックだけを打ち抜こう。すぐ右の紫ゾーンなら2段抜き（得点3倍）だけど大きくゆれる。金ブロックのパーフェクトでダルマに目が入る。 | itch/daruma-drop-cover.png |
| maze-muncher.zip | Maze Muncher | アーケード / ドットイーター | スワイプでハムスターを動かして迷路の種を全部食べよう。ネコにさわるとアウト、🔔でネコがこわがる。タップですぐ後ろにブロックを置けて、ぶつかったネコは目を回す！ | itch/maze-muncher-cover.png |
| domino-quest.zip | Domino Quest | RPG / ドミノバトル | ドミノで戦うRPG。はしの数字に合わせて出したドミノの目の合計がダメージ。出したあと左右のはしが同じ数になるともう1回出せる！ ゾロ目は2倍。全8ステージ。 | itch/domino-quest-cover.png |
| mochi-pon.zip | Mochi Pon! | アクション / 餅つき | 長押しできねを振り上げ、はなして振り下ろす。うさぎの手が引っこんでいる間についてペッタン！ 高く振り上げるほど高得点だけど落ちるのが遅いので先読みが必要。フェイントや金のもちも。 | itch/mochi-pon-cover.png |
| sumo-clash.zip | Sumo Clash | スポーツ / 相撲 | 長押しで移動、タップで突っぱり。相手を土俵の外へ押し出そう。土俵ぎわで組み合ったときにタップすると「うっちゃり」で大逆転！ 序ノ口から横綱まで9番勝負。 | itch/sumo-clash-cover.png |
| janken-quest.zip | Janken Quest | RPG / じゃんけんバトル | じゃんけんで戦うRPG。勝てばカードの数字がダメージ、あいこは数字が大きい方の勝ち。敵にはクセがある（グーが好き・前の手に勝つ手を出す・順番に出す）。読みきって連勝コンボ。全8ステージ。 | itch/janken-quest-cover.png |
| hanetsuki.zip | Hanetsuki | スポーツ / 羽根つき | お正月の羽根つき。指を置いた所へ動き、はなすと打つ。高い所で打つとスマッシュ。点を取られると顔に墨がつき、自分の墨は画面をかくし、相手の墨は相手を遅くする。スマッシュで点を取ると墨が消える。8人のライバル。 | itch/hanetsuki-cover.png |
| kite-fight.zip | Kite Fight | アクション / 凧あげ | お正月の凧あげ。長押しで上がり、はなすと下がる。自分の凧で相手の凧の糸にさわると切れる（凧合戦）。相手の凧に自分の糸を横切られると切られる。長押ししすぎると糸が張って切れる。 | itch/kite-fight-cover.png |
| charge-archer.zip | Charge Archer | RPG / アーチャーローグ | ドラッグで移動、止まると自動で撃つ弓使い。動いている間に力がたまり、止まった瞬間にチャージ矢をまとめて発射。レベルアップでマルチショット・リコシェ・貫通などのスキル。全10部屋、ボス2体。 | itch/charge-archer-cover.png |
| rock-blaster.zip | Rock Blaster | アクション / アステロイド | ドラッグした方へ宇宙船が進み、弾は自動。大きい隕石は割れて小さくなる。いちばん小さいかけらは船のまわりを回る盾になり、ぶつかった隕石をくだく。UFO・追ってくる赤い隕石・金の隕石。 | itch/rock-blaster-cover.png |
| tower-clash.zip | Tower Clash | ストラテジー / ミニ対戦 | カードをタップして自分の陣地に出すリアルタイム対戦。エリクサーを使ってユニットを出し、敵のタワーをこわす。同じユニットの上に同じカードを出すと合体して★強化。8人のライバル、3分で王冠の多い方が勝ち。 | itch/tower-clash-cover.png |
| poker-knight.zip | Poker Knight | RPG / ポーカーバトル | ポーカーの役で戦うRPG。最大5枚を選んで攻撃、いらない札は捨てて引き直す。役ごとに技が変わる（ストレート＝気絶、フラッシュ＝回復、スリーカード＝盾）。敵ごとに弱点の役と耐性の役がある。全8ステージ。 | itch/poker-knight-cover.png |
| santa-drop.zip | Santa Drop | アクション / プレゼント配達 | サンタのソリからタップでプレゼントを落としてえんとつに入れる。窓が暗い家（子どもが寝ている）にだけ配る。明かりがついた家に落とすと見つかって失敗。5連続でルドルフ・パワー。雪あらし・ビル・どろぼうカラス。 | itch/santa-drop-cover.png |
| touchdown-toss.zip | Touchdown Toss | スポーツ / アメフト | クォーターバックになってパスを投げる。投げたい場所を長押しして離す。ゲージが緑のときに離すと弾丸パス（インターセプトされない）。キャッチ後は指でタックルをかわしてタッチダウン。 | itch/touchdown-toss-cover.png |
| block-quest.zip | Block Quest | RPG / ブロックバトル | ブロックを置いて列をそろえて消すと、消したマスのマークが発動するRPG。⚔で攻撃、🛡で守り、❤で回復。同時消しで倍率アップ。石を置くゴーレム、マークを消す魔術師、氷の女王、ボスのドラゴン。 | itch/block-quest-cover.png |
| flip-jump.zip | Flip Jump | アクション / トランポリン | トランポリンで宙返り。右を長押しで前宙、左で後宙。まっすぐ着地すると次はもっと高く跳べる。前宙と後宙を1回のジャンプで混ぜるとミックス倍率。鳥・かみなり雲・強風。 | itch/flip-jump-cover.png |
| neon-slope.zip | Neon Slope | アクション / スロープ | ネオンの坂をころがるボール。指を左右に動かして穴と赤いブロックをよける。緑の倍率ゲートを通るたび得点倍率が上がるがスピードも上がる。紫ゲートでリセット。動くブロック・ジャンプ台・細い道。 | itch/neon-slope-cover.png |
| king-rogue.zip | King Rogue | RPG / チェスローグ | チェス盤のローグライク。王様を1マスずつ動かして敵の駒を取る。赤いマスは敵がねらっている場所。取った駒の動きを1回だけ使える（ナイトを取ればナイト跳び）。全10階、黒の王がボス。 | itch/king-rogue-cover.png |
| deep-diver.zip | Deep Diver | アクション / 潜水 | タッチした方へ泳ぐダイバー。宝をひろって水面にもどると換金。宝を持つほど重くなり、沈みやすく上がりにくい。酸素切れに注意。サメ・ウツボ・暗い深海。換金したお金で酸素タンクやフィンを強化。 | itch/deep-diver-cover.png |
| balloon-guard.zip | Balloon Guard | アクション / 風船ガード | のぼっていく風船を、指で動かすシールドで守る。物を画面の外へはじき出すと⚡ゲージがたまり、満タンでダブルタップすると衝撃波。ボールの壁・落ちてくる雨・重い岩・トゲボール。 | itch/balloon-guard-cover.png |
| blackjack-quest.zip | Blackjack Quest | RPG / ブラックジャックバトル | ブラックジャックで戦うRPG。敵より大きい数で勝つと差がダメージ。敵ごとのラッキーナンバーちょうどで止めると会心×2。勝つたびに剣・盾・爆弾などの特別カードをデッキに加えて3階のボスに挑む。 | itch/blackjack-quest-cover.png |
| rodeo-rush.zip | Rodeo Rush | アクション / 動物ロデオ | 暴れる動物に乗って走るロデオ。スワイプで移動、タップでジャンプして別の動物に飛び乗る。乗った動物の仲間が後ろについて群れになり、ぶつかった時の身代わりになる。ゾウ・ダチョウ・金のライオン。 | itch/rodeo-rush-cover.png |
| slalom-rush.zip | Slalom Rush | アクション / スキー | 指を左右に動かして雪山をすべる。旗の間を通るとスピードアップ。木すれすれをかすめるとロケットゲージがたまり、満タンで無敵のロケット滑走。ジャンプ台・氷・追ってくる雪男。 | itch/slalom-rush-cover.png |
| dice-road.zip | Dice Road | RPG / すごろく | サイコロを2つふって、どちらで進むか選ぶすごろくRPG。使わなかったサイコロが「パワー」になり、戦闘の一撃・宝・回復が大きくなる。3周ごとにボス、3体倒せばクリア。ナイト・メイジ・シーフ。 | itch/dice-road-cover.png |
| wall-kick.zip | Wall Kick | アクション / 壁キック | タップで左右の壁をジャンプして塔を登る。空中でコウモリをキックするともう一段ジャンプ、3連続キックで下から迫るマグマが下がる。トゲ・ノコギリ・手裏剣・氷の壁。ミッションとニンジャ解放。 | itch/wall-kick-cover.png |
| spin-pong.zip | Spin Pong | スポーツ / 卓球 | 指でラケットを動かす卓球。横にふりながら打つとカーブ、上にはらうと強打。相手コートの⭐にバウンドさせてスターを3つためると炎のスマッシュ。8人のライバルとトーナメント。 | itch/spin-pong-cover.png |
| spell-mix.zip | Spell Mix | RPG / 属性合成バトル | 手札の元素を2つ組み合わせて魔法を作るRPG。🔥+🔥=インフェルノ、🔥+💧=スチームなど10種類。ちがう魔法を続けるとコンボで威力アップ、敵の弱点もねらおう。3章×4戦。 | itch/spell-mix-cover.png |
| shadow-step.zip | Shadow Step | アクション / ステルス | 見張りの視界に入らないように忍び込み、宝石を全部取って出口へ。影の中なら見つからない、うしろから近づけばテイクダウン。首ふり見張り・ペア巡回・監視カメラ。15ミッション。 | itch/shadow-step-cover.png |
| drop-four.zip | Drop Four | ボードゲーム / 四目並べ | コマを落として4つそろえたら勝ち。おたがい1回だけ使える爆弾コマで、まわり3×3を吹き飛ばせる！ひよこからまおうまで10人のライバル。 | itch/drop-four-cover.png |
| crown-swipe.zip | Crown Swipe | RPG / 王様スワイプ | 王様になってカードを左右にスワイプ。民・兵・金・神のゲージが0でも満タンでも王位を失う！ピンチには道化の切り札で全ゲージを真ん中へ。8つのエンディングを集めよう。 | itch/crown-swipe-cover.png |
| catch-clash.zip | Catch Clash | スポーツ / ドッジボール | ボールを拾って相手コートをタップで投げる。飛んできたボールが光る輪に入った瞬間にタップでキャッチ、投げた相手はアウト！3回キャッチで炎のシュート。カーブ・ボス戦。 | itch/catch-clash-cover.png |
| chop-champ.zip | Chop Champ | アクション / 木こり | 左右をタップして木を切る。枝が落ちてくる側にいるとアウト！金の丸太を3つ切るとフィーバーで枝ごと吹き飛ばす。ハチの巣・氷の丸太・四季。 | itch/chop-champ-cover.png |
| pack-hero.zip | Pack Hero | RPG / かばん整理バトル | お店のアイテムをかばんに詰めて戦う自動バトルRPG。剣・斧・盾・宝石などの形を回転させて配置。かばんの横一列を埋めるとその列のアイテムが速く動くROWボーナス。12ラウンドでチャンピオン。 | itch/pack-hero-cover.png |
| boomerang-hero.zip | Boomerang Hero | アクション / ブーメラン | ブーメランは一番近い敵へ自動で飛んで必ず戻ってくる。行きと帰りの両方で当てると往復ヒットで2倍！弓兵・盾・爆弾ゴブリン・ボス、ウェーブごとに強化を選ぶ。 | itch/boomerang-hero-cover.png |
| hue-hop.zip | Hue Hop | アクション / カラースイッチ | タップでジャンプ、ボールと同じ色のところだけ通れる。色玉で色が変わる。星を続けて取るとフィーバーで全部の色を通れて点数2倍。リング・十字・流れるライン・二重リング。 | itch/hue-hop-cover.png |
| soul-graze.zip | Soul Graze | RPG / 弾よけバトル | 敵のターンは箱の中のハートを動かして弾をよける。弾のすれすれを通る「グレイズ」でパワーがたまり、自分のターンにその力で攻撃、満タンで必殺技。5体×4エリア、勝つたびにごほうびを選ぶ。 | itch/soul-graze-cover.png |
| still-blade.zip | Still Blade | アクション / 時間停止 | 動いているあいだだけ時間が進む忍者アクション。止まれば弾も敵も止まる。近づくと自動で斬り、弾も斬ればはね返せる。盾の敵・スナイパー・突進。20ルーム。 | itch/still-blade-cover.png |
| trick-lanes.zip | Trick Lanes | スポーツ / ボウリング | 上にはらって投げるボウリング。はらう線を曲げるとカーブ！バンパー・動くブロック・金のピン・オイルの18チャレンジと、10フレームのクラシック。 | itch/trick-lanes-cover.png |
| parry-hero.zip | Parry Hero | RPG / タイミングバトル | タップだけのタイミングバトルRPG。カーソルが金色に重なった瞬間に攻撃、敵の攻撃の輪が重なった瞬間にパリィで反撃！パーフェクトが続くとコンボで強くなり5コンボで必殺技。フロアごとにごほうびを選ぶ。 | itch/parry-hero-cover.png |
| recoil-rocket.zip | Recoil Rocket | アクション / 反動シューティング | エンジンのないロケット。撃った反動だけで宇宙を動き回り、岩をこわして宝石を集める。撃ちすぎるとオーバーヒート。UFO・爆発岩・機雷・ボス、ウェーブごとに強化を選ぶ。 | itch/recoil-rocket-cover.png |
| double-exit.zip | Double Exit | パズル / 車ぬき出し | 車をスライドさせて道をあけ、赤い車を右の出口へ。ステージ4からは青い車も下の出口へ、2台とも脱出させる。30ステージ、最短手数で★3、ヒント付き。 | itch/double-exit-cover.png |
| hero-nine.zip | Hero Nine | RPG / カード移動RPG | 3×3のカードの上を勇者が進むRPG。進むと後ろのカードがずれて新しいカードが来る。武器で倒せば無傷、素手だと体力が減る。爆弾は3手で爆発して隣の敵もまとめて吹き飛ばす。レベルアップで能力を選ぶ。 | itch/hero-nine-cover.png |
| echo-maze.zip | Echo Maze | アクション / 残像迷路 | 迷路のコインを全部集めよう。でも数秒ごとに「さっきの自分」がスタートから同じ道をたどって追ってくる！クリスタルで反撃、ブーツ・時計・ワープも。15ステージ。 | itch/echo-maze-cover.png |
| cascade-blocks.zip | Cascade Blocks | パズル / 落ちもの | 落ちものブロックパズル。列を消すと上のブロックがかたまりごと落ちて、また列がそろうと連鎖！連鎖ほど点数が倍に。爆弾ブロック、せり上がるおじゃまライン、ミッション6つ。 | itch/cascade-blocks-cover.png |
| conga-knights.zip | Conga Knights | RPG / 隊列RPG | 止まらない勇者の行列をスワイプで操る！仲間は近くの敵を自動攻撃。拾った仲間は列の最後に入り、同じ仲間が3人並ぶと合体して★アップ。ボスの突進をかわし、コインで永久強化。 | itch/conga-knights-cover.png |
| sky-guard.zip | Sky Guard | アクション / ミサイル防衛 | 空をタップして迎撃！落ちてくるミサイルを爆風で消して町を守る。撃ち落とした敵も爆発して誘爆、連鎖するほど爆発も点数も大きく。分裂弾・爆撃機・UFO・ボス、ウェーブごとに強化を選ぶ。 | itch/sky-guard-cover.png |
| paint-push.zip | Paint Push | パズル / 倉庫番 | 箱を押してマークにのせる倉庫番。ペンキの上を通すと箱に色がつき、色はまざる！赤＋青＝紫。マークと同じ色の箱しかはまらない。水たまりで色落とし。30ステージ、最短手数で★3。 | itch/paint-push-cover.png |
| pirate-volley.zip | Pirate Volley | RPG / 海賊船バトル | 引っぱって大砲を撃つ海賊船バトル。風を読んで、船体・帆・旗のどこを狙うかで効果が変わる！旗を撃ち落とせば金貨2倍。港で船を強化し、クラーケンにいどめ。15海域。 | itch/pirate-volley-cover.png |
| moon-rescue.zip | Moon Rescue | アクション / 着陸 | 押して噴射、ずらして傾ける宇宙船で、着陸台に待つ宇宙飛行士を救助！そっと着陸してまた飛び立つ。月・火星・氷の星…風やいん石も。15ステージ。 | itch/moon-rescue-cover.png |
| candy-swing.zip | Candy Swing | パズル / ロープ切り | ロープを切ってキャンディをモンスターの口へ！色の輪をくぐるとキャンディの色が変わり、モンスターは同じ色しか食べない。泡・トゲ・動くモンスター。16ステージ。 | itch/candy-swing-cover.png |
| swipe-farm.zip | Swipe Farm | RPG / 農場 | 畑を指でなぞって種まき＆収穫する農場RPG。一筆でたくさん収穫するほど値段がアップ！注文をこなして1日の目標をかせぎ、村のお店で畑をパワーアップ。カラスに注意。 | itch/swipe-farm-cover.png |
| brick-blitz.zip | Brick Blitz | アクション / ブロックくずし | ネオンのブロックくずし。ブロックをこわしてパワーをためると、バーが玉をキャッチ！指をはなすと全部つらぬく貫通ショット。24ステージ・ボスつき。 | itch/brick-blitz-cover.png |
| pair-link.zip | Pair Link | パズル / 二角取り（四川省） | 同じ絵を2回まで曲がる線でつないで消す四川省パズル。消すたびにタイルが重力でよる！向きはステージごとに変わる。まっすぐつなぐと2倍。30ステージ。 | itch/pair-link-cover.png |
| tiny-legions.zip | Tiny Legions | RPG / 召喚バトル | カードで兵を出して敵の城をこわすバトル。同じ兵が3体くっつくと合体して★2に！勝ってゴールドを集め、兵舎で兵を強化。15ステージ・ボスつき。 | itch/tiny-legions-cover.png |
| bomb-brawl.zip | Bomb Brawl | アクション / ボム対戦 | 爆弾で木箱をこわし、ライバル3人をふきとばす対戦アクション。爆風が別の爆弾に当たると誘爆し、そのたびに火力が伸びる！連鎖をしかけて一気に勝て。12ステージ。 | itch/bomb-brawl-cover.png |
| living-jigsaw.zip | Living Jigsaw | パズル / ジグソー | はめたピースから絵が動き出すジグソーパズル。夕焼けの海、夜の街、水族館など8つの動く絵。完成させると動くポストカードがギャラリーにかざられる。24パズル。 | itch/living-jigsaw-cover.png |
| rune-wizard.zip | Rune Wizard | RPG / 描いて魔法 | モンスターの泡の記号を指でなぞって割る魔法使いRPG。同じ記号の泡は画面中まとめて割れる！5個以上で流れ星。ウェーブごとにレベルアップして20ウェーブを守りぬけ。 | itch/rune-wizard-cover.png |
| turbo-karts.zip | Turbo Karts | アクション / カートレース | 画面の左右を押すだけのカートレース。カーブでドリフトしてブースト！ライバルにぶつかるとコインを奪えて、コインが多いほど速くなる。6コース・アイテムつき。 | itch/turbo-karts-cover.png |
| tangle-pop.zip | Tangle Pop | パズル / からまりほどき | 玉を動かしてゴムひもの交差をなくすパズル。でもゴムは伸ばしすぎるとプチッと切れる！ピン付きの玉やボス面も。40ステージ。 | itch/tangle-pop-cover.png |
| slot-knight.zip | Slot Knight | RPG / スロットRPG | スロットを回して、出た絵柄で敵をこうげき！勝つたびに絵柄をふくろに足して最強のスロットを作ろう。となり合う絵柄でコンボ、1マスだけ引き直しも。15階の魔王をたおせ。 | itch/slot-knight-cover.png |
| snowball-rush.zip | Snowball Rush | アクション / 雪玉ころがし | 雪の坂を転がるほど雪玉が大きくなる！自分より小さい木や小屋はなぎ倒し、大きい物にぶつかるとけずれる。なだれから逃げ、5つのエリアを駆けぬけよう。 | itch/snowball-rush-cover.png |
| pipe-rush.zip | Pipe Rush | パズル / パイプつなぎ | パイプを回して水の通り道をつなぐパズル。でも水はカウントダウンのあと勝手に流れ出す！先回りしてもれないようにつなげ。50ステージ・ボス面つき。 | itch/pipe-rush-cover.png |
| bounce-tanks.zip | Bounce Tanks | アクション / 戦車バトル | 跳ね返る弾で戦うおもちゃの戦車バトル。弾は壁で跳ねるたびに大きく強くなり、2回跳ねると貫通！跳ね返りで倒すとスコア倍増。20ステージ・ボス戦つき。 | itch/bounce-tanks-cover.png |
| deep-digger.zip | Deep Digger | RPG / 採掘 | 地面をどんどん掘って鉱石を集め、地上で売ってツルハシやランプを強化。下を掘ると岩が落ちてくる！岩をモンスターやボスに落とせば大ダメージ。深さ100のコアを目指そう。 | itch/deep-digger-cover.png |
| arrow-away.zip | Arrow Away | パズル / 矢印はずし | 矢印をタップして盤面から飛ばすパズル。前がふさがっているとミス！くるくる回る矢印は出口を向いた瞬間にタップ。氷・ばくだん矢印、ハートや丸の盤面、60ステージ。 | itch/arrow-away-cover.png |
| loop-knight.zip | Loop Knight | RPG / ループ（カード） | 騎士は道を自動でぐるぐる。あなたはカードを置いて世界を作る！森や墓地で敵を出し、同じカードをとなりに置くと強化。ボスをたおそう。 | itch/loop-knight-cover.png |
| neon-hockey.zip | Neon Hockey | アクション / エアホッケー | 光るエアホッケーで6人のライバルと対戦。パワーオーブに当てると、パック2つ・巨大マレット・ゴール拡大・フリーズ！ | itch/neon-hockey-cover.png |
| pixel-logic.zip | Pixel Logic | パズル / お絵かきロジック | 数字のヒントでマスをぬると、かわいいドット絵が完成するお絵かきロジック。なぞってまとめてぬれる。ハート3つ・ヒントつき。 | itch/pixel-logic-cover.png |
| peg-quest.zip | Peg Quest | RPG / パチンコRPG | ねらって玉を落とし、ピンに当てるほどダメージアップ。敵と同じ色のピンは3倍！新しい玉やアイテムを集めてドラゴンをたおそう。 | itch/peg-quest-cover.png |
| beat-dash.zip | Beat Dash | アクション / リズムラン | 音楽に合わせてタップでジャンプ！ジャンプパッド、空中リング、重力ポータル、色で乗れる床が変わる色ゲート。全10ステージ★3つをめざそう。 | itch/beat-dash-cover.png |
| screw-pop.zip | Screw Pop | パズル / ネジはずし | ネジを外して同じ色の箱へ。板が落ちて下のネジが見えてくる。トレイがいっぱいになる前に全部外せるかな？ | itch/screw-pop-cover.png |
| brave-party.zip | Brave Party | RPG / ターン制バトル | 3人パーティで魔王をたおす旅へ。分かれ道でたからばこ・いずみ・強敵をえらび、ブレイブアタックやかいしんの一撃で戦おう。AUTOもあるよ。 | itch/brave-party-cover.png |
| star-pinball.zip | Star Pinball | アクション / ピンボール | 左右タッチでフリッパー！S・T・A・Rやターゲットで★をためるとマルチボール。ミッションやジャックポットもあるネオンピンボール。 | itch/star-pinball-cover.png |
| color-links.zip | Color Links | パズル / 線つなぎ | 同じ色の点を線でつないで、全部のマスをうめるパズル。線は交差できないよ。5×5から9×9まで無限にあそべる。 | itch/color-links-cover.png |
| tiny-merchant.zip | Tiny Merchant | RPG / お店経営 | 材料を買って剣や薬を作り、冒険者に売る道具屋さん。お金持ちやいそぎの客、今日の注文、ドラゴン出現などのイベントも。20日間でどれだけかせげる？ | itch/tiny-merchant-cover.png |
| pocket-punch.zip | Pocket Punch | アクション / ボクシング | タップでパンチ、上スワイプでアッパー。赤く光ったらよけてカウンター！8匹の動物ボクサーに勝ってチャンピオンへ。 | itch/pocket-punch-cover.png |
| cozy-reversi.zip | Cozy Reversi | ボードゲーム / リバーシ | ねこ・ふくろう・ドラゴンと対戦するリバーシ（オセロ）。置けるマスが光るので初めてでも遊べる。 | itch/cozy-reversi-cover.png |
| critter-camp.zip | Critter Camp | RPG / モンスター育成 | 野生のクリッターと戦って、カプセルでつかまえてなかまに。🔥🌿💧の相性を考えて、5つのエリアのボスをたおそう。 | itch/critter-camp-cover.png |
| bumper-brawl.zip | Bumper Brawl | アクション / バンパーカー | バンパーカーで体当たり！ちぢんでいく島から相手をおし出して、最後の1台になれば優勝。 | itch/bumper-brawl-cover.png |
| cozy-mines.zip | Cozy Mines | パズル / マインスイーパー | 数字をヒントに爆弾をさけてマスをひらく、定番のマインスイーパー。3つのむずかしさでベストタイムをねらおう。 | itch/cozy-mines-cover.png |
| gem-quest.zip | Gem Quest | RPG / パズルRPG | ジェムをスワイプして3つそろえると、同じ色の勇者がこうげき。♥で回復、ゲージがたまったら必殺技。ステージのボスをたおそう。 | itch/gem-quest-cover.png |
| crowd-rush.zip | Crowd Rush | アクション / 群衆ランナー | 左右にドラッグして、人数がふえるゲートをくぐろう。赤い軍団やのこぎりに注意して、ゴールの巨人より多ければ勝ち！ | itch/crowd-rush-cover.png |
| pocket-pool.zip | Pocket Pool | スポーツ / ビリヤード | コンピューターと対戦する8ボール。引っぱってはなすとショット。自分の組を落としてから8番を落とせば勝ち。何連勝できるかな？ | itch/pocket-pool-cover.png |
| tiny-arena.zip | Tiny Arena | RPG / オートバトラー | ショップで仲間をやとって盤面にならべると、戦いは自動。同じ仲間3体で★アップ。15ラウンド目のドラゴンをたおせ！ | itch/tiny-arena-cover.png |
| melody-tiles.zip | Melody Tiles | 音楽 / ピアノタイル | 落ちてくる黒いタイルをタップして名曲をえんそう。きらきら星・よろこびの歌・ジングルベル・エリーゼのために。 | itch/melody-tiles-cover.png |
| tile-temple.zip | Tile Temple | パズル / 上海（麻雀牌） | 重なったタイルから、あいている同じ絵のペアを消していく上海パズル。早く・続けて消すほど高スコア。 | itch/tile-temple-cover.png |
| solitaire.zip | Cozy Solitaire | カード / Solitaire | おなじみのクロンダイク・ソリティア。カードをタップするだけで置ける場所へ自動で動く。もどす・ヒント・自動完成つき。 | itch/solitaire-cover.png |
| jet-dash.zip | Jet Dash | アクション / Jetpack | おしているあいだジェットで上昇！ハムスターが研究所を飛びまわる。ビリビリ電撃とミサイルをよけてコインを集めよう。 | itch/jet-dash-cover.png |
| tiny-tactics.zip | Tiny Tactics | RPG / Tactics | 騎士・弓使い・僧侶の3人を動かすターン制の作戦バトル。地形を使ってゴブリンやオークをたおし、10ステージ目のオーガ王を目指せ！ | itch/tiny-tactics-cover.png |
| ai-game-studio.zip | AI Game Studio | プログラミング / AI | ゲームの種類（アクション・シューティング・迷路・ランナー・ブロックくずし）をえらんで、相棒AI「コディ」にことばで指示。バネ、ボス、鍵、おばけなどを組み合わせて、お客さんの注文どおりに作ろう！ | itch/ai-game-studio-cover.png |
| goal-flick.zip | Goal Flick | サッカー / Free kick | スワイプでフリーキック！曲げてスワイプすると曲がるシュート。ネコのキーパーと壁をかわしてゴールを決めよう。 | itch/goal-flick-cover.png |
| spike-bounce.zip | Spike Bounce | アクション / One-tap | タップではばたいて、かべにタッチで1点。反対のかべにトゲが出るから、すきまをねらって飛ぼう！ | itch/spike-bounce-cover.png |
| hero-swarm.zip | Hero Swarm | アクションRPG / Survivor | 動くだけでこうげきは自動。おしよせる敵をたおしてレベルアップ、スキルを組み合わせて5分間生きのびろ！ | itch/hero-swarm-cover.png |
| bot-school.zip | Bot School | 育成 / AI training | 本物のAI（ニューラルネット）を世代交代で育てるゲーム。最初は何もできないロボットが、推しをえらぶうちにだんだん走れるようになる。1500mを目指せ！ | itch/bot-school-cover.png |
| hill-hopper.zip | Hill Hopper | ドライブ / Hill climb | アクセルとブレーキで山道をどこまでも走る物理ドライブ。空中で回転して宙返りボーナス！頭から落ちたり燃料が切れたらおしまい。 | itch/hill-hopper-cover.png |
| fish-dive.zip | Fish Dive | アクション / Fishing | 針を海の底へ落として、帰り道に魚を引っかける釣りゲーム。指で魚をよけて深く、帰りはたくさんつって糸と針を強化しよう。 | itch/fish-dive-cover.png |
| dice-knight.zip | Dice Knight | RPG / Dice battle | さいころを振って装備にセットして戦うダンジョンRPG。3以下・偶数など装備ごとに使える目がちがう。12階のボスをたおせ！ | itch/dice-knight-cover.png |
| rail-rush.zip | Rail Rush | ランナー / Endless runner | 線路を走りぬけるエンドレスラン。スワイプでレーン移動・ジャンプ・スライディング。電車と柵をよけてコインを集めよう！ | itch/rail-rush-cover.png |
| arrow-duel.zip | Arrow Duel | アクション / Archery duel | 引っぱってはなすと矢を発射！角度と強さを決めて相手をねらう弓の一騎打ち。頭に当てれば大ダメージ。何人勝ちぬける？ | itch/arrow-duel-cover.png |
| tap-quest.zip | Tap Quest | RPG / Tap & idle | タップでモンスターをたおしてゴールドを集め、剣をきたえて仲間をやとう放置系RPG。10体ごとにボス戦。進みぐあいは自動保存。 | itch/tap-quest-cover.png |
| ink-turf.zip | Ink Turf | 陣取り / Territory | スワイプで線を引いて陣地を広げる陣取りゲーム。自分の陣地にもどると囲んだところが自分の色に。線をふまれたらアウト！ | itch/ink-turf-cover.png |
| gulp-hole.zip | Gulp Hole | アクション / Swallow the city | 穴を動かして街のものをのみこもう。大きくなるほど車も家もビルものみこめる。90秒でライバルの穴より大きくなれ！ | itch/gulp-hole-cover.png |
| power-tower.zip | Power Tower | RPG / Tower puzzle | 塔の部屋をタップして勇者を送りこむ。自分より弱い敵をたおすと強さを吸収！順番を考えて塔をからっぽにしよう。 | itch/power-tower-cover.png |
| trick-steps.zip | Trick Steps | アクション / Troll platformer | 旗まで行くだけ…なのに床が落ちる、トゲが出る、旗が逃げる！ステージにだまされながら全8面クリアを目指せ。 | itch/trick-steps-cover.png |
| arrow-hero.zip | Arrow Hero | アクション / Arena shooter | ドラッグで動いて、止まると自動で矢を発射！部屋の敵を全部たおして次へ。2部屋ごとにスキル、5部屋ごとにボス。 | itch/arrow-hero-cover.png |
| deck-delve.zip | Deck Delve | RPG / Card battle | カードで戦うダンジョンRPG。敵の次の行動を読んで攻撃とガードを組み立てよう。勝つたびにカードが増える。10階のボスをたおせ！ | itch/deck-delve-cover.png |
| drift-skyway.zip | Drift Skyway | アクション / One-tap racing | 空の道を走る車。カーブでタップしてドリフト！道から落ちないように、どこまで行ける？ | itch/drift-skyway-cover.png |
| ninja-dash.zip | Ninja Dash | アクション / Slash | スワイプした方向へシュッとダッシュ斬り！せまってくるオニをまとめて斬ってコンボ。手裏剣に注意。 | itch/ninja-dash-cover.png |
| tiny-quest.zip | Tiny Quest | RPG / Dungeon | ダンジョンを進んでモンスターとコマンドバトル。レベルアップ、宝箱の装備、5階ごとのボス！ | itch/tiny-quest-cover.png |
| hoop-flick.zip | Hoop Flick | スポーツ / Basketball | ボールを上にスワイプしてシュート！リングにふれずに入れるとスウィッシュでボーナス。外したらおしまい。 | itch/hoop-flick-cover.png |
| cozy-sudoku.zip | Cozy Sudoku | パズル / Sudoku | 毎回ちがう問題が自動でできるナンプレ。かんたん・ふつう・むずかしいの3段階、メモとヒントつき。 | itch/cozy-sudoku-cover.png |
| snaky-garden.zip | Snaky Garden | アクション / Snake | スワイプでヘビをあやつってリンゴをパクパク。金のリンゴは5点！しっぽにぶつからないように。 | itch/snaky-garden-cover.png |
| cloud-hop.zip | Cloud Hop | アクション / Jumper | うさぎが雲をぴょんぴょん。指を左右に動かして、どこまで高く登れるか。くずれる雲とキノコの大ジャンプ！ | itch/cloud-hop-cover.png |
| bubble-pop.zip | Bubble Pop | パズル / Bubble shooter | ねらって発射、同じ色を3つでパチン！ぶら下がったあわはまとめて落ちる。線まで来たら負け。 | itch/bubble-pop-cover.png |
| tiny-putt.zip | Tiny Putt | スポーツ / Mini golf | 引っぱって打つミニゴルフ。かべで跳ね返し、風車や池をこえてカップへ。全9ホールでパーをめざそう！ | itch/tiny-putt-cover.png |
| swing-pop.zip | Swing Pop | アクション / Swing | おしている間だけ輪にロープをひっかけてブランコ。はなすと空へビューン！海に落ちずにどこまで行ける？ | itch/swing-pop-cover.png |
| spiral-drop.zip | Spiral Drop | アクション / Helix | 塔を左右に回して、すき間からボールを下へ。赤に当たったらアウト！3段つづけて落ちると火の玉に。 | itch/spiral-drop-cover.png |
| color-hop.zip | Color Hop | アクション / One-tap | タップでボールがぴょん。ボールと同じ色のところだけ通れる。回る輪をすりぬけて星を集めよう！ | itch/color-hop-cover.png |
| car-out.zip | Car Out | パズル / Parking jam | 車をタップすると向いている方へ走り出す。ぶつからない順番を考えて、駐車場を空っぽにしよう！ | itch/car-out-cover.png |
| hex-stack.zip | Hex Stack | パズル / Hexa sort | 六角タイルの山をボードに置くと、同じ色がぴょんぴょん集まる。10まいそろえて消そう！ | itch/hex-stack-cover.png |
| pin-spin.zip | Pin Spin | アクション / One-tap | タップでピンを投げて、回るまとに刺そう。ピン同士がぶつかったらアウト！5ステージごとにボス。 | itch/pin-spin-cover.png |
| hoppy-lane.zip | Hoppy Lane | アクション / Road crosser | タップでぴょんと前へ。車をよけて、川は丸太に乗ってわたろう。どこまで進める？ | itch/hoppy-lane-cover.png |
| slime-siege.zip | Slime Siege | ストラテジー / Tower defense | 弓・大砲・氷のタワーを建てて、お城に向かうスライムの行進を止めよう。全20ウェーブ！ | itch/slime-siege-cover.png |
| fruit-slash.zip | Fruit Slash | アクション / Slice | 指でなぞってフルーツをスパッと切ろう。爆弾に注意！いっぺんに切るとコンボ。 | itch/fruit-slash-cover.png |
| neon-bricks.zip | Neon Bricks | アクション / Ball shooter | ねらってボールを発射！数字のブロックを跳ね返りでこわそう。リングでボールが増える。 | itch/neon-bricks-cover.png |
| evolve-2048.zip | Cosmic 2048 | パズル / 2048 | スワイプで同じ星をぶつけて成長させよう。ほしくず→惑星→太陽…めざせ銀河（2048）！ | itch/evolve-2048-cover.png |
| sky-stack.zip | Sky Stack | アクション / Tap stacker | タップでブロックを落として、空まで積み上げよう。ぴったり重ねるとコンボ！ | itch/sky-stack-cover.png |
| bolt-jam.zip | Bolt Jam | パズル / Screw puzzle | ネジを外して同じ色の箱へ。上にのった板から順に外そう。板がぶらんと動く！ | itch/bolt-jam-cover.png |
| monster-match.zip | Sweet Match | パズル / Tile match | 重なったおかしをタップして、同じものを3つそろえて消す。たなが7つうまると負け！ | itch/monster-match-cover.png |
| potion-sort.zip | Potion Sort | パズル / Sort puzzle | フラスコの薬をそそいで、色ごとに1本ずつにそろえよう。レベルはどんどん難しく。 | itch/potion-sort-cover.png |
| rune-blocks.zip | Rune Blocks | パズル / Block puzzle | ブロックを置いて、たて・よこの列をそろえて消す。続けて消すとコンボ！ | itch/rune-blocks-cover.png |
| beast-merge.zip | Beast Merge | パズル / Merge puzzle | 同じモンスターをくっつけると進化！ころいしからドラゴンまで、全11段階。 | itch/beast-merge-cover.png |
