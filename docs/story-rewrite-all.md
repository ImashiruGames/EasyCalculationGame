# ストーリー原稿一覧

今回、未作り込みだった102話を再作成し、JSONのなかった20匹に新しくお話を作りました。完成済みの16話と合わせ、全138匹にストーリーJSONがあります。

各話には画像に合う生態や性格、会話とオチ、配置・動き・効果音を設定しています。各JSONはゲームが直接読み込む形式で、別形式への変換は不要です。

ハナハナ「朝ごはんは光」、ハナベル「お昼ねのベル」、ハナロード「王さまのお茶会」をゲーム内で公開しています。それぞれのキャラクターを登録したうえで、ハナハナ系統で共有するかけらを1話につき5こ使い、結果画面の「お話 5こ」から解放できます。ハナハナ→ハナベル→ハナロードの順に解放し、その後は図鑑からも読めます。すでに解放したお話は引き続き読めます。公開条件は `src/data/csv/monsters.csv` で設定しています。

## 原稿を読む

- [No.006〜015：前回作成した10話](story-rewrite-006-015.md)
- [No.016〜045：こおり・ほのお・かみなりの29話](story-rewrite-016-045.md)（既存のNo.043は除外）
- [No.046〜075：水・夜・時計の30話](story-rewrite-046-075.md)
- [No.076〜107：数・ひき算・森の32話](story-rewrite-076-107.md)
- [No.108〜138：石・本・おにぎり・おかし・長さなど31話](story-rewrite-108-138.md)

文章だけ読む場合は上の原稿集へ。アプリで演出も見たい場合は、ストーリー画面の「JSON」から下の各JSONを読み込みます。

ツカマランは専用画像が未設定のため、既存の仮画像と設定をもとに、姿を決めつけない話にしました。

## 図鑑順の一覧

