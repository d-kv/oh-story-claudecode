# Резервный график API

Используется только в том случае, если нет встроенного инструмента генерации графиков или автор требует использования API. GPT-Image-2.6 возвращает base64, `response_format` не передается. Если у вас нет эталонного изображения, вы получите изображение Винсента. Если у вас есть эталонное изображение, вы получите изображение, если сделаете снимок.

## переменные среды

| переменная | Требуется | По умолчанию | Описание |
|:-----|:----:|:-----|:-----|
| `GPT_IMAGE_API_KEY` | Да | — | Ключ API для OpenAI или совместимого агента |
| `GPT_IMAGE_BASE_URL` | | `https://api.openai.com/v1` | Измените это при использовании совместимого прокси. |
| `GPT_IMAGE_MODEL` | | `gpt-image-2.6-sunburst` | Высокое качество изображения по умолчанию и точный текст; быстрая итерация может охватывать `gpt-image-2.6-flare` |
| `GPT_IMAGE_SIZE` | | `1024x1536` | Официальный интерфейс использует `1024x1536` для вертикальной версии (совместим с `1024x1024`/`1024x1536`/`1536x1024`/`auto`); Загруженные изображения формата 3:4 обрезаются и экспортируются со входа. Шаг 5. |
| `BOOK_DIR` | Да | — | Верхний уровень `封面/`, в соответствии с местом сохранения, определяемым входом «Сбор информации». |
| `PROMPT` | Да | — | Полное слово-подсказку для входа прописывается по шаблону. |
| `REF_IMAGE` | | — | Укажите локальный путь или URL-адрес изображения; после установки используйте изображение для создания изображения. |

## Изображение Винсента (без эталонного изображения)

```bash
set -euo pipefail
: "${GPT_IMAGE_API_KEY:?缺 GPT_IMAGE_API_KEY}" "${PROMPT:?缺 PROMPT}" "${BOOK_DIR:?缺 BOOK_DIR}"
BASE_URL="${GPT_IMAGE_BASE_URL:-https://api.openai.com/v1}"
MODEL="${GPT_IMAGE_MODEL:-gpt-image-2.6-sunburst}"
SIZE="${GPT_IMAGE_SIZE:-1024x1536}"

mkdir -p "$BOOK_DIR/封面"
i=1; while [ -f "$BOOK_DIR/封面/封面_v${i}.png" ]; do i=$((i+1)); done
OUT="$BOOK_DIR/封面/封面_v${i}.png"
RESP=$(mktemp)
trap 'rm -f "$RESP"' EXIT

# jq 拼 JSON 避免引号/换行/中文转义问题
BODY=$(jq -n --arg m "$MODEL" --arg p "$PROMPT" --arg s "$SIZE" '{model:$m, prompt:$p, size:$s}')

curl -fsS --max-time 180 --retry 2 --retry-delay 5 \
  "$BASE_URL/images/generations" \
  -H "Authorization: Bearer $GPT_IMAGE_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$BODY" > "$RESP"

if jq -e '.error' "$RESP" >/dev/null 2>&1; then jq '.error' "$RESP" >&2; exit 1; fi
# // empty 配合 -s 检查，避免空字段写出假 PNG
jq -er '.data[0].b64_json // empty' "$RESP" | base64 --decode > "$OUT"
[ -s "$OUT" ] || { echo "empty or malformed output: $OUT" >&2; head -c 300 "$RESP" >&2; exit 1; }

printf '%s\n' "$PROMPT" > "${OUT%.png}.prompt.txt"
file "$OUT"; ls -lt "$BOOK_DIR/封面/"
```

## Рисование картинок (с опорными картинками)

`/v1/images/edits` использует `multipart/form-data`, текст использует `--form-string`, а изображения используют `-F image=@path;type=MIME` (без заголовка JSON). Переменные среды такие же, как указано выше, за исключением `REF_IMAGE`.

```bash
set -euo pipefail
: "${GPT_IMAGE_API_KEY:?缺 GPT_IMAGE_API_KEY}" "${PROMPT:?缺 PROMPT}" "${BOOK_DIR:?缺 BOOK_DIR}" "${REF_IMAGE:?缺 REF_IMAGE}"
BASE_URL="${GPT_IMAGE_BASE_URL:-https://api.openai.com/v1}"
MODEL="${GPT_IMAGE_MODEL:-gpt-image-2.6-sunburst}"
SIZE="${GPT_IMAGE_SIZE:-1024x1536}"

mkdir -p "$BOOK_DIR/封面"
i=1; while [ -f "$BOOK_DIR/封面/封面_v${i}.png" ]; do i=$((i+1)); done
OUT="$BOOK_DIR/封面/封面_v${i}.png"
RESP=$(mktemp); REF_TMP=""
trap '[ -n "$REF_TMP" ] && rm -f "$REF_TMP"; rm -f "$RESP"' EXIT

case "$REF_IMAGE" in
  http://*|https://*)
    REF_TMP=$(mktemp); curl -fsSL --max-time 60 -o "$REF_TMP" "$REF_IMAGE"; REF_LOCAL="$REF_TMP" ;;
  *)
    [ -f "$REF_IMAGE" ] || { echo "参考图不存在: $REF_IMAGE" >&2; exit 1; }; REF_LOCAL="$REF_IMAGE" ;;
esac

# 探测 MIME 避免无后缀临时文件按 octet-stream 被拒收
REF_MIME=$(file --mime-type -b "$REF_LOCAL" 2>/dev/null || true)
case "$REF_MIME" in
  image/png|image/jpeg|image/webp) ;;
  *) case "${REF_IMAGE%%\?*}" in *.jpg|*.jpeg|*.JPG|*.JPEG) REF_MIME=image/jpeg;; *.webp|*.WEBP) REF_MIME=image/webp;; *) REF_MIME=image/png;; esac ;;
esac

curl -fsS --max-time 240 --retry 2 --retry-delay 5 \
  "$BASE_URL/images/edits" \
  -H "Authorization: Bearer $GPT_IMAGE_API_KEY" \
  --form-string "model=$MODEL" \
  --form-string "size=$SIZE" \
  --form-string "prompt=$PROMPT" \
  -F "image=@$REF_LOCAL;type=$REF_MIME" > "$RESP"

if jq -e '.error' "$RESP" >/dev/null 2>&1; then jq '.error' "$RESP" >&2; exit 1; fi
jq -er '.data[0].b64_json // empty' "$RESP" | base64 --decode > "$OUT"
[ -s "$OUT" ] || { echo "empty or malformed output: $OUT" >&2; head -c 300 "$RESP" >&2; exit 1; }

printf '%s\n' "$PROMPT" > "${OUT%.png}.prompt.txt"
printf '%s\n' "$REF_IMAGE" > "${OUT%.png}.ref.txt"
file "$OUT"; ls -lt "$BOOK_DIR/封面/"
```
