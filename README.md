<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Roll A Dice — Python Interactive Dice Simulator with match-case Feedback and Auto-Reroll on Six." width="100%">
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B%20match-case-007BA7?style=flat-square&labelColor=050505&logo=python&logoColor=F8FAFC">
  <img alt="CLI" src="https://img.shields.io/badge/Mode-Interactive%20CLI-00A6D6?style=flat-square&labelColor=050505">
  <img alt="Branch" src="https://img.shields.io/badge/Source-pythoncode%20branch-8B5CF6?style=flat-square&labelColor=050505">
</p>

<h3 align="center">An interactive Python CLI dice simulator powered by `random.randint(1, 6)`, structural `match-case` messages, and automatic bonus rerolls on six.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-match-case-reroll-mechanics">Match-Case & Reroll Mechanics</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Beginner CLI scripts often feel flat when they print bare numbers without personality or game rules.

Implementing dice rolls with Python 3.10+ structural pattern matching adds expressive feedback and nested loop control:

**How do `match-case` branches and nested `while` loops power a bonus-reroll game mechanic?**

---

## ◆ The solution

Roll A Dice (`rolladice.py`) implements a nested-loop interactive CLI game:

- Uniform random roll generation from `1` to `6` using `random.randint(1, 6)`
- Unique per-face commentary handled via Python `match result:` / `case 1..6`
- Automatic bonus roll rule: rolling a `6` triggers an immediate inner-loop reroll
- Clean round prompt (`Roll again? (y/n)`) allowing players to continue or exit gracefully

```text
Wait for Enter Key
       ↓
Generate Roll = random.randint(1, 6)
       ↓
Dispatch match-case Outcome Message
       ↓
If Roll == 6 -> Auto-Reroll Inner Loop
       ↓
Else Prompt Replay (y/n)
       ↺
```

Implemented in `rolladice.py` on the `pythoncode` branch (requires Python 3.10+ for `match-case`).

---

## ◆ How it works

<p align="center">
  <b>Press Enter → Roll 1–6 → Match Case → Reroll on 6 → Play Again</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Interactive Prompt**

Waits for `Enter` before each round so every roll feels deliberate.

</td>
<td width="33%" valign="top">

**Structural `match-case`**

Maps values `1`–`6` cleanly to distinct outcome messages.

</td>
<td width="33%" valign="top">

**Automatic Six Reroll**

Keeps the inner `while True` loop spinning automatically whenever a `6` lands.

</td>
</tr>
<tr>
<td valign="top">

**Graceful Exit**

Strips and lowercases user input (`y/n`) to continue or exit cleanly.

</td>
</tr>
</table>

---

## ◆ Match-Case & Reroll Mechanics

`rolladice.py` demonstrates Python control flow and modern `match-case` syntax:

- Outer `while True` manages player sessions; inner `while True` handles bonus rolls on `6`.
- Zero external packages—uses only Python's standard `random` module.

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/match-case-dice.svg" alt="Structural Match-Case" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/bonus-reroll.svg" alt="Auto-Reroll on Six" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Roll A Dice Workflow" width="100%">
</p>

Inner and outer `while` loops separate bonus-reroll turns from player continuation prompts cleanly.

---

## ◆ Why Roll A Dice

Focused CLI games are an enjoyable way to practice nested loops, input sanitization, and Python `match-case`.

**One script. Six outcomes. Automatic rerolls on six.**

---

## ◆ Product

### Dice Engine (`rolladice.py`)

Random integer sampling, `match-case` output messages, and bonus-six reroll loop.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Language | Python 3.10+ (`match-case`) |
| Standard Library | `random` (`randint`) |
| Interface | Interactive Terminal CLI |
| Source Branch | `pythoncode` (`rolladice.py`) |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Roll A Dice System Architecture" width="100%">
</p>

- Source code (`rolladice.py`) resides on the `pythoncode` branch.

---

## ◆ Local Setup & Usage

Checkout the `pythoncode` branch where `rolladice.py` resides (Python 3.10+ required):

```bash
git clone https://github.com/pothireddybhavyasri/roll_a_dice.git
cd roll_a_dice
git checkout pythoncode
python rolladice.py
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/roll_a_dice**](https://github.com/pothireddybhavyasri/roll_a_dice)

---

## ◆ Built with purpose

> **Even small terminal programs shine when control flow, clean syntax, and playful feedback align.**

**Press Enter. Roll the dice. Chase the six.**
