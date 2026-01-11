# Test Setup - Pali a Johi Scenario

## 📋 Prehľad

Táto migrácia vytvorí kompletný testovací scenár pre používateľov **Pali** a **Johi** s kvízmi, témami a správami.

## 👥 Používatelia

| Username | Heslo | Email | Popis | Hlavný Topic |
|----------|-------|-------|-------|--------------|
| `pali` | `pali2026` | pali@quizwizz.local | Pavol - študent VŠ biznisu | **Biznis VŠ** |
| `johi` | `johi2026` | johi@quizwizz.local | Jozef - študent SŠ biológie | **Biológia SŠ** |
| `buddy_tom` | `buddy2026` | buddy@quizwizz.local | Tom - kamarát Paliho a Johiho | - |

## 🏷️ Témy (Tags/Topics)

| Názov | Typ | Popis |
|-------|-----|-------|
| **Biznis VŠ** | Hlavná | Téma pre vysokoškolské štúdium biznisu (Paliho hlavný topic) |
| **Biológia SŠ** | Hlavná | Téma pre stredoškolské štúdium biológie (Johiho hlavný topic) |
| **Offtopic** | Vedľajšia | Neakademické kvízy (filmy, šport, atď.) |

## 📚 Kvízy

### Pali - Autor (2 kvízy)

#### 1️⃣ Marketing a Reklama (Biznis VŠ) 💼
- **ID**: `quiz-pali-biznis-marketing`
- **Téma**: Biznis VŠ ✓ (hlavný topic)
- **Otázky**: 2
  - "Čo je hlavným cieľom marketingu?" → Uspokojiť potreby zákazníka
  - "Ktorá zo stratégií patrí medzi Porter-ove generické stratégie?" → Cost Leadership

#### 2️⃣ Filmové Kvízy (Offtopic) 🎬
- **ID**: `quiz-pali-offtopic-filmy`
- **Téma**: Offtopic
- **Otázky**: 2
  - "Kto režíroval film 'Inception'?" → Christopher Nolan
  - "V ktorom roku vyšiel prvý film Star Wars?" → 1977

---

### Johi - Autor (2 kvízy)

#### 3️⃣ Bunka a jej Organely (Biológia SŠ) 🧬
- **ID**: `quiz-johi-biologia-bunka`
- **Téma**: Biológia SŠ ✓ (hlavný topic)
- **Otázky**: 2
  - "Čo je základnou jednotkou života?" → Bunka
  - "Kde v bunke prebieha fotosyntéza?" → Chloroplasty

#### 4️⃣ Športové Kvízy (Offtopic) ⚽
- **ID**: `quiz-johi-offtopic-sport`
- **Téma**: Offtopic
- **Otázky**: 2
  - "Koľko hráčov má jedno mužstvo vo futbale na ihrisku?" → 11
  - "Ktorý slovenský hokejista získal Hart Trophy v NHL?" → Pavol Demitra (nikdy nezískal)

---

### Buddy Tom - Autor (2 kvízy pre zdieľanie)

#### 5️⃣ Finančné Plánovanie (Biznis VŠ) 💰
- **ID**: `quiz-buddy-biznis-financie`
- **Téma**: Biznis VŠ ✓ (pre Paliho hlavný topic)
- **Otázky**: 2
  - "Čo je to SWOT analýza?" → Analýza silných/slabých stránok
  - "Čo znamená ROI v biznise?" → Return on Investment

#### 6️⃣ Základy Genetiky (Biológia SŠ) 🔬
- **ID**: `quiz-buddy-biologia-genetika`
- **Téma**: Biológia SŠ ✓ (pre Johiho hlavný topic)
- **Otázky**: 2
  - "Čo je to DNA?" → Kyselina deoxyribonukleová
  - "Koľko chromozómov má človek v somatickej bunke?" → 46

## 💬 Správy a Zdieľanie Kvízov

| Od | Pre | Obsah | Zdieľaný Kvíz | Topic Match |
|----|-----|-------|---------------|-------------|
| buddy_tom | **pali** | "Pripravil som pre teba kvíz o finančnom plánovaní..." | 💰 Finančné Plánovanie | ✅ Biznis VŠ |
| buddy_tom | **johi** | "Posielam ti kvíz o genetike..." | 🔬 Základy Genetiky | ✅ Biológia SŠ |
| buddy_tom | **pali** | "Ahoj, ako sa máš?..." | - | - |

### 🎯 Logika Zdieľania

**Buddy Tom posiela kvízy v hlavných topicoch:**
- **Pali** dostane kvíz z témy **Biznis VŠ** (jeho hlavný topic)
- **Johi** dostane kvíz z témy **Biológia SŠ** (jeho hlavný topic)

## 🧪 Testovanie

### Scenár 1: Prihlásenie ako Pali
\`\`\`bash
Username: pali
Password: pali2026
\`\`\`

**Očakávania:**
- ✅ 2 neprekliknuté správy od buddy_tom
- ✅ 1 zdieľaný kvíz o finančnom plánovaní (Biznis VŠ - jeho hlavný topic)
- ✅ 1 plain text správa
- ✅ Vlastné kvízy: Marketing a Reklama (Biznis VŠ) + Filmové Kvízy (Offtopic)

### Scenár 2: Prihlásenie ako Johi
\`\`\`bash
Username: johi
Password: johi2026
\`\`\`

**Očakávania:**
- ✅ 1 neprekliknutá správa od buddy_tom
- ✅ 1 zdieľaný kvíz o genetike (Biológia SŠ - jeho hlavný topic)
- ✅ Vlastné kvízy: Bunka a jej Organely (Biológia SŠ) + Športové Kvízy (Offtopic)

### Scenár 3: Filtrovanie podľa témy

**Biznis VŠ:**
- Pali: Marketing a Reklama
- Buddy Tom: Finančné Plánovanie

**Biológia SŠ:**
- Johi: Bunka a jej Organely
- Buddy Tom: Základy Genetiky

**Offtopic:**
- Pali: Filmové Kvízy
- Johi: Športové Kvízy

## 🚀 Aplikovanie Migrácie

\`\`\`bash
# Reštartovať backend pre aplikovanie migrácie
docker-compose restart backend

# Alebo ak treba rebuild
docker-compose down
docker-compose up -d --build

# Kontrola logov
docker logs quizwizz-backend -f
\`\`\`

## 📊 Štatistiky

- **Používatelia**: 3 noví (pali, johi, buddy_tom)
- **Témy**: 3 (Biznis VŠ, Biológia SŠ, Offtopic)
- **Kvízy celkom**: 6 (2 od Paliho, 2 od Johiho, 2 od Buddy Toma)
- **Otázky celkom**: 12 (každý kvíz má 2 otázky)
- **Správy**: 3 (2 s kvízmi, 1 plain text)
- **Zdieľané kvízy**: 2 (oba v hlavných topicoch príjemcov)
