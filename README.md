# 🐴 The Donkey-Proof Guide to Playwright MCP

*Hee-haw! Welcome! If you are reading this, you want to know what this project is without using big, scary technical words.*

## 🥕 What exactly is this?
Imagine you have an invisible robot donkey on your computer. You want this robot to open a web browser, type things into a login box, click buttons, and tell you if the website is broken. 

This project is a collection of instructions that teaches the robot (called **Playwright MCP**) how to do exactly that!

## 🍎 What is inside the bucket?
- **`stlc_project/`**: A tiny playground where we test a Login Page. We create test plans, write test cases, and generate shiny HTML reports.
- **`excercises/`**: Practice tasks to make sure you know how to command the robot.
- **`.env` file (Hidden)**: The secret carrot stash. It holds secret passwords (like your Redmine API key) so the robot can log bugs automatically. Git ignores this so strangers on the internet don't steal your carrots!

## 🐴 How to make the donkey walk?
1. **Clone the code:** Download this entire folder to your computer.
2. **Setup your secrets:** Create a file named `.env` in the `stlc_project` folder and put your Redmine API keys inside.
3. **Run tests:** Command the robot (via Claude/Playwright MCP) to run the tests. It will open a browser and start clicking.
4. **Read the report:** The robot will spit out a shiny HTML report in `stlc_project/demo/test_execution_report.html` telling you what passed and what failed.

## 🐴 What did we actually do here?
We tested a login page (`https://ondc-dev.tekdinext.com/login`). 
- We tried to put bad emails and bad passwords.
- The robot found out the email field was completely locked (it was `readonly`).
- The robot automatically went to our bug tracker (Redmine) and created a bug ticket for us. Good robot donkey!

---
*Made with ❤️ and lots of carrots.*
