SHARP YOUR MIND — COMPLETE PHONE WEBSITE PACK

FILES
- index.html: पूरा गेम
- manifest.webmanifest: PWA/install जानकारी
- sw.js: बेसिक ऑफलाइन cache
- icons/: वेबसाइट आइकन

ANDROID PHONE से GitHub Pages पर प्रकाशित करने के चरण:
1. ZIP को फोन में Extract करें।
2. GitHub पर अपनी repository खोलें।
3. पुरानी index.html हटाएं/replace करें और इस पैक की index.html repository के मुख्य पेज (root) में अपलोड करें।
4. manifest.webmanifest, sw.js और icons फोल्डर भी root में अपलोड करें।
5. ध्यान दें: फाइलें किसी अंदर वाले folder में न रहें। मुख्य पेज पर index.html, manifest.webmanifest, sw.js और icons folder दिखने चाहिए।
6. Repository > Settings > Pages > Build and deployment में Deploy from a branch चुनें; Branch: main और Folder: /(root) चुनकर Save करें।
7. Pages द्वारा दिया गया URL खोलें। GitHub Pages पर बदलाव आने में कुछ मिनट लग सकते हैं। Chrome में hard refresh करें या cache साफ करके फिर खोलें।

IMPORTANT:
- यह static website pack है; login नाम/अवतार केवल उसी फोन/ब्राउज़र में सेव होता है। इसमें असली ईमेल/पासवर्ड, cloud account या cross-device sync नहीं है।
- Memory, Puzzle, Math और Bot Battle बिना online server के चलने के लिए बनाए गए हैं।
- Online Battle शुरुआती PeerJS prototype है; public release से पहले dedicated backend, security, reconnect और multiplayer testing जरूरी है।
- कोई भी developer 100% यह वादा नहीं कर सकता कि हर फोन/नेटवर्क पर कभी समस्या नहीं आएगी। पहले GitHub Pages पर जांचें।
- Play Store पर डालने के लिए अलग से signed Android App Bundle (AAB), Play Console और Google की वर्तमान नीतियों का पालन करना होगा।
- Password, OTP या signing key किसी के साथ साझा न करें।
