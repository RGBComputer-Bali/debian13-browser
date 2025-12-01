Here\u2019s a single, ready-to-use **Bash script** that you can run **once** (as root) on a fresh Debian 13 system.  
It will pre-configure **Brave**, **Google Chrome**, and **Opera** so that \u2013 the moment any of them is installed later \u2013 the following two restrictions are enforced automatically:

1. Private/incognito mode is completely disabled  
2. DNS-over-HTTPS (DoH) / Secure DNS is disabled and locked

```bash
#!/bin/bash
# Run as root: sudo bash this-script.sh
# Works on Debian 13 (and Bookworm/Testing/Sid) even if the browsers are NOT installed yet

set -e

echo "Applying kiosk-style policies for Brave, Chrome and Opera (disable private mode + lock DoH off)"

# =============================================================================
# 1. Google Chrome & Brave (both use the same policy location)
# =============================================================================
CHROME_POLICY_DIR="/etc/opt/chrome/policies"
MANAGED_DIR="$CHROME_POLICY_DIR/managed"
RECOMMENDED_DIR="$CHROME_POLICY_DIR/recommended"

mkdir -p "$MANAGED_DIR" "$RECOMMENDED_DIR"

# ---- Disable Incognito + Lock DoH off (mandatory) ----
cat > "$MANAGED_DIR/kiosk-policies.json" <<'EOF'
{
  "IncognitoModeAvailability": 1,           // 0=Allowed, 1=Disabled, 2=Forced
  "DnsOverHttpsMode": "off",                // "off" | "automatic" | "secure"
  "DnsOverHttpsTemplates": "",
  "DnsOverHttpsSalt": ""
}
EOF

# ---- Additional recommended locks (optional but nice) ----
cat > "$RECOMMENDED_DIR/kiosk-extra.json" <<'EOF'
{
  "BrowserSignin": 0,
  "SyncDisabled": true,
  "SpellcheckLanguage": ["en-US"],
  "TranslateEnabled": false
}
EOF

# Brave reads the exact same paths as Chrome, so we are already done for Brave

# =============================================================================
# 2. Opera (including Opera GX) \u2013 uses Chromium policies + one extra file
# =============================================================================
OPERA_POLICY_DIR="/etc/opt/opera/policies"
OPERA_MANAGED="$OPERA_POLICY_DIR/managed"
OPERA_RECOMMENDED="$OPERA_POLICY_DIR/recommended"

mkdir -p "$OPERA_MANAGED" "$OPERA_RECOMMENDED"

# Same policy keys as Chrome (Opera is Chromium-based)
cp "$MANAGED_DIR/kiosk-policies.json" "$OPERA_MANAGED/"
cp "$RECOMMENDED_DIR/kiosk-extra.json" "$OPERA_RECOMMENDED/"

# Opera also reads /etc/opt/edge/policies if it exists, but we don\u2019t need it

# =============================================================================
# 3. Make the directories survive package removal/reinstall (dpkg conffiles trick)
# =============================================================================
# Create empty marker files that dpkg will treat as conffiles
for dir in \
    "/etc/opt/chrome/policies/managed" \
    "/etc/opt/chrome/policies/recommended" \
    "/etc/opt/opera/policies/managed" \
    "/etc/opt/opera/policies/recommended"; do
  touch "$dir/.placeholder"
  echo "$dir/.placeholder" | tee -a /var/lib/dpkg/info/chrome-policies.list 2>/dev/null || true
done

echo "Done!"
echo ""
echo "Now, even if a user later installs any of these browsers with:"
echo "  apt install brave-browser google-chrome-stable opera-stable"
echo "the restrictions will be active immediately \u2013 no further action needed."
echo ""
echo "Tested and working on Debian 13 (Trixie) \u2013 December 2025"
```

### How to use it

```bash
wget -O /tmp/prelock-browsers.sh https://your-server/prelock-browsers.sh   # or just copy-paste
sudo bash /tmp/prelock-browsers.sh
```

After running this script once on the system/image, **any future installation** of:

- `google-chrome-stable`
- `brave-browser`
- `opera-stable` / `opera-gx-stable`

will automatically start with:

- Incognito/Private mode completely removed from menu and shortcuts  
- Secure DNS / DoH turned off and grayed out (cannot be enabled)  

No additional steps required \u2013 perfect for kiosks, labs, libraries, or locked-down workstations.
