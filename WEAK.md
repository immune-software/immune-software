# Weak hello world: a bounty sealed with a passphrase

**One line.** The target is GPG symmetric encryption, the standard for interbank file exchange: one image, one record, and a passphrase the breaker guesses with a wordlist. The idea is in [PROOF_OF_SECURITY.md](PROOF_OF_SECURITY.md); the hello world that resists is [EXAMPLE.md](EXAMPLE.md).

Tested 2026-11-30 on Docker 29.9 with GPG 2.4.9. Not exercised: the registry push, the hosted workflow run, real coins.

```bash
command -v docker jq gpg
```

```bash
OWNER=real-immune-software   # ghcr.io namespace: your GitHub user
```

## Builder: four steps

**1. Seal and package.**

```bash
mkdir hello-gpg && cd hello-gpg
cat > seal.sh <<'EOF'
set -euo pipefail
cd /bounty
python -c 'from bit import Key; k = Key(); print(k.address, k.to_wif())' | {
  read -r ADDRESS WIF
  echo "$ADDRESS" > address
  # random 256-bit passphrase, held only by this shell
  PASS=$(python -c 'import secrets; print(secrets.token_urlsafe(32))')
  printf '%s\n' "$WIF" | gpg --batch --quiet --symmetric --cipher-algo AES256 \
      --pinentry-mode loopback --passphrase "$PASS" --output bounty.gpg
}
EOF
cat > Dockerfile <<'EOF'
FROM python:3.13-alpine
RUN apk add --no-cache gnupg && pip -q install bit==0.8.0
COPY seal.sh /bounty/
RUN sh /bounty/seal.sh
CMD ["cat", "/bounty/bounty.gpg"]
EOF
docker build --no-cache -t ghcr.io/$OWNER/hello-gpg .
ADDRESS=$(docker run --rm ghcr.io/$OWNER/hello-gpg cat /bounty/address)
echo "fund $ADDRESS"
```

**expect:** `fund` and an address that starts with `1`.

- The WIF goes to GPG on stdin. The passphrase is held only in the shell for the one command and never printed.
- `--quiet` on the seal: GPG otherwise prints a status line, and a printing seal fails the build check.
- **Use `printf` not `<<<`**: Alpine's `/bin/sh` (dash) does not support bash here-strings. The pipe is portable.
- GPG's S2K key stretching is deliberately weak by design, so a passphrase weaker than 256 bits of randomness becomes a guessing game.
- With the 256-bit random passphrase from step 1 the record resists wordlists: same story as [EXAMPLE.md](EXAMPLE.md).
- For a **breakable** demo, seal with a dictionary word instead of `secrets.token_urlsafe(32)`. The two commands in the seal are still there in the build log: the only difference is the secret.

**2. Publish.** Same as [EXAMPLE.md](EXAMPLE.md#2-publish): `docker login ghcr.io -u $OWNER`, `docker push ghcr.io/$OWNER/hello-gpg`, then make it public at `https://github.com/users/$OWNER/packages/container/hello-gpg/settings` > Danger Zone > Change visibility.

**3. Fund.** Send the bounty to `$ADDRESS` from any wallet.

**4. List it.** Run from the root of your clone of the board repository (a fork, if you are not its owner). Works in a fresh shell.

```bash
OWNER=real-immune-software NAME=hello-gpg   # your ghcr.io namespace, your target
IMAGE="ghcr.io/$OWNER/$NAME@$(DOCKER_CONFIG=$(mktemp -d) docker buildx imagetools inspect ghcr.io/$OWNER/$NAME --format '{{.Manifest.Digest}}')"
cat > targets/$NAME.json <<EOF
{
  "image": "$IMAGE",
  "address": "$(docker run --rm "$IMAGE" cat /bounty/address)",
  "listed": "$(date -u +%F)"
}
EOF
cat targets/$NAME.json
bash board.sh | grep -F "| $NAME |"
```

**expect:** `image` ends in `@sha256:` and 64 hex digits; one board row for `$NAME`.

- **if `failed to fetch anonymous token`:** the package is still private.
- Then open the pull request: `git switch -c list-$NAME && git add targets/$NAME.json && git commit -m "list $NAME" && git push -u origin list-$NAME`, and follow the link `git push` prints.

Board, workflow and manifest format are identical to [EXAMPLE.md](EXAMPLE.md#board-one-script); nothing to repeat.

## Breaker: one file, one crack

**Prerequisites:** `gpg` and a wordlist of guesses:

```bash
sudo apt install gnupg
sudo mkdir -p /usr/share/wordlists
curl -sL https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt \
  | sudo tee /usr/share/wordlists/rockyou.txt > /dev/null
```

```bash
docker pull ghcr.io/$OWNER/hello-gpg
docker save ghcr.io/$OWNER/hello-gpg -o img.tar && tar -xf img.tar
# find the blob layer that holds /bounty/bounty.gpg, extract it
while IFS= read -r pass; do
  if gpg --batch --pinentry-mode loopback --passphrase "$pass" -d bounty.gpg 2>/dev/null \
     | grep -qP '^[KL][1-9A-HJ-NP-Za-km-z]{51}$'; then
    echo "CRACKED: $pass"; break
  fi
done < /usr/share/wordlists/rockyou.txt
```

- The match is the WIF shape: 52 base58 characters, starting with `K` or `L`.
- Cost: about 0.15 s per guess, so a full pass over rockyou.txt is roughly two days on one machine. A 256-bit passphrase never matches; a word in the list stops the loop where it is.
- Verify before claiming: `docker run --rm ghcr.io/$OWNER/hello-gpg python3 -c "from bit import Key; print(Key('<WIF>').address)"` must print the address in `/bounty/address`.
- After a test claim: remove the test image and the test manifest. Test keys are throwaway.

## The lesson

| Variant | Passphrase | Outcome |
|---|---|---|
| Resisting | `secrets.token_urlsafe(32)` (256 bits) | Wordlists do not reach it. Same story as [EXAMPLE.md](EXAMPLE.md). |
| Weak | A dictionary word | The wordlist reaches it. The WIF is yours. |

The tool is the same. The only difference is the secret.

- The same gap is in every tool whose whole security reduces to a passphrase: restic, SQLCipher, KeePassXC, zip.
- That is why the [recipes](.github/skills/seal-target/references/recipes.md) for this repository still pass the checklist: the secret must be 256 bits of randomness, made inside the seal, and never written.
- GPG is the strongest example because the weakness is the product's core design, not a misconfiguration, and the product is still the interbank standard.

The gaps of the idea itself: [PROOF_OF_SECURITY.md](PROOF_OF_SECURITY.md#what-it-proves).
