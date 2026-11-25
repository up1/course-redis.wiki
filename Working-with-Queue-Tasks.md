# Working with Queue/Tasks

## Urls
```
https://example.com
https://www.wikipedia.org
https://www.python.org
https://github.com
```


## Producer
```
#!/usr/bin/env bash
# Producer: push every URL from a file into a Redis list (the queue).
# Usage: ./producer.sh [urls_file]
set -euo pipefail

REDIS_HOST="${REDIS_HOST:-127.0.0.1}"
REDIS_PORT="${REDIS_PORT:-6379}"
QUEUE="${QUEUE:-url_queue}"
URL_FILE="${1:-urls.txt}"

rcli() { redis-cli -h "$REDIS_HOST" -p "$REDIS_PORT" "$@"; }

[[ -f "$URL_FILE" ]] || { echo "File not found: $URL_FILE" >&2; exit 1; }

count=0
while IFS= read -r url || [[ -n "$url" ]]; do
  [[ -z "$url" || "$url" == \#* ]] && continue   # skip blanks and comments
  rcli RPUSH "$QUEUE" "$url" > /dev/null          # RPUSH = append to tail
  count=$((count + 1))
done < "$URL_FILE"

echo "Pushed $count URLs to '$QUEUE'. Queue length: $(rcli LLEN "$QUEUE")"
```

## Consumer
```
#!/usr/bin/env bash
# Consumer: pop URLs from the Redis list one by one and process each.
# Uses BLPOP so it waits for new items instead of busy-polling.
# Usage: ./consumer.sh
set -uo pipefail

REDIS_HOST="${REDIS_HOST:-127.0.0.1}"
REDIS_PORT="${REDIS_PORT:-6379}"
QUEUE="${QUEUE:-url_queue}"
TIMEOUT="${TIMEOUT:-5}"   # seconds to wait for an item; 0 = wait forever

rcli() { redis-cli -h "$REDIS_HOST" -p "$REDIS_PORT" "$@"; }

process_url() {
  local url="$1"
  # Replace with your real work (crawl, scrape, etc.)
  local code
  code=$(curl -s -o /dev/null -m 10 -w '%{http_code}' -- "$url" || true)
  echo "[$(date +%T)] $code  $url"
}

echo "Consumer started, waiting on '$QUEUE' (Ctrl+C to stop)..."
while true; do
  # BLPOP returns 2 lines: key name, then value. Empty on timeout.
  result=$(rcli --raw BLPOP "$QUEUE" "$TIMEOUT")
  if [[ -z "$result" ]]; then
    echo "Queue empty after ${TIMEOUT}s, exiting."
    break
  fi
  url=$(sed -n '2p' <<< "$result")
  process_url "$url"
done
```

## Run
```
# terminal 1: start the consumer (waits for work)
./consumer.sh

# terminal 2: push the URLs
./producer.sh urls.txt
```
