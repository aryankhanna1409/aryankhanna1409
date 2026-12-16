<div align="center">

<picture><source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" /><img src="assets/banner.svg" width="100%" alt="Overthinker's Assistant: Turn a decision into a tree of pros and cons" /></picture>

**Type a decision. Get pros, cons, sarcasm and a flowchart, so you can overthink it properly.**

![Python](https://img.shields.io/badge/Python-3b2416?style=flat-square&logo=python&logoColor=efdfc4)
![Flask](https://img.shields.io/badge/Flask-web%20app-8a5a22?style=flat-square&logo=flask&labelColor=1d120b&logoColor=efdfc4)
![Graphviz](https://img.shields.io/badge/Graphviz-decision%20tree-8a5a22?style=flat-square&labelColor=1d120b)
![Markov](https://img.shields.io/badge/markovify-text%20generation-8a5a22?style=flat-square&labelColor=1d120b)

</div>

---

<div align="center">

![Overthinker's Assistant demo](assets/demo.gif)

<sub>Recorded from a clean local run of the Flask app.</sub>

</div>

---

## What it does

Enter something like `coffee or tea` and the app:

- 🔀 **Splits it into options** and writes pros, cons and a few sarcastic remarks for each
- 🎛️ **Paralysis mode:** 100 reasons per option instead of 10, for maximum overthinking
- 🔗 **Markov mode:** generates the reasons with a Markov chain (`markovify`) instead of fixed templates
- 🌳 **Draws a decision tree** with Graphviz: your question, each option, and the top three pros (green) and cons (red)
- 🕘 **Remembers your past decisions** and shows the latest five

Reasons are intentionally unhelpful and funny ("Some say coffee is how your villain arc begins."). The app never makes the decision for you.

---

## Quick start

Install [Graphviz](https://graphviz.org/download/) first (the system tool, not just the Python package), then:

```bash
git clone https://github.com/aryankhanna1409/aryankhanna1409.git
cd "aryankhanna1409/side-quests/overthinkers-assistant/Overthinker's Assistant"

pip install -r requirements.txt
python app.py
```

Open the address Flask prints (normally http://127.0.0.1:5000).

---

## Project layout

| File | Role |
|---|---|
| `app.py` | Flask routes, form handling and decision history |
| `engine.py` | Option extraction plus template and Markov reason generators |
| `flowchart_generator.py` | Builds the decision tree image with Graphviz |
| `templates/index.html` | The web page |
| `static/` | Generated decision-tree image |

Decision history (`history.json`) and the list of already-used reasons (`used_reasons.json`) are created automatically the first time you run the app.

---

<div align="center">

<picture><source media="(prefers-color-scheme: light)" srcset="assets/footer-light.svg" /><img src="assets/footer.svg" width="100%" alt="Off the menu: from the archive" /></picture>

Built for people who think about thinking

<sub>Part of <a href="https://github.com/aryankhanna1409">Aryan Khanna's portfolio</a>: one loop, five stops, from robots to AI systems.</sub>

</div>
