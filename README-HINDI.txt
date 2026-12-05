YOGESH SERVICES – COMPLETE MENU + FUTURE ADD-ON PACKAGE

इस ZIP में क्या है:
1. index.html — मुख्य वेबसाइट की मौजूदा फाइल, जिसमें केवल मेनू में “🧩 नए फीचर” लिंक जोड़ा गया है।
2. module-catalog/index.html — नए मॉड्यूल की सूची और एडमिन द्वारा लिंक जोड़ने का पेज।
3. addon-kit/MODULE-TEMPLATE/ — भविष्य में नया मॉड्यूल बनाने का starter template।
4. addon-kit/rules/ — Firebase Database Rules का example और सुरक्षा निर्देश।

GITHUB पर अपलोड:
- ZIP को extract करें।
- इसके अंदर की सभी चीजें अपने GitHub repository Yogesh-Services-Work के ROOT में upload करें।
- index.html को root में replace करना होगा ताकि मुख्य मेनू में नया लिंक दिखे। बाकी पुराने folders/files को delete या replace न करें।
- module-catalog नाम का folder root में upload होगा।
- addon-kit folder भी root में रहेगा; यह भविष्य के modules बनाने का template है।
- GitHub Pages deploy होने के बाद मुख्य वेबसाइट के मेनू में “🧩 नए फीचर” खुलेगा।

नए फीचर को बाद में जोड़ने का तरीका:
1. addon-kit/MODULE-TEMPLATE की कॉपी बनाकर नया folder नाम दें, जैसे inventory या reports।
2. उस folder के index.html में MODULE_SLUG और MODULE_TITLE बदलें। MODULE_SLUG unique lowercase English रखें।
3. केवल नया folder GitHub repository के root में upload करें। पुराने index.html या पुराने module folders को दोबारा बदलने की जरूरत नहीं।
4. वेबसाइट के “नए फीचर” लिंक पर जाएँ, Admin login करें और नए module का नाम तथा पूरा URL जोड़ें।
5. हर module का डेटा Firebase Realtime Database में modulesData/<MODULE_SLUG>/ के अंदर अलग सेव होगा। Catalog links moduleCatalog में सेव होंगे।

URL उदाहरण:
मुख्य वेबसाइट: https://yk940910.github.io/Yogesh-Services-Work/
नए फीचर: https://yk940910.github.io/Yogesh-Services-Work/module-catalog/
नया inventory module: https://yk940910.github.io/Yogesh-Services-Work/inventory/

महत्वपूर्ण Firebase सुरक्षा:
- ZIP upload करने से Firebase Database Rules अपने-आप publish नहीं होते।
- addon-kit/rules/README-RULES.txt में दिया snippet मौजूदा rules देखकर merge करें; पूरा पुराना rules JSON बिना जाँचे replace न करें।
- Root-level .read/.write true रहने पर child-level सुरक्षा नियम बेअसर हो सकते हैं।
- Firebase Rules लागू और test किए बिना cloud data सुरक्षा या write success को verified न मानें।
- हर module का वास्तविक काम/फॉर्म/फीचर उसके उपयोग के अनुसार अलग से विकसित करना होगा; template एक generic starter है।

सुरक्षा/सावधानी:
- यह package source code है, GitHub पर upload करने के लिए तैयार है; ChatGPT ने इसे आपके GitHub account में deploy नहीं किया है।
- पुराने folders को ZIP extract करते समय delete न करें। केवल दिए गए files/folders को add/replace करें।


बुकिंग स्टेटस (मोबाइल नंबर से)
- ग्राहक को सिर्फ वही 10 अंकों का मोबाइल नंबर डालना है जो बुकिंग में दिया था।
- उसी नंबर से जुड़ी सभी बुकिंग और उनका मौजूदा स्टेटस दिखेगा; बुकिंग नंबर/PIN की जरूरत नहीं।
- नई बुकिंग बनते समय Firebase में public/phoneTracking/<10-digit-mobile>/<booking-id> पर स्टेटस इंडेक्स सेव होता है। एडमिन द्वारा बुकिंग सेव/अपडेट करने पर यह इंडेक्स अपडेट होता है।
- पहले से मौजूद पुरानी बुकिंगें अगली बार एडमिन द्वारा बुकिंग सेव/अपडेट करने पर फोन इंडेक्स में जुड़ेंगी।
- जरूरी: मोबाइल नंबर अकेले से स्टेटस दिखाने का अर्थ है कि जिस किसी को ग्राहक का मोबाइल नंबर पता हो, वह उसकी बुकिंग स्थिति देख सकता है।
- Firebase Realtime Database Rules में public/phoneTracking के लिए ग्राहक को read और बुकिंग सेव करने वाले मौजूदा client flow को write अनुमति होनी चाहिए। मौजूदा rules देखे बिना पूरे rules को replace न करें।


नया अपडेट (बुकिंग फोटो और मेंबर कंट्रोल)
--------------------------------------
1. ग्राहक बुकिंग फॉर्म में काम की अधिकतम 3 फोटो जोड़ सकता है। फोटो अपने आप JPEG में छोटी (लगभग 220 KB प्रति फोटो तक) करके बुकिंग के साथ Firebase Realtime Database में सेव होती हैं।
2. एडमिन लॉगिन के बाद बुकिंग सूची में “फोटो देखें / मैनेज करें” बटन से फोटो देख सकता है और अलग-अलग फोटो हटा सकता है। हटाने का बदलाव Firebase में सेव होता है।
3. हेल्पर/टीम मेंबर जोड़ना, एडिट करना, फोटो बदलना और हटाना केवल निर्धारित एडमिन UID से लॉगिन होने पर ही संभव है। सामान्य विज़िटर को कंट्रोल पैनल/मेंबर जोड़ने के बटन नहीं दिखते; सीधे फ़ंक्शन चलाने पर भी एडमिन जाँच होती है।
4. मेंबर का नाम, भूमिका, स्थिति और फोटो सार्वजनिक टीम सेक्शन में दिखते हैं; मेंबर का मोबाइल नंबर सार्वजनिक टीम सूची में नहीं दिखता। मोबाइल नंबर निजी हेल्पर रिकॉर्ड में रहता है।
5. फोटो Firebase Storage में नहीं, Firebase Realtime Database में compressed image data के रूप में सेव होती हैं; इसलिए इस फीचर के लिए Storage upload/billing सेटअप नहीं जोड़ा गया है। Realtime Database Rules में मौजूदा public booking write, admin-only booking read/write, और admin-only private/helpers व public/site writes की अनुमति सही होनी चाहिए। Rules देखे बिना उन्हें बदलें नहीं।
6. यह पैकेज तैयार है; GitHub पर अपलोड और लाइव Firebase परीक्षण अभी आपको करना होगा।