| No. | キャラクター / JSON | タイトル | ページ数 | 作成区分 |
| --- | --- | --- | ---: | --- |
| 001 | [ピコリーフ](../src/data/stories/story-dex-picoleaf.json) | サンプルストーリー | 7 | 既存 |
| 002 | [フタリーフ](../src/data/stories/story-dex-futaleaf.json) | ペットのしんか | 12 | 既存 |
| 003 | [モリリーフ](../src/data/stories/story-dex-morileaf.json) | モリッ！ | 15 | 既存 |
| 004 | [モコタネ](../src/data/stories/story-dex-mokotane.json) | もこもこモコタネ | 13 | 既存 |
| 005 | [モコリーフ](../src/data/stories/story-dex-mokoleaf.json) | もこもこの野望 | 14 | 既存 |
| 006 | [ハネップ](../src/data/stories/story-dex-haneppu.json) | 三歩でただいま | 13 | 前回作成 |
| 007 | [ハナハナ](../src/data/stories/story-dex-hanahana.json) | 朝ごはんは光 | 13 | 前回作成 |
| 008 | [ハナベル](../src/data/stories/story-dex-hanabell.json) | お昼ねのベル | 14 | 前回作成 |
| 009 | [ハナロード](../src/data/stories/story-dex-hanalord.json) | 王さまのお茶会 | 13 | 前回作成 |
| 010 | [コロリン](../src/data/stories/story-dex-kororin.json) | ころがるおふとん | 13 | 前回作成 |
| 011 | [ミドリン](../src/data/stories/story-dex-midorin.json) | ウサギもカメも | 14 | 前回作成 |
| 012 | [ミドリアン](../src/data/stories/story-dex-midorian.json) | 風まかせの名人 | 14 | 前回作成 |
| 013 | [ユキポン](../src/data/stories/story-dex-yukipon.json) | 雪玉のかくれんぼ | 13 | 前回作成 |
| 014 | [ユキロン](../src/data/stories/story-dex-yukiron.json) | りんりん音楽会 | 14 | 前回作成 |
| 015 | [ユキグラン](../src/data/stories/story-dex-yukigran.json) | こわいのはだれ | 13 | 前回作成 |
| 016 | [コオリン](../src/data/stories/story-dex-koorin.json) | 答えはおでこ | 13 | 今回再作成 |
| 017 | [コオリオン](../src/data/stories/story-dex-koorion.json) | 出口と二本の角 | 12 | 今回再作成 |
| 018 | [キラポン](../src/data/stories/story-dex-kirapon.json) | 星のためいき | 12 | 今回再作成 |
| 019 | [ヒョコロ](../src/data/stories/story-dex-hyokoro.json) | おなかのそり | 12 | 今回再作成 |
| 020 | [ヒョクル](../src/data/stories/story-dex-hyokuru.json) | カーブの名人 | 12 | 今回再作成 |
| 021 | [ヒョウガン](../src/data/stories/story-dex-hyogan.json) | 止まるおしごと | 13 | 今回再作成 |
| 022 | [ツルリン](../src/data/stories/story-dex-tsururin.json) | ハートの道 | 12 | 今回再作成 |
| 023 | [スノマル](../src/data/stories/story-dex-sunomaru.json) | 雪玉のおきゃく | 13 | 今回再作成 |
| 024 | [ヒノコロ](../src/data/stories/story-dex-hinokoro.json) | 小さな火の歩はば | 12 | 今回再作成 |
| 025 | [ヒノボウ](../src/data/stories/story-dex-hinobou.json) | 元気な足音 | 13 | 今回再作成 |
| 026 | [ヒノガルド](../src/data/stories/story-dex-hinogard.json) | 火のわの番人 | 13 | 今回再作成 |
| 027 | [メラルン](../src/data/stories/story-dex-merarun.json) | ひみつはぱちぱち | 13 | 今回再作成 |
| 028 | [メラリオン](../src/data/stories/story-dex-merarion.json) | 火花のダンス | 13 | 今回再作成 |
| 029 | [ポックマ](../src/data/stories/story-dex-pokkuma.json) | ぽかぽかのせき | 13 | 今回再作成 |
| 030 | [ヤコリン](../src/data/stories/story-dex-yakorin.json) | ばつの口のまる | 12 | 今回再作成 |
| 031 | [ヤキバニー](../src/data/stories/story-dex-yakibunny.json) | 星のしっぽ | 13 | 今回再作成 |
| 032 | [ヤキバニゴン](../src/data/stories/story-dex-yakibanigon.json) | 火山のひざかけ | 13 | 今回再作成 |
| 033 | [コゲマル](../src/data/stories/story-dex-kogemaru.json) | 石はわらわない | 13 | 今回再作成 |
| 034 | [アチチン](../src/data/stories/story-dex-achichin.json) | ハートのゆけむり | 13 | 今回再作成 |
| 035 | [ビリコロ](../src/data/stories/story-dex-biricoro.json) | 草のあかりや | 12 | 今回再作成 |
| 036 | [ビリラン](../src/data/stories/story-dex-biriran.json) | おどる帰り道 | 13 | 今回再作成 |
| 037 | [ビリビリマン](../src/data/stories/story-dex-biribiriman.json) | 小声のヒーロー | 13 | 今回再作成 |
| 038 | [ライマル](../src/data/stories/story-dex-raimaru.json) | 毛玉のかざり | 12 | 今回再作成 |
| 039 | [ライジンマル](../src/data/stories/story-dex-raijinmaru.json) | 毛玉の天気よほう | 13 | 今回再作成 |
| 040 | [クモリン](../src/data/stories/story-dex-kumorin.json) | 空のおさんぽ先 | 13 | 今回再作成 |
| 041 | [チリチリ](../src/data/stories/story-dex-chirip.json) | 耳の天気よほう | 13 | 今回再作成 |
| 042 | [チリコード](../src/data/stories/story-dex-chirichiri.json) | 光のサイン | 13 | 今回再作成 |
| 043 | [ゴッド・チリ](../src/data/stories/story-dex-godchiri.json) | 我は神なり | 6 | 既存 |
| 044 | [ピコピコ](../src/data/stories/story-dex-pikopiko.json) | 数えるダンス | 13 | 今回再作成 |
| 045 | [ゴロペカ](../src/data/stories/story-dex-goropeka.json) | かみなりのファン | 13 | 今回再作成 |
| 046 | [アワポン](../src/data/stories/story-dex-awapon.json) | ゆれるおひるね | 13 | 今回再作成 |
| 047 | [アワザラシ](../src/data/stories/story-dex-awazarashi.json) | あわのわたり方 | 13 | 今回再作成 |
| 048 | [アワグラン](../src/data/stories/story-dex-awagran.json) | ごはんのベル | 13 | 今回再作成 |
| 049 | [ナミリン](../src/data/stories/story-dex-namirin.json) | なみの先生 | 12 | 今回再作成 |
| 050 | [ナミオウ](../src/data/stories/story-dex-namiou.json) | ひげのしらせ | 13 | 今回再作成 |
| 051 | [プルルンルン](../src/data/stories/story-dex-pururunrun.json) | ぷるぷるのよいん | 12 | 今回再作成 |
| 052 | [シズクチャン](../src/data/stories/story-dex-shizukuchan.json) | 一てきのおしごと | 13 | 今回再作成 |
| 053 | [シズクネキ](../src/data/stories/story-dex-shizurun.json) | 雨の日のステップ | 13 | 今回再作成 |
| 054 | [シズロード](../src/data/stories/story-dex-shizuroad.json) | くねくねあんない | 12 | 今回再作成 |
| 055 | [ポタポン](../src/data/stories/story-dex-potapon.json) | 頭の音楽会 | 13 | 今回再作成 |
| 056 | [ミズキラ](../src/data/stories/story-dex-mizukira.json) | 朝のきらきら | 13 | 今回再作成 |
| 057 | [カゲマル](../src/data/stories/story-dex-kagemaru.json) | 月が二つ | 12 | 今回再作成 |
| 058 | [カゲボウヤ](../src/data/stories/story-dex-kagebouya.json) | かげのおつかい | 12 | 今回再作成 |
| 059 | [カゲオウ](../src/data/stories/story-dex-kageou.json) | 王さまのすそ | 13 | 今回再作成 |
| 060 | [ツキノコ](../src/data/stories/story-dex-tsukinoko.json) | かさの星ひろい | 13 | 今回再作成 |
| 061 | [オオツキノコ](../src/data/stories/story-dex-ootsukinoko.json) | ぴったりの明かり | 12 | 今回再作成 |
| 062 | [ネムリコ](../src/data/stories/story-dex-nemuriko.json) | まくらのかけっこ | 13 | 今回再作成 |
| 063 | [ルミナ](../src/data/stories/story-dex-lumina.json) | 星のおへんじ | 13 | 今回再作成 |
| 064 | [ルミエル](../src/data/stories/story-dex-lumiel.json) | 星の線をたどって | 12 | 今回再作成 |
| 065 | [ルミロード](../src/data/stories/story-dex-lumiroad.json) | 帰り道のマント | 13 | 今回再作成 |
| 066 | [ヨル](../src/data/stories/story-dex-yoru.json) | ころがる石の家 | 13 | 今回再作成 |
| 067 | [ホシミミ](../src/data/stories/story-dex-hoshimimi.json) | 小さなほしぞら | 13 | 今回再作成 |
| 068 | [モコウサギ](../src/data/stories/story-dex-mokousagi.json) | ふわふわの十ぷん | 13 | 今回再作成 |
| 069 | [モココウサギ](../src/data/stories/story-dex-mokokousagi.json) | せーので、もこ | 13 | 今回再作成 |
| 070 | [ラビマジョ](../src/data/stories/story-dex-rabimajo.json) | まほうの休み時間 | 13 | 今回再作成 |
| 071 | [ツブタコ](../src/data/stories/story-dex-tsubutako.json) | 足がいそがしい | 12 | 今回再作成 |
| 072 | [ツルッタコ](../src/data/stories/story-dex-tsuruttako.json) | つるつるのおそうじ | 12 | 今回再作成 |
| 073 | [トケコッコ](../src/data/stories/story-dex-tokekokko.json) | 時計のおなか | 12 | 今回再作成 |
| 074 | [ピロノス](../src/data/stories/story-dex-pironos.json) | 金の羽の一時間 | 12 | 今回再作成 |
| 075 | [ツクヨミ](../src/data/stories/story-dex-tsukuyomi.json) | 時計だらけの休み | 13 | 今回再作成 |
| 076 | [テンピコ](../src/data/stories/story-dex-tenpico.json) | 見せるおみやげ | 13 | 今回再作成 |
| 077 | [テンリル](../src/data/stories/story-dex-tenril.json) | 休けいの足音 | 13 | 今回再作成 |
| 078 | [テンロード](../src/data/stories/story-dex-tenroad.json) | かねの休日 | 13 | 今回再作成 |
| 079 | [マルテン](../src/data/stories/story-dex-maruten.json) | 丸いおともだち | 13 | 今回再作成 |
| 080 | [マルテオン](../src/data/stories/story-dex-maruteon.json) | まどいっぱいの顔 | 13 | 今回再作成 |
| 081 | [イッチョク](../src/data/stories/story-dex-icchoku.json) | お花をよけて | 13 | 今回再作成 |
| 082 | [ソロバン](../src/data/stories/story-dex-soroban.json) | ねむれない音 | 13 | 今回再作成 |
| 083 | [ソロバル](../src/data/stories/story-dex-sorobal.json) | 風の合図ばん | 13 | 今回再作成 |
| 084 | [ソロキング](../src/data/stories/story-dex-soroking.json) | 王さまは木ですか | 13 | 今回再作成 |
| 085 | [カズマル](../src/data/stories/story-dex-kazumaru.json) | ふわりとかくれる | 13 | 今回再作成 |
| 086 | [レインボー](../src/data/stories/story-dex-rainbow.json) | にじのしたく | 13 | 今回再作成 |
| 087 | [サガルン](../src/data/stories/story-dex-sagarun.json) | ただいまのさんぽ | 13 | 今回再作成 |
| 088 | [サガリィ](../src/data/stories/story-dex-sagarii.json) | 光る足のおどり | 13 | 今回再作成 |
| 089 | [サガロード](../src/data/stories/story-dex-sagalord.json) | 王さまの小道 | 13 | 今回再作成 |
| 090 | [ヒキコマ](../src/data/stories/story-dex-hikikoma.json) | おじぎはくるり | 13 | 今回再作成 |
| 091 | [ノコボウ](../src/data/stories/story-dex-nokobou.json) | 頭の小さなかさ | 13 | 今回再作成 |
| 092 | [ノコボルト](../src/data/stories/story-dex-nokobolt.json) | ぴかりと花だん | 13 | 今回再作成 |
| 093 | [クリサル](../src/data/stories/story-dex-kurisaru.json) | しっぽのひも | 13 | 今回再作成 |
| 094 | [クリサージ](../src/data/stories/story-dex-kurisage.json) | しっぽのおしゃれ | 13 | 今回再作成 |
| 095 | [クリガオン](../src/data/stories/story-dex-kurigaon.json) | 大きな手と小石 | 13 | 今回再作成 |
| 096 | [ゼロガードX](../src/data/stories/story-dex-zerogardx.json) | 風よけの休日 | 13 | 今回再作成 |
| 097 | [ヒキネ](../src/data/stories/story-dex-hikine.json) | ぼうしの一まい | 13 | 今回再作成 |
| 098 | [ヒキロン](../src/data/stories/story-dex-hikiron.json) | 形のお手紙 | 14 | 今回再作成 |
| 099 | [ヒキガミ](../src/data/stories/story-dex-hikigami.json) | 風とほうき | 13 | 今回再作成 |
| 100 | [ノコリン](../src/data/stories/story-dex-nokorin.json) | おやつがついてくる | 13 | 今回再作成 |
| 101 | [ノコリオン](../src/data/stories/story-dex-nokorion.json) | ながい空のさんぽ | 13 | 今回再作成 |
| 102 | [ヒキズル](../src/data/stories/story-dex-hikizuru.json) | しっぽのえかき | 13 | 今回再作成 |
| 103 | [ケシパ](../src/data/stories/story-dex-keshipa.json) | 足あととおいかけ | 14 | 今回再作成 |
| 104 | [ケシパル](../src/data/stories/story-dex-keshipal.json) | おそうじ行れつ | 13 | 今回再作成 |
| 105 | [ケシドン](../src/data/stories/story-dex-keshidon.json) | パンはやきません | 13 | 今回再作成 |
| 106 | [ズバギリ](../src/data/stories/story-dex-zubagiri.json) | はこづめの名人 | 14 | 今回再作成 |
| 107 | [コモレビ](../src/data/stories/story-dex-komorebi.json) | 日なたのひっこし | 14 | 今回再作成 |
| 108 | [イシコロ](../src/data/stories/story-dex-ishikoro.json) | 石のふり中です | 12 | 今回再作成 |
| 109 | [イシゴロ](../src/data/stories/story-dex-ishigoro.json) | 帰りもころころ？ | 12 | 今回再作成 |
| 110 | [イシガオン](../src/data/stories/story-dex-ishigaon.json) | 風にも入り口 | 12 | 今回再作成 |
| 111 | [サビマル](../src/data/stories/story-dex-sabimaru.json) | 夕日のわすれもの | 12 | 今回再作成 |
| 112 | [サビゴン](../src/data/stories/story-dex-sabigon.json) | ごつごつの名人 | 12 | 今回再作成 |
| 113 | [スナスナ](../src/data/stories/story-dex-sunasuna.json) | おじぎはあとで | 12 | 今回再作成 |
| 114 | [ガンピロ](../src/data/stories/story-dex-ganpiro.json) | 星のふるさと | 12 | 今回再作成 |
| 115 | [ガンロク](../src/data/stories/story-dex-ganroku.json) | くすぐったい地図 | 12 | 今回再作成 |
| 116 | [ガンテツ](../src/data/stories/story-dex-gantetsu.json) | ばんざいのわけ | 12 | 今回再作成 |
| 117 | [マルイシ](../src/data/stories/story-dex-maruishi.json) | 何のれつですか | 12 | 今回再作成 |
| 118 | [キラメキサマ](../src/data/stories/story-dex-kiramekisama.json) | あいさつはお早めに | 12 | 今回再作成 |
| 119 | [えほんちゃん](../src/data/stories/story-dex-ehonchan.json) | もう一ページだけ | 12 | 今回新規作成 |
| 120 | [えほんせんし](../src/data/stories/story-dex-ehonsenshi.json) | まもりすぎの本 | 12 | 今回新規作成 |
| 121 | [えほん王](../src/data/stories/story-dex-ehonou.json) | 王さまの一言 | 12 | 今回新規作成 |
| 122 | [かばんばん](../src/data/stories/story-dex-kabanban.json) | 先に行くかばん | 12 | 今回新規作成 |
| 123 | [ケシケシクン](../src/data/stories/story-dex-keshikeshikun.json) | 小さくなった名人 | 12 | 今回新規作成 |
| 124 | [ケシリーナ](../src/data/stories/story-dex-keshirina.json) | まっ白のおめかし | 12 | 今回新規作成 |
| 125 | [ケシロボット](../src/data/stories/story-dex-keshirobot.json) | のこすモード | 12 | 今回新規作成 |
| 126 | [ツカマラン](../src/data/stories/story-dex-tukamaran.json) | 名前を聞いただけ | 12 | 今回新規作成 |
| 127 | [ニギリン](../src/data/stories/story-dex-nigirin.json) | のりの帰り道 | 12 | 今回新規作成 |
| 128 | [ニギリマン](../src/data/stories/story-dex-nigiriman.json) | 力いっぱいどうぞ | 12 | 今回新規作成 |
| 129 | [オニニギリ](../src/data/stories/story-dex-oninigiri.json) | こわいやくなのに | 12 | 今回新規作成 |
| 130 | [カケタマ](../src/data/stories/story-dex-kaketama.json) | からの中で九九 | 12 | 今回新規作成 |
| 131 | [カケルドリ](../src/data/stories/story-dex-kakerudori.json) | おなかの教科書 | 12 | 今回新規作成 |
| 132 | [グリフォーン](../src/data/stories/story-dex-gurifoon.json) | 一口の大きさ | 12 | 今回新規作成 |
| 133 | [パンダンサー](../src/data/stories/story-dex-pandanser.json) | おやつのリズム | 12 | 今回新規作成 |
| 134 | [アマケーキ](../src/data/stories/story-dex-amacake.json) | クリームのおめかし | 12 | 今回新規作成 |
| 135 | [アママッチ](../src/data/stories/story-dex-amamatch.json) | 三本そろって | 12 | 今回新規作成 |
| 136 | [ケーキング](../src/data/stories/story-dex-caking.json) | 王さま、聞こえる？ | 12 | 今回新規作成 |
| 137 | [ミリミリ星人](../src/data/stories/story-dex-mirimiriseijin.json) | 一ミリのおつかい | 12 | 今回新規作成 |
| 138 | [センチモンキー](../src/data/stories/story-dex-centimonkey.json) | バナナまで何センチ | 12 | 今回新規作成 |
