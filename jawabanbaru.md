# Shan, The Cards Say...
### Fortune Content Guide

---

## App Context

| Field | Value |
|---|---|
| **App name** | Shan, The Cards Say... |
| **Subtitle** | The cards are on your side (he wasn't) |
| **Subject** | A woman named Shan |
| **Zodiac sign** | Pisces |
| **Emotional context** | Recently went through a breakup |
| **Tone** | Positive, warm, gently playful, a little sassy — never bitter |
| **Purpose** | A once-a-day tarot-style fortune to start her morning on a good note |
| **Language** | English |

---

## Instructions for the AI / Developer

- Show **one** fortune per day (random pick, or one per calendar day).
- Each fortune is self-contained and safe to display on its own.
- Keep the voice consistent: supportive first, funny second. Confidence over comfort.
- Do **not** promise things about the ex coming back or about a new relationship — the healing is about *her*, not him.
- Pisces cues (water, intuition, dreams, softness, empathy) are woven in lightly; don't overdo the astrology jargon.
- Fields per fortune: `id`, `card` (a tarot card name for flavor), `title`, `fortune` (the main line), `micro_action` (a tiny doable thing for the day).

---

## The 20 Fortunes

### 1
- **Card:** The Star
- **Title:** Refill Your Own Cup
- **Fortune:** As a Pisces, you feel everything twice as deep — today, aim all that feeling back at yourself. The stars checked your bank account and said the overpriced matcha latte is fully justified.
- **Micro-action:** Buy the fancy drink. Sit. Enjoy it slowly, phone face-down.

### 2
- **Card:** The Sun
- **Title:** Glow Is the Best Revenge
- **Fortune:** Your skin barrier is thriving, unlike a certain someone's decision-making. Today you radiate the kind of soft, quiet glow that doesn't need an audience.
- **Micro-action:** Do the full skincare routine you keep skipping.

### 3
- **Card:** The Empress
- **Title:** Main Character, Always
- **Fortune:** You were never the side plot, Shan. You're the whole story — he was just a poorly-written chapter you've already turned the page on.
- **Micro-action:** Wear something that makes *you* feel expensive today.

### 4
- **Card:** Ace of Cups
- **Title:** New Cup, New Feelings
- **Fortune:** Water signs know a spilled cup can always be refilled. Today something small and sweet pours a little joy back into your chest.
- **Micro-action:** Try a café or drink you've never had before.

### 5
- **Card:** Strength
- **Title:** Softness Is Strength
- **Fortune:** Being gentle after being hurt isn't weakness — it's the bravest thing a Pisces can do. Today your kindness comes home to *you*.
- **Micro-action:** Say one kind thing to yourself in the mirror. Out loud. Yes, really.

### 6
- **Card:** The Moon
- **Title:** Trust the Gut
- **Fortune:** Your intuition has been right about more than you give it credit for — including how that ended. Today, follow the quiet little voice; it's on your side.
- **Micro-action:** Make one small decision today purely on instinct.

### 7
- **Card:** Wheel of Fortune
- **Title:** The Plot Turns
- **Fortune:** Everything cycles, and this chapter is closing right on schedule. Today the wheel turns toward something lighter — you'll feel it by afternoon.
- **Micro-action:** Rearrange one tiny corner of your space. Fresh angle, fresh energy.

### 8
- **Card:** Queen of Cups
- **Title:** Emotionally Rich, Not Emotionally Available (to Him)
- **Fortune:** Your big heart is a feature, not a flaw. Today you get to be soft with everyone who actually deserves it — starting with yourself.
- **Micro-action:** Message a friend who always makes you laugh.

### 9
- **Card:** Six of Cups
- **Title:** Little Cute Things
- **Fortune:** Joy doesn't have to be big to count. Today the universe is hiding happiness in something small, pastel, and a little bit silly.
- **Micro-action:** Buy or look at something purely because it's cute. No other reason needed.

### 10
- **Card:** The Chariot
- **Title:** Moving Forward, Softly
- **Fortune:** You don't have to race toward "over it." Today you move at your own tide — Pisces don't sprint, they flow — and you're further along than you think.
- **Micro-action:** Take a short walk with no destination.

### 11
- **Card:** Temperance
- **Title:** Balance Is Brewing
- **Fortune:** The dust is settling, and calm is quietly coming back. Today feels a little more like *your* rhythm again.
- **Micro-action:** Make yourself a warm drink at home, unhurried.

### 12
- **Card:** The High Priestess
- **Title:** You Already Know
- **Fortune:** Deep down you already knew your worth — the breakup just cleared the fog around it. Today that knowing feels a little louder.
- **Micro-action:** Write down one thing you deserve. Keep it where you'll see it.

### 13
- **Card:** Nine of Pentacles
- **Title:** Your Own Little Luxury
- **Fortune:** You don't need anyone to buy you nice things — you've got you. Today, treating yourself is not a splurge, it's self-respect.
- **Micro-action:** Add that skincare item you keep eyeing to your cart. It's allowed.

### 14
- **Card:** The Hermit
- **Title:** Cozy Alone, Not Lonely
- **Fortune:** Solitude and loneliness are not the same thing. Today your own company is warm, quiet, and genuinely good.
- **Micro-action:** Give yourself 20 minutes of peace with no notifications.

### 15
- **Card:** Ace of Wands
- **Title:** A Tiny Spark
- **Fortune:** Something you'd set aside starts to feel interesting again. Today a little spark of "ooh, I want to do that" comes back to life.
- **Micro-action:** Do five minutes of a hobby you've been neglecting.

### 16
- **Card:** Ten of Cups
- **Title:** Your People
- **Fortune:** The love that actually matters never left — it's in your friends, your rituals, your quiet mornings. Today you feel held by the right people.
- **Micro-action:** Plan something small with someone who loves you.

### 17
- **Card:** Judgement
- **Title:** Level-Up Loading
- **Fortune:** You're not the same person you were before all this — you're becoming a clearer, stronger version. Today you get a glimpse of her.
- **Micro-action:** Name one way you've grown in the last month.

### 18
- **Card:** The World
- **Title:** A Full Circle Feeling
- **Fortune:** One era is complete, and completion is a good thing. Today there's a quiet sense that you're standing on solid ground again.
- **Micro-action:** Take a deep breath and notice you're okay. Right now, in this moment.

### 19
- **Card:** Eight of Cups
- **Title:** Walking Away Was the Glow-Up
- **Fortune:** Leaving what didn't serve you was never a loss — it was you choosing yourself. Today that choice quietly pays you back.
- **Micro-action:** Unfollow, mute, or tidy one thing that drains you. Small cleanse.

### 20
- **Card:** Page of Cups
- **Title:** Stay Open, Stay Soft
- **Fortune:** The best part of a tender heart is that it heals *and* stays open. Today a small, unexpected sweetness finds its way to you — let it in.
- **Micro-action:** Say yes to one nice little thing today, even if it surprises you.

---

## Optional: JSON Version for Easy Import

```json
[
  { "id": 1, "card": "The Star", "title": "Refill Your Own Cup", "fortune": "As a Pisces, you feel everything twice as deep — today, aim all that feeling back at yourself. The stars checked your bank account and said the overpriced matcha latte is fully justified.", "micro_action": "Buy the fancy drink. Sit. Enjoy it slowly, phone face-down." },
  { "id": 2, "card": "The Sun", "title": "Glow Is the Best Revenge", "fortune": "Your skin barrier is thriving, unlike a certain someone's decision-making. Today you radiate the kind of soft, quiet glow that doesn't need an audience.", "micro_action": "Do the full skincare routine you keep skipping." },
  { "id": 3, "card": "The Empress", "title": "Main Character, Always", "fortune": "You were never the side plot, Shan. You're the whole story — he was just a poorly-written chapter you've already turned the page on.", "micro_action": "Wear something that makes you feel expensive today." },
  { "id": 4, "card": "Ace of Cups", "title": "New Cup, New Feelings", "fortune": "Water signs know a spilled cup can always be refilled. Today something small and sweet pours a little joy back into your chest.", "micro_action": "Try a café or drink you've never had before." },
  { "id": 5, "card": "Strength", "title": "Softness Is Strength", "fortune": "Being gentle after being hurt isn't weakness — it's the bravest thing a Pisces can do. Today your kindness comes home to you.", "micro_action": "Say one kind thing to yourself in the mirror. Out loud. Yes, really." },
  { "id": 6, "card": "The Moon", "title": "Trust the Gut", "fortune": "Your intuition has been right about more than you give it credit for — including how that ended. Today, follow the quiet little voice; it's on your side.", "micro_action": "Make one small decision today purely on instinct." },
  { "id": 7, "card": "Wheel of Fortune", "title": "The Plot Turns", "fortune": "Everything cycles, and this chapter is closing right on schedule. Today the wheel turns toward something lighter — you'll feel it by afternoon.", "micro_action": "Rearrange one tiny corner of your space. Fresh angle, fresh energy." },
  { "id": 8, "card": "Queen of Cups", "title": "Emotionally Rich, Not Emotionally Available (to Him)", "fortune": "Your big heart is a feature, not a flaw. Today you get to be soft with everyone who actually deserves it — starting with yourself.", "micro_action": "Message a friend who always makes you laugh." },
  { "id": 9, "card": "Six of Cups", "title": "Little Cute Things", "fortune": "Joy doesn't have to be big to count. Today the universe is hiding happiness in something small, pastel, and a little bit silly.", "micro_action": "Buy or look at something purely because it's cute. No other reason needed." },
  { "id": 10, "card": "The Chariot", "title": "Moving Forward, Softly", "fortune": "You don't have to race toward 'over it.' Today you move at your own tide — Pisces don't sprint, they flow — and you're further along than you think.", "micro_action": "Take a short walk with no destination." },
  { "id": 11, "card": "Temperance", "title": "Balance Is Brewing", "fortune": "The dust is settling, and calm is quietly coming back. Today feels a little more like your rhythm again.", "micro_action": "Make yourself a warm drink at home, unhurried." },
  { "id": 12, "card": "The High Priestess", "title": "You Already Know", "fortune": "Deep down you already knew your worth — the breakup just cleared the fog around it. Today that knowing feels a little louder.", "micro_action": "Write down one thing you deserve. Keep it where you'll see it." },
  { "id": 13, "card": "Nine of Pentacles", "title": "Your Own Little Luxury", "fortune": "You don't need anyone to buy you nice things — you've got you. Today, treating yourself is not a splurge, it's self-respect.", "micro_action": "Add that skincare item you keep eyeing to your cart. It's allowed." },
  { "id": 14, "card": "The Hermit", "title": "Cozy Alone, Not Lonely", "fortune": "Solitude and loneliness are not the same thing. Today your own company is warm, quiet, and genuinely good.", "micro_action": "Give yourself 20 minutes of peace with no notifications." },
  { "id": 15, "card": "Ace of Wands", "title": "A Tiny Spark", "fortune": "Something you'd set aside starts to feel interesting again. Today a little spark of 'ooh, I want to do that' comes back to life.", "micro_action": "Do five minutes of a hobby you've been neglecting." },
  { "id": 16, "card": "Ten of Cups", "title": "Your People", "fortune": "The love that actually matters never left — it's in your friends, your rituals, your quiet mornings. Today you feel held by the right people.", "micro_action": "Plan something small with someone who loves you." },
  { "id": 17, "card": "Judgement", "title": "Level-Up Loading", "fortune": "You're not the same person you were before all this — you're becoming a clearer, stronger version. Today you get a glimpse of her.", "micro_action": "Name one way you've grown in the last month." },
  { "id": 18, "card": "The World", "title": "A Full Circle Feeling", "fortune": "One era is complete, and completion is a good thing. Today there's a quiet sense that you're standing on solid ground again.", "micro_action": "Take a deep breath and notice you're okay. Right now, in this moment." },
  { "id": 19, "card": "Eight of Cups", "title": "Walking Away Was the Glow-Up", "fortune": "Leaving what didn't serve you was never a loss — it was you choosing yourself. Today that choice quietly pays you back.", "micro_action": "Unfollow, mute, or tidy one thing that drains you. Small cleanse." },
  { "id": 20, "card": "Page of Cups", "title": "Stay Open, Stay Soft", "fortune": "The best part of a tender heart is that it heals and stays open. Today a small, unexpected sweetness finds its way to you — let it in.", "micro_action": "Say yes to one nice little thing today, even if it surprises you." }
]
```
