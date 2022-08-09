## Audience
`ra audience join <raceId>` <br>
permission : `raceassist.commands.audience.join` <br>
観客に自分を追加します

`ra audience leave <raceId>` <br>
permission : `raceassist.commands.audience.leave` <br>
観客から自分を削除します

`ra audience list <raceId>` <br>
permission : `raceassist.commands.audience.list` <br>
観客の一覧を表示

## Place
`ra place central <raceId>` <br>
permission : `raceassist.commands.place.central` <br>
レースの中心点を設定

`ra place degree <raceId>` <br>
permission : `raceassist.commands.place.degree` <br>
レースのゴールの角度を設定(立っている場所基準90度刻み)

`ra place finish` <br>
permission : `raceassist.commands.place.finish` <br>
レースの内周、外周の設定の終了

`ra place lap <raceId> <lap>` <br>
permission : `raceassist.commands.place.lap` <br>
レースのラップ数を指定

`ra place reverse <raceId>` <br>
permission : `raceassist.commands.place.reverse` <br>
レースの走行方向の向きを反転

`ra place set <raceId> <type>` <br>
permission : `raceassist.commands.place.set` <br>
レース場の内周、外周を指定

## Player
`ra player add <raceId> <playerName>` <br>
permission : `raceassist.commands.player.add` <br>
騎手を追加

`ra player delete <raceId>` <br>
permission : `raceassist.commands.player.delete` <br>
騎手をすべて削除

`ra player list <raceId>` <br>
permission : `raceassist.commands.player.list` <br>
騎手の一覧を表示

`ra player remove <raceId> <playerName>` <br>
permission : `raceassist.commands.player.remove` <br>
騎手を削除

## Race
`ra race start <raceId>` <br>
permission : `raceassist.commands.race.start` <br>
レースを開始

`ra race stop <raceId>` <br>
permission : `raceassist.commands.race.stop` <br>
レースの停止

`ra race debug <raceId>` <br>
permission : `raceassist.commands.race.debug` <br>
レースのデバッグ

## Bet
`ra bet can <raceId> <type>` <br>
permission : `raceassist.commands.bet.can` <br>
対象のレースに対して賭けが可能か変更します

`ra bet delete <raceId>` <br>
permission : `raceassist.commands.bet.delete` <br>
賭けを削除します

`ra bet list <raceId>` <br>
permission : `raceassist.commands.bet.list` <br>
賭けの一覧を表示します

`ra bet open <raceId>` <br>
permission : `raceassist.commands.bet.open` <br>
賭けをすることのできる画面を開くことができます

`ra bet rate <raceId> <rate>` <br>
permission : `raceassist.commands.bet.rate` <br>
賭けのレートを変更します

`ra bet revert all <raceId>` <br>
permission : `raceassist.commands.bet.revert.all` <br>
すべての人に返金します

`ra bet revert row <raceId> <row>` <br>
permission : `raceassist.commands.bet.revert.row` <br>
指定した番号の賭けを返金

`ra bet sheet <raceId> <sheet>` <br>
permission : `raceassist.commands.bet.sheet` <br>
spreadsheetを登録します

`ra bet return <raceId> <playerName>` <br>
permission : `raceassist.commands.bet.return.jockey` <br>
払い戻しを行います

## Setting
`ra setting create <raceId>` <br>
permission : `raceassist.commands.setting.create` <br>
レースの作成

`ra setting delete <raceId>` <br>
permission : `raceassist.commands.setting.delete` <br>
レースの削除

`ra setting copy <raceId_1> <raceId_2>` <br>
permission : `raceassist.commands.setting.copy` <br>
レース1のsheetId、賭けリスト以外をすべてコピーします

`ra setting staff add <raceId> <playerName>` <br>
permission : `raceassist.commands.setting.staff` <br>
スタッフを追加します

`ra setting staff list <raceId>` <br>
permission : `raceassist.commands.setting.staff` <br>
スタッフを削除します

`ra setting staff remove <raceId> <playerName>` <br>
permission : `raceassist.commands.setting.staff` <br>
スタッフを表示します

## Help
`ra help` <br>
permission : `raceassist.command.help` <br>
ヘルプを表示します

`ra help <tag>` <br>
permission : `raceassist.command.help` <br>
タグ(Audience , Place など )のヘルプを表示します

## Horse
`ra horse ownerDelete` <br>
permission : `raceassist.command.ownerdelete` <br>
現在見ている自分の馬のオーナーを削除します