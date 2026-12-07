# Tala: AI Note Taker (libre)

Mag-record sa phone, tapos gagawa ang AI ng eksaktong transcript (Taglish/English/Filipino, may label kung sino ang nagsasalita) at ng notes: buod, action items (sino, ano, kailan), key points, desisyon, at mga bukas na tanong. Pwede ka ring magtanong tungkol sa usapan.

## Mga file
- `index.html`: ang buong app
- `manifest.json`, `sw.js`, `icons/`: para ma-install ito sa phone na parang totoong app

## Hakbang 1: Kumuha ng libreng Gemini API key (2 minuto)
1. Buksan ang https://aistudio.google.com/apikey at mag-sign in gamit ang Google account.
2. I-tap ang **Create API key** at kopyahin ito (nagsisimula sa `AIza…`).

## Hakbang 2: I-host nang libre (isang beses lang, mas madali sa computer)

### Option A: Netlify Drop (pinakamabilis)
1. I-unzip ang `tala-notetaker.zip`.
2. Buksan ang https://app.netlify.com/drop at gumawa ng libreng account.
3. I-drag ang buong **tala-notetaker** folder sa page.
4. Makakakuha ka ng link, hal. `https://xxxx.netlify.app`. Iyan na ang app mo.

### Option B: GitHub Pages
1. Gumawa ng libreng account sa github.com, tapos **New repository**, pangalan `tala`, Public.
2. **Add file → Upload files** at i-drag ang lahat ng laman ng folder (kasama ang `icons`).
3. **Settings → Pages → Branch: main → Save**.
4. Pagkalipas ng 1 minuto: `https://USERNAME.github.io/tala/`

## Hakbang 3: I-install sa phone
1. Buksan ang link sa **Chrome** (Android) o **Safari** (iPhone).
2. Android: menu ⋮, tapos **Add to Home screen / Install app**. iPhone: Share, tapos **Add to Home Screen**.
3. Buksan ang Tala, pumunta sa **Settings**, i-paste ang API key, at pindutin ang **I-save at i-test**.

## Mga tip para mas accurate
- Ilagay ang **Context** bago o habang nagre-record: mga pangalan ng tao, paksa, at mga termino (hal. "BIR 2307, OPEX, Sir Reyes"). Ito ang pinakamalaking tulong para tama ang spelling.
- Ilagay ang phone sa gitna ng mesa, malapit sa nagsasalita, at malayo sa aircon o electric fan.
- Panatilihing bukas ang screen habang nagre-record (kusa itong hindi namamatay habang nasa app).
- Pagkatapos, gamitin ang **Transcript → Palitan ang pangalan ng mga speaker** para gawing totoong pangalan ang "Speaker 1".
- Kung lumampas sa libreng limit (error 429), maghintay ng ilang minuto o pumili ng ibang model sa Settings.
- Mga recording na hanggang 1 oras ay ayos. Kung mas mahaba, hatiin sa dalawa.

## Privacy
- Ang audio at notes ay naka-save **sa phone mo lang** (walang server ang app).
- Kapag pinroseso, ipinapadala ang audio sa Google Gemini. Sa **libreng tier, maaaring gamitin ng Google ang data** para pagbutihin ang serbisyo nila. Para sa kumpidensyal na usapan (client data, HR, legal), i-on ang billing sa Google AI Studio. Sa paid tier, hindi ginagamit ang data sa training, at mura ito (ilang piso bawat oras ng audio).
- Ang **Live dictation** ay gumagana nang walang key pero mas mababa ang accuracy, at hindi nito sine-save ang audio.

## Kung naputol
Naka-save ang recording kada 5 segundo. Kapag nag-crash o naisara ang app habang nagre-record, mare-recover ito sa susunod na pagbukas.
