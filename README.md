<div align="center">

<img src="assets/hero.svg" alt="LoanLens: understand every clause, protect every decision" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=760&height=44&lines=Understand+every+clause.;Spot+hidden+fees+before+they+spot+you.;Turn+legalese+into+plain+English.;Walk+into+the+bank+with+the+right+questions." alt="Typing animation" />
</a>

<br/>

<img src="https://img.shields.io/badge/React%20Native-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/AI--Assisted-8B5CF6?style=for-the-badge&logo=sparkles&logoColor=white" />
<img src="https://img.shields.io/badge/Hackathon-Project-22C55E?style=for-the-badge" />
<img src="https://img.shields.io/badge/UI-Dark%20Fintech-0B0B1A?style=for-the-badge" />

<br/><br/>

**[About](#-about)** &nbsp;•&nbsp;
**[How it works](#-how-it-works)** &nbsp;•&nbsp;
**[See it in action](#-see-it-in-action)** &nbsp;•&nbsp;
**[Features](#-features)** &nbsp;•&nbsp;
**[Quick start](#-quick-start)** &nbsp;•&nbsp;
**[Roadmap](#-roadmap)**

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🚀 About

**LoanLens** is an AI-assisted financial and legal document analyzer that makes complicated agreements understandable for everyone.

Loan agreements, insurance policies and credit card terms hide charges, penalties and conditions in dense legal language. LoanLens translates that language into plain English, flags the clauses worth a second look, and generates the questions you should ask **before** you sign.

> **Our mission:** make financial decisions more transparent, one clause at a time.

<br/>

## 🧠 How it works

<div align="center">
  <img src="assets/pipeline.svg" alt="Upload, Analyze, Understand, Evaluate, Prepare" width="100%"/>
</div>

<br/>

## 🎬 See it in action

<div align="center">
  <img src="assets/demo.svg" alt="A legal clause translated into plain English with a risk label" width="100%"/>
</div>

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

## ✨ Features

<details open>
<summary><b>📄 Smart Document Analysis</b></summary>

<br/>

- Upload PDFs and contract images
- Paste contract text directly
- Start from built-in sample document templates
- One-tap analysis across financial and legal document categories

</details>

<details open>
<summary><b>⚡ Intelligent AI Scanning</b></summary>

<br/>

- Animated document scanning experience
- Live, multi-stage progress indicators
- Clause identification and risk assessment

</details>

<details open>
<summary><b>💡 Explain It Simply: no jargon, just clarity</b></summary>

<br/>

| Contract clause | What LoanLens explains |
|---|---|
| Late payment penalty | Additional interest and penalties, in real numbers |
| Auto-renewal | Renewal conditions and notice periods |
| Processing fees | Upfront deductions and refund conditions |

**LoanLens Insight:** practical talking points for your conversation with the lender or provider.

</details>

<details open>
<summary><b>📋 Ask Before You Sign</b></summary>

<br/>

- AI-generated questions tailored to the document
- Interactive checklist with completion tracking
- Copy individual questions, export advice as PDF, share key insights

</details>

<details>
<summary><b>📊 Analysis History</b></summary>

<br/>

- Revisit previously analyzed documents and clause explanations
- Track risk scores over time
- Search history and filter by risk category

</details>

<details>
<summary><b>⚙️ Profile and Security</b></summary>

<br/>

- Profile and subscription overview
- Security and privacy settings
- Document cache management and data-retention preferences
- AI model information

</details>

<br/>

## 📱 App screens

A dark-mode fintech interface built for clarity, accessibility and fast navigation.

| Screen | What it does |
|---|---|
| **Analyze Document** | Upload a file or paste text and start analysis |
| **AI Analysis** | Animated scanning with progress tracking |
| **Explain Simply** | Plain-English clause explanations |
| **Ask Before You Sign** | Interactive borrower checklist |
| **History** | Previous analyses and risk metrics |
| **Profile** | Account, security and app settings |

> 📸 Add screenshots to a `screenshots/` folder and link them here, for example in a table of three phone frames side by side.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🛠️ Tech stack

| Technology | Purpose |
|---|---|
| ⚛️ React Native | Cross-platform mobile development |
| 🚀 Expo | Development and build tooling |
| 🟨 JavaScript | Application logic |
| 🧩 React Context API | Global state management |
| 🎞️ React Native Animated | UI animations |
| 📎 Expo Document Picker | Document selection |
| 🖼️ Expo Image Picker | Image selection |
| 📋 Expo Clipboard | Copy-to-clipboard |

<details>
<summary><b>📂 Project structure</b></summary>

```text
loanlens-app/
├── App.js
├── app.json
├── package.json
├── README.md
├── assets/                  # README animations
└── src/
    ├── components/
    │   ├── BottomTabBar.js
    │   ├── ClauseCard.js
    │   ├── Header.js
    │   ├── HelpModal.js
    │   ├── QuestionItem.js
    │   ├── Stepper.js
    │   └── Toast.js
    ├── context/
    │   └── DocumentContext.js
    ├── data/
    │   └── mockDocuments.js
    ├── screens/
    │   ├── AIAnalysisScreen.js
    │   ├── AnalyzeDocumentScreen.js
    │   ├── AskQuestionsScreen.js
    │   ├── ExplainSimplyScreen.js
    │   ├── HistoryScreen.js
    │   └── ProfileScreen.js
    └── theme/
        └── colors.js
```

</details>

<br/>

## ⚡ Quick start

**Prerequisites:** Node.js v18+, npm, Expo tooling, and an Android emulator, iOS simulator or Expo Go.

```bash
# 1. Clone
git clone https://github.com/YOUR_USERNAME/LoanLens.git
cd LoanLens

# 2. Install
npm install --legacy-peer-deps

# 3. Run
npx expo start
```

| Platform | Command |
|---|---|
| 🌐 Web | `npm run web` |
| 🤖 Android | `npm run android` |
| 🍎 iOS | `npm run ios` |

<img src="assets/divider.svg" width="100%" alt=""/>

## 🎯 The problem we solve

Financial agreements are hard to read without specialist knowledge, which makes these easy to miss:

- Unexpected charges and deductions
- Late payment penalties
- Automatic renewal conditions
- Unfavorable contractual obligations
- Important terms buried in lengthy documents

LoanLens replaces hours of squinting at fine print with a few minutes of clarity: the clauses that matter, what they mean, and what to ask.

## 🔐 Security and privacy

- Careful handling of uploaded document content
- Clear data-retention preferences
- User control over locally cached documents
- Transparency around how documents are analyzed

> **Note:** security and encryption labels should only be enabled once the matching protections are implemented and verified.

## 🏆 Hackathon project

Built to apply AI to a real-world financial literacy problem:

- Improve access to financial documents
- Simplify complex legal terminology
- Promote informed financial decisions
- Demonstrate practical AI-assisted document analysis
- Deliver an intuitive cross-platform mobile experience

## 🔮 Roadmap

- [ ] Advanced OCR for scanned contracts
- [ ] Multilingual contract explanations
- [ ] Real-time AI-powered document analysis
- [ ] Advanced clause comparison
- [ ] Downloadable detailed analysis reports
- [ ] More financial document categories
- [ ] Improved risk assessment and personalized insights

## ⚠️ Disclaimer

LoanLens provides AI-assisted informational insights for educational purposes. It does not provide certified legal, financial or investment advice. Consult a qualified professional before making important contractual or financial decisions.

<br/>

<div align="center">

⭐ **If LoanLens helped you read the fine print, give it a star.** ⭐

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=4000&pause=1000&color=22C55E&center=true&vCenter=true&width=520&height=30&lines=Making+every+contract+easier+to+understand." alt="Footer tagline" />

<img src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:8B5CF6,100:22C55E&section=footer&animation=twinkling" width="100%" alt=""/>

</div>
