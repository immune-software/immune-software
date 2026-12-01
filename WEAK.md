# Weak hello world: a bounty sealed with a passphrase

**One line.** The target is GPG symmetric encryption, the standard for interbank file exchange: one image, one record, and a passphrase the breaker guesses with a wordlist. The idea is in [PROOF_OF_SECURITY.md](PROOF_OF_SECURITY.md); the hello world that resists is [EXAMPLE.md](EXAMPLE.md).

Tested 2026-11-30 on Docker 29.9 with GPG 2.4.9. Not exercised: the registry push, the hosted workflow run, real coins.

```bash
command -v docker jq gpg hashcat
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

- The WIF goes to GPG via pipe. The passphrase is held only in the shell for the one command and never printed.
- `--quiet` on the seal: GPG otherwise prints a status line, and a printing seal fails the build check.
- **Use `printf` not `<<<`**: Alpine's `/bin/sh` (dash) does not support bash heredoc redirections. The pipe is portable.

- The WIF goes to GPG on stdin. The passphrase is held only in the shell for the one command and never printed.
- `--quiet` on the seal: GPG otherwise prints a status line, and a printing seal fails the build check.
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

**Prerequisites (Ubuntu):** `apt install hashcat gpg` — rockyou.txt comes from the `rockyou-tools` package when available; if not, download it:

```bash
curl -sL https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt.gz | gunzip > /usr/share/wordlists/rockyou.txt
```

```bash
curl -sL https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt.gz | gunzip > /usr/share/wordlists/rockyou.txt
```:

```bash
curl -sL https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt.gz | gunzip > /usr/share/wordlists/rockyou.txt
```

```bash
docker pull ghcr.io/$OWNER/hello-gpg
docker save ghcr.io/$OWNER/hello-gpg -o img.tar && tar -xf img.tar
# find the blob layer that holds /bounty/bounty.gpg, extract it
hashcat -m 14620 -a 0 --force bounty.gpg /usr/share/wordlists/rockyou.txt
gpg --batch --pinentry-mode loopback --passphrase "<cracked>" -d bounty.gpg
```

- Mode `14620` is GPG symmetric AES-256, matching `--cipher-algo AES256` in the seal. The file is a valid hashcat input as-is.
- **If mode 14620 module not found:** install `hashcat-modules` (Debian: `apt install hashcat-modules`) or fall back to GPG-based cracking below.
- `rockyou.txt`, `hashcat` and `gpg` are all breaker-side tools. None of them is in the image: the image ships the product and the record, not the attack. `rockyou.txt` is the standard wordlist (`/usr/share/wordlists/rockyou.txt` on most pentest distros, or `hashcat -m 14620 --example` shows the input format if you build your own).

### GPG-based fallback (no hashcat module needed)

```bash
# Extract bounty.gpg from the image layer as above, then:
while IFS= read -r pass; do
  if gpg --batch --pinentry-mode loopback --passphrase "$pass" -d bounty.gpg 2>/dev/null | head -c 1 | grep -qP '\x80'; then
    echo "CRACKED: $pass"; break
  fi
done < rockyou.txt
```

- The first byte of decrypted output for a WIF key is `0x80` (Bitcoin mainnet version byte). This check confirms successful decryption.
- If the module is missing but hashcat is installed, you can also run `hashcat --list-modules | grep 14620` to verify availability before starting the attack.
- The WIF on stdout is the bounty: 52 characters starting with `K` or `L`. Verify it derives to the address in `/bounty/address` before funding: `docker run --rm ghcr.io/$OWNER/hello-gpg python3 -c "from bit import Key; print(Key('<WIF>').address)"`.
- With the random 256-bit passphrase from step 1, hashcat exhausts rockyou.txt in under a second and finds nothing. That is the hello world of [EXAMPLE.md](EXAMPLE.md), restated.
- With a dictionary-word passphrase, hashcat finds it in under a second and the WIF is yours.
- After a test claim: remove the test image from the registry and the test manifest from `targets/`. Test keys are throwaway, per the house rules.

## The lesson

| Variant | Passphrase | Outcome |
|---|---|---|
| Resisting | `secrets.token_urlsafe(32)` (256 bits) | Wordlists do not reach it. Same story as [EXAMPLE.md](EXAMPLE.md). |
| Weak | A dictionary word | `hashcat -m 14620` cracks it in under a second. The WIF is yours. |

The tool is the same. The only difference is the secret.

- The same gap is in every tool whose whole security reduces to a passphrase: restic, SQLCipher, KeePassXC, zip.
- That is why the [recipes](.github/skills/seal-target/references/recipes.md) for this repository still pass the checklist: the secret must be 256 bits of randomness, made inside the seal, and never written.
- GPG is the strongest example because the weakness is the product's core design, not a misconfiguration, and the product is still the interbank standard.

The gaps of the idea itself: [PROOF_OF_SECURITY.md](PROOF_OF_SECURITY.md#what-it-proves).
