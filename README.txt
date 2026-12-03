အသုံးစာရင်း App

ဖုန်းထဲ ထည့်နည်း (တစ်ကြိမ်သာ လုပ်ရန်)
App ကို internet ပေါ် (https) တစ်ခါ တင်ရပါမည်။ zip ကို ဖုန်းထဲ ဖြည်ပြီး index.html ဖွင့်ရုံဖြင့် မရပါ။

1. app.netlify.com တွင် အခမဲ့ account ဖွင့်ပါ။
2. app.netlify.com/drop ကိုဖွင့်ပြီး finance-app.zip ကို ထည့်ပါ (ကွန်ပျူတာဖြင့် ပိုလွယ်သည်)။
3. ရလာသော ...netlify.app link ကို ဖုန်းတွင် ဖွင့်ပါ။
   Password တောင်းလျှင် / private ဖြစ်နေလျှင် Netlify ထဲတွင် project ကို public ပြောင်းပါ။
4. Android (Chrome): "ဖုန်းထဲ ထည့်မည်" ခလုတ်ကိုနှိပ်ပါ၊ သို့မဟုတ် ⋮ > Add to Home screen / Install app
   iPhone (Safari): Share > Add to Home Screen
5. တစ်ခါဖွင့်ပြီးနောက် internet မရှိလည်း သုံးနိုင်သည်။

သတိပြုရန်
- စာရင်းကို ဖုန်းထဲတွင်သာ သိမ်းသည်။ ဆက်တင် > Backup ကို ပုံမှန်လုပ်ပါ။
- Link (domain) ပြောင်းလျှင် စာရင်းအဟောင်း မပါလာပါ။ Backup လုပ်ပြီး Restore လုပ်ပါ။
- PIN သည် data ကို encrypt မလုပ်ပါ။

Cloud Sync (မသုံးလည်းရ)
1. console.firebase.google.com တွင် project ဖန်တီး၊ Web App ထည့်ပါ။
2. Authentication > Email/Password ဖွင့်ပါ။ Authorized domains တွင် သင့် netlify.app domain ထည့်ပါ။
3. Firestore database ဖန်တီးပြီး firestore.rules ကို Publish လုပ်ပါ။
4. App > ဆက်တင် > Cloud Sync တွင် firebaseConfig ကူးထည့်၊ သိမ်း၊ Register / Login လုပ်ပါ။
- Account တစ်ခုလျှင် document တစ်ခုတည်း (1 MB ကန့်သတ်) သုံးသဖြင့် စာရင်း ထောင်ဂဏန်းများလာလျှင် ပြန်ပြင်ရန်လိုမည်။

App ကို ပြင်ပြီး ပြန်တင်လျှင် sw.js ထဲရှိ CACHE version ကို တိုးပါ။
