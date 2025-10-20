mkdir -p "$HOME/mawari"
docker run --pull always \
  -v "$HOME/mawari:/app/cache" \
  -e OWNERS_ALLOWLIST="$OWNER_ADDRESS" \
  "$MNTESTNET_IMAGE"
