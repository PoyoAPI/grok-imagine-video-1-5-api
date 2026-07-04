# Grok Imagine Video 1.5 cURL Examples

Use these requests to submit a generation task and poll for the result.

## Image To Video

```bash
export POYO_API_KEY="YOUR_POYO_API_KEY_HERE"
export POYO_BASE_URL="https://api.poyo.ai"

curl --fail-with-body --request POST \
  --url "$POYO_BASE_URL/api/generate/submit" \
  --header "Authorization: Bearer $POYO_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "grok-imagine-video-1.5",
  "input": {
    "prompt": "Animate this product concept as a short social video draft. Slow camera push-in, realistic lighting, no brand logo, no text, no watermark.",
    "image_urls": [
      "https://example.com/product-reference.png"
    ],
    "resolution": "720p",
    "duration": 6
  }
}'
```

Store the returned `data.task_id`, then poll:

```bash
curl --fail-with-body --request GET \
  --url "$POYO_BASE_URL/api/generate/status/task-unified-example" \
  --header "Authorization: Bearer $POYO_API_KEY"
```

## Lower-Cost Draft

```json
{
  "model": "grok-imagine-video-1.5",
  "input": {
    "prompt": "Short motion draft from the reference image, subtle parallax, no logo, no text, no watermark.",
    "image_urls": [
      "https://example.com/product-reference.png"
    ],
    "resolution": "480p",
    "duration": 5
  }
}
```

## Expected Submit Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "not_started",
    "created_time": "2026-07-04T08:00:00"
  }
}
```

## Expected Status Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "finished",
    "progress": 100,
    "files": [
      {
        "file_url": "https://storage.poyo.ai/generated/output-file",
        "file_type": "media"
      }
    ],
    "error_message": null
  }
}
```
