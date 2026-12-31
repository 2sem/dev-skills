---
name: ios-privacy-manifest-hygiene
description: "Author and validate iOS PrivacyInfo.xcprivacy files per Apple TN3181 to prevent App Store Connect ITMS-91064 and ITMS-91056 binary rejections."
---

# iOS Privacy Manifest Hygiene (`PrivacyInfo.xcprivacy`)

Prevent App Store Connect binary rejections (`ITMS-91064: Invalid tracking information`, `ITMS-91056: Invalid privacy manifest`) whenever creating, editing, or auditing an iOS app's `PrivacyInfo.xcprivacy`.

## When to Use
- Adding `PrivacyInfo.xcprivacy` to an iOS app target.
- Editing `NSPrivacyTracking`, `NSPrivacyTrackingDomains`, `NSPrivacyCollectedDataTypes`, or `NSPrivacyAccessedAPITypes`.
- Auditing an iOS release before archiving or fixing an `ITMS-91064` / `ITMS-91056` rejection.

## 1. Tracking Keys Rule (Apple TN3181 — prevents `ITMS-91064`)

`ITMS-91064` validates the invariant between `NSPrivacyTracking` and `NSPrivacyTrackingDomains`:

| `NSPrivacyTracking` | `NSPrivacyTrackingDomains` | Valid? | Notes |
| --- | --- | --- | --- |
| `false` | **Key omitted** | **Valid (recommended)** | Use whenever the app's own code does not directly contact tracking domains |
| Key omitted | Key omitted | Valid | Equivalent when no tracking domains are contacted |
| `true` | Non-empty array of bare hostnames (`example.com`) | Valid | Only if app code directly contacts those tracking domains |
| `true` | Empty array (`<array/>`) | **INVALID (`ITMS-91064`)** | Never ship `true` with an empty domain list |
| `false` | Empty array (`<array/>`) | **Avoid (rejected in practice)** | Remove the `NSPrivacyTrackingDomains` key instead |
| `false` | Non-empty array | **INVALID (`ITMS-91064`)** | Contradictory declaration |
| `true` | URLs with scheme, path, query, or trailing slash | **INVALID (`ITMS-91064`)** | Must be bare domain/subdomain only (no `https://`, `/path`, `?q`) |

### Crucial Gotchas
- **Third-party ad/analytics SDKs (AdMob, Firebase, etc.)**: Do **not** set `NSPrivacyTracking = true` or copy SDK tracking domains into the **app's** `PrivacyInfo.xcprivacy`. Each SDK ships its own bundled `PrivacyInfo.xcprivacy` that Xcode aggregates into the Privacy Report.
- **ATT blocking side effect**: Any domain listed in `NSPrivacyTrackingDomains` is **blocked by iOS** when the user denies App Tracking Transparency. Listing an API or non-tracking domain breaks app networking for users who tap "Ask App Not to Track".
- **Consistency with `NSPrivacyCollectedDataTypes`**: When `NSPrivacyTracking` is `false` on the app target, keep `NSPrivacyCollectedDataTypeTracking` set to `false` on app-level entries and declare only data the app itself collects (e.g. non-tracking analytics).

## 2. Reference Template (App Using AdMob / Firebase + `UserDefaults`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>NSPrivacyTracking</key>
	<false/>
	<key>NSPrivacyCollectedDataTypes</key>
	<array>
		<dict>
			<key>NSPrivacyCollectedDataType</key>
			<string>NSPrivacyCollectedDataTypeDeviceID</string>
			<key>NSPrivacyCollectedDataTypeLinked</key>
			<false/>
			<key>NSPrivacyCollectedDataTypeTracking</key>
			<false/>
			<key>NSPrivacyCollectedDataTypePurposes</key>
			<array>
				<string>NSPrivacyCollectedDataTypePurposeAnalytics</string>
			</array>
		</dict>
		<dict>
			<key>NSPrivacyCollectedDataType</key>
			<string>NSPrivacyCollectedDataTypeProductInteraction</string>
			<key>NSPrivacyCollectedDataTypeLinked</key>
			<false/>
			<key>NSPrivacyCollectedDataTypeTracking</key>
			<false/>
			<key>NSPrivacyCollectedDataTypePurposes</key>
			<array>
				<string>NSPrivacyCollectedDataTypePurposeAnalytics</string>
			</array>
		</dict>
	</array>
	<key>NSPrivacyAccessedAPITypes</key>
	<array>
		<dict>
			<key>NSPrivacyAccessedAPIType</key>
			<string>NSPrivacyAccessedAPICategoryUserDefaults</string>
			<key>NSPrivacyAccessedAPITypeReasons</key>
			<array>
				<string>CA92.1</string>
			</array>
		</dict>
	</array>
</dict>
</plist>
```

## 3. Common Required-Reason API Codes (`NSPrivacyAccessedAPITypes`)

Include only categories the app's own code calls:
- `NSPrivacyAccessedAPICategoryUserDefaults` → `CA92.1` (app-only preferences/state)
- `NSPrivacyAccessedAPICategoryFileTimestamp` → `C617.1` (files inside app container)
- `NSPrivacyAccessedAPICategoryDiskSpace` → `E174.1` (check space before writing)
- `NSPrivacyAccessedAPICategorySystemBootTime` → `35F9.1` (measure elapsed time inside app)

## 4. Mandatory Validation Check (Syntax + TN3181 Semantics)

Parsing XML alone (`plistlib.load` or `plutil -lint`) does **not** catch `ITMS-91064`. Always run this semantic check before committing or archiving:

```sh
python3 - <<'PY'
import plistlib, re, sys

path = "Resources/PrivacyInfo.xcprivacy"
with open(path, "rb") as f:
    d = plistlib.load(f)

tracking = d.get("NSPrivacyTracking")
domains = d.get("NSPrivacyTrackingDomains")

if tracking is not None and not isinstance(tracking, bool):
    sys.exit("FAIL: NSPrivacyTracking must be a boolean")
if domains is not None and not isinstance(domains, list):
    sys.exit("FAIL: NSPrivacyTrackingDomains must be an array of strings")
if tracking is True and not domains:
    sys.exit("FAIL (ITMS-91064): NSPrivacyTracking=true requires non-empty NSPrivacyTrackingDomains")
if not tracking and domains is not None:
    sys.exit("FAIL (TN3181): omit NSPrivacyTrackingDomains when NSPrivacyTracking is false/absent")
if domains:
    host_re = re.compile(r"^[A-Za-z0-9.-]+\.[A-Za-z]{2,}$")
    for dom in domains:
        if not isinstance(dom, str) or not host_re.match(dom):
            sys.exit(f"FAIL (ITMS-91064): invalid tracking domain '{dom}' (use bare hostname only)")

print("PASS:", path)
PY
```
