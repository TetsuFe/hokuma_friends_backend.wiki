|メソッド|URI|説明|認証|例|
|---|---|---|---|---|
|GET|/api/gacha/platinum|ガチャ結果のキャラクターidを返す|あり|{'characterId: 1}|
|GET|/api/myCharacters|プレイヤーが所持しているキャラクターidリストを返す|あり|{"myCharacters": [1,2]}|
|POST|api/questResult/updateQuestClearStatus|クエストの結果を更新し、返す|あり|{"user_id":1, "questId":1,"isCleared":true}
|GET|/api/questResult/index|プレイヤーのクエスト結果リストを返す|あり|{"questResults": ...}|