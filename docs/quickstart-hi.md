# Omna त्वरित शुरुआत (हिंदी)

अंग्रेज़ी में दिए गए मूल चरणों के लिए [README का Install और Try it in 30 seconds अनुभाग](../README.md#install-macos-apple-silicon-linux-x86_64aarch64) देखें।

## 1. Omna इंस्टॉल करें

macOS Apple Silicon या Linux x86_64/aarch64 पर टर्मिनल में चलाएँ:

```sh
curl -fsSL https://omna.dev/cli/install.sh | bash
```

यह `uv` के माध्यम से `omna` कमांड इंस्टॉल करता है, Claude Code को कॉन्फ़िगर करता है और proxy शुरू करता है।

यदि आप installer script को चलाने से पहले पढ़ना चाहते हैं, तो उसे डाउनलोड करके देख सकते हैं:

```sh
curl -fsSL https://omna.dev/cli/install.sh -o install.sh && less install.sh
```

## 2. Proxy शुरू करें

यदि proxy पहले से नहीं चल रहा है, तो उसे background में शुरू करें:

```sh
omna start -d
```

## 3. स्थिति जाँचें

पुष्टि करें कि Omna चल रहा है:

```sh
omna status
```

आउटपुट में local proxy के running होने की पुष्टि करें। Proxy का local address `http://127.0.0.1:7788` है।

## 4. पहला masking परीक्षण करें

केवल नकली उदाहरण डेटा का उपयोग करके masking जाँचें:

```sh
omna mask "email jane.doe@example.com, key AKIAIOSFODNN7EXAMPLE, phone 212-555-0199"
```

आउटपुट में email, key और phone number की जगह masked placeholders दिखने चाहिए, उदाहरण के लिए `[EMAIL_1]` और `[PHONE_1]`।

**महत्वपूर्ण:** परीक्षण में कभी भी अपना असली password, API key, email address या निजी जानकारी न डालें।

अगर masking अपेक्षा के अनुसार काम नहीं करती, तो `omna status` चलाकर proxy की स्थिति जाँचें और फिर `omna log` से हाल की request का receipt देखें।

अधिक जानकारी के लिए [अंग्रेज़ी README](../README.md) देखें।
