# Bangla MCQ & CQ PDF Skill

একটি AI Agent Skill, যা দিয়ে শুধু **টেক্সট পেস্ট** বা **`.txt` ফাইল আপলোড** করলেই `combined_style.html` স্টাইল টেমপ্লেট ও `html2pdf-bn` (Chromium headless) ব্যবহার করে A4 দুই-কলামের বাংলা MCQ/CQ প্রশ্নপত্র PDF তৈরি করা যায়।

---

## ফাইল কাঠামো
```text
bangla-mcq-cq-pdf-skill/
├── SKILL.md                        # AI Agent-এর জন্য সম্পূর্ণ নির্দেশনা ও নিয়ম
├── templates/
│   └── combined_style.html         # বাধ্যতামূলক স্টাইল টেমপ্লেট
└── README.md                       # ব্যবহারের নিয়ম ও কমান্ড
```

---

## ১. Skill ইনস্টল করার কমান্ড

### Repo ক্লোন করুন
```bash
git clone https://github.com/hasibapp/bangla-mcq-cq-pdf-skill.git
```

### PDF রেন্ডারার (`html2pdf-bn`) না থাকলে ইনস্টল করুন
```bash
git clone https://github.com/hasibapp/html2pdf-bn.git ~/projects/html2pdf-bn
cd ~/projects/html2pdf-bn
sh setup.sh
```

### Agent Skills ফোল্ডারে যুক্ত করুন
যে AI টুল ব্যবহার করছেন, তার skills ফোল্ডারে কপি বা লিংক করুন:

```bash
# AntiGem / Gemini CLI
mkdir -p ~/.gemini/skills
cp -r bangla-mcq-cq-pdf-skill ~/.gemini/skills/bangla-mcq-cq-pdf

# অথবা Claude Code / অন্যান্য agent
mkdir -p ~/.claude/skills
cp -r bangla-mcq-cq-pdf-skill ~/.claude/skills/bangla-mcq-cq-pdf
```

---

## ২. কীভাবে ব্যবহার করবেন

Skill ইনস্টল হয়ে গেলে আর কখনো `combined_style.html` বা লম্বা প্রম্পট পেস্ট করতে হবে না।

যেকোনো নতুন চ্যাটে:
1. আপনার `.txt` ফাইল আপলোড করুন (বা প্রশ্নপত্রের লেখা পেস্ট করুন)।
2. ছবি থেকে চিত্র আঁকতে চাইলে ছবিগুলোও আপলোড করুন।
3. শুধু লিখুন:
   ```text
   bangla-mcq-cq-pdf skill ব্যবহার করে এটির PDF বানাও
   ```

AI নিজেই `SKILL.md` ও `templates/combined_style.html` পড়ে HTML তৈরি করে `html2pdf-bn` দিয়ে PDF বানিয়ে দেবে।

---

## ৩. সরাসরি কমান্ড দিয়ে HTML → PDF রূপান্তর

AI-এর তৈরি করা HTML ফাইল নিজে থেকে PDF বানাতে চাইলে:

```bash
sh ~/projects/html2pdf-bn/html2pdf.sh input.html output.pdf
```

> **নোট:** Playwright `page.pdf()` multi-column HTML-এ মাঝে মাঝে মাঝপথে কনটেন্ট কেটে দেয়। তাই এই স্কিলে `html2pdf-bn` (Chromium `--headless --print-to-pdf`) ব্যবহার করা হয়।
