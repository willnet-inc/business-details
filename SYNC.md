# 技術顧問サービス詳細の同期

`README.md` がサイトに掲載する原稿です。初回は willnet-corporate-site の main に、原稿のコピー `src/data/business-details.md` と、それを表示する `/business-details/` のページを追加します。

fine-grained personal access token の発行時は、Resource owner に `willnet-inc` を選び、Repository access を `willnet-corporate-site` に限定して、Contents に Read and write を付与します。組織でトークンの承認が必要な場合は、承認後に同期できます。トークンの所有者には、サイト側のブランチ保護ルールのもとで main に直接コミットできる権限が必要です。business-details の Settings → Secrets and variables → Actions で、repository secret `CORPORATE_SITE_CONTENTS_TOKEN` に登録してください。

business-details の main で原稿を更新すると、GitHub Actions がサイト側の原稿を更新し、そのコミットを契機に既存の GitHub Pages デプロイが動きます。本文が同じ場合はコミットを作りません。トークンの更新後などに再同期するには、Actions → Sync business details → Run workflow から main を指定してください。
