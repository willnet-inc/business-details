# 技術顧問サービス詳細の同期

`README.md` がサイトに掲載する原稿です。初回は willnet-corporate-site の main に、原稿のコピー `src/data/business-details.md` と、それを表示する `/business-details/` のページを追加します。

次に、willnet-corporate-site だけを対象とする fine-grained personal access token を発行し、Contents に Read and write を付与します。トークンの所有者には同リポジトリの main を更新する権限が必要です。business-details の Settings → Secrets and variables → Actions で、repository secret `CORPORATE_SITE_CONTENTS_TOKEN` に登録してください。

business-details の main で原稿を更新すると、GitHub Actions がサイト側の原稿を更新し、そのコミットを契機に既存の GitHub Pages デプロイが動きます。本文が同じ場合はコミットを作りません。トークンの更新後などに再同期するには、Actions → Sync business details → Run workflow から main を指定してください。
