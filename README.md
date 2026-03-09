# 🎓 Yale Insider Quiz

![Yale Campus](https://drive.google.com/uc?export=view&id=1a0sSiYMHJ5PlulvSt14H-mhu2FBJ3OUM)

## About This Quiz

Think you know Yale? This insider quiz tests your knowledge of campus traditions, history, famous alumni, hidden gems, and little-known facts that only true insiders would know.

**10 questions • 5 choices each • How well do you really know Yale?**

## How to Use

### Questions
Check out [`questions.js`](./questions.js) for the full quiz with all 10 questions and their multiple-choice options.

### Answers
The answer key with explanations is in [`answers.js`](./answers.js) — no peeking until you're done! 👀

## Quick Start

```javascript
const { questions } = require('./questions');
const { answers } = require('./answers');

// Display a question
console.log(questions[0].question);
Object.entries(questions[0].choices).forEach(([key, val]) => {
  console.log(`  ${key}: ${val}`);
});

// Check answer
console.log(`Correct: ${answers[0].correct} - ${answers[0].explanation}`);
```

## Sample Question

> **Hidden behind paneled doors off Sterling Memorial Library’s nave is a beloved, nap-friendly study space. What’s its name?**
> - **A.** Beinecke Sky Room
> - **B.** Franklin & Murray Room
> - **C.** Linonia & Brothers Reading Room
> - **D.** Bass Stacks Study
> - **E.** Memorial Hall Rotunda

<details>
<summary>🔍 Click to reveal answer</summary>

**C** — The Linonia & Brothers (L&B) Reading Room sits behind wood panels off Sterling’s nave.

</details>

## Quiz Topics Covered

- 🏛️ Campus traditions & rituals
- 📜 University history & founding stories
- 🌟 Famous alumni & their connections
- 🗺️ Hidden spots & insider knowledge
- 🎯 Little-known facts & surprising trivia

---

<div align="center">

*Generated with 💜 by [Papersaurus](https://github.com/farmrecipes67) 🦕*

*Quiz content created using AI • Campus image generated with AI*

</div>

<!-- Open Graph Tags for Social Sharing -->
<!-- og:title: Yale Insider Quiz -->
<!-- og:description: Think you know Yale? Take this 10-question insider quiz covering campus traditions, history, famous alumni, and little-known facts! -->
<!-- og:image: https://drive.google.com/uc?export=view&id=1a0sSiYMHJ5PlulvSt14H-mhu2FBJ3OUM -->
<!-- og:type: website -->
