# Claude Instructions for links-backend

## Important: MySQL UTF-8 Encoding

When updating MySQL database with Chinese/Japanese/non-ASCII text via Docker, **DO NOT use heredoc directly**. It will cause encoding corruption (mojibake).

### Correct Method

1. Write SQL to a file first
2. Copy file to container
3. Execute with `--default-character-set=utf8mb4`

```bash
# 1. Write SQL file
cat > /tmp/fix.sql << 'EOF'
SET NAMES utf8mb4;
UPDATE Links SET Title = '中文標題' WHERE Id = 1;
EOF

# 2. Copy and execute
docker compose cp /tmp/fix.sql db:/tmp/fix.sql
docker compose exec -T db sh -c 'mysql -u root -p"$MYSQL_ROOT_PASSWORD" --default-character-set=utf8mb4 links < /tmp/fix.sql'
```

See `docs/mysql-encoding-fix.md` for full details.

## Database Access

- MySQL runs in Docker container `db`
- Database name: `links`
- Use environment variable `$MYSQL_ROOT_PASSWORD` for root access

## Luna 規則（2026-12-18，AI 必讀）

1. **大檔案放 Spaces**：影片、圖片、音檔等媒體檔案一律放 DigitalOcean Spaces bucket `cute33`，不要放 VPS 本機 disk；資料庫裡的連結用 Spaces URL，不要用本機連結（api.*/本機路徑）。
2. **短劇不上小說**：短劇只上唱秋短劇頁（novel.vividcats.org/zht/dramas），永遠不要上成小說或小說章節；既有短劇小說頁保持未發布。
3. **GA 統整一個**：Google Analytics 只用統整資源 `G-BVEHLK2T7L`，新站/改站都用這個，不要新開 GA 資源或帳號。
4. **手機遊戲 UI 極簡**：中央不要有字/UI 擋住遊戲畫面；提示與任務收進小圓按鈕、點了才展開；HUD 貼邊縮小，大部分畫面留給遊戲本體。
5. **部署方式**：GitHub Actions build → GHCR → VPS pull，不要在 VPS 上 build 重型 image；改伺服器前先備份、改後驗證；計畫性維護要事前在遊戲內公告。
