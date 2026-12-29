# PLM Data Transfer Study

A short web questionnaire about what really happens when product data moves between engineering systems such as CAD, PLM and ERP.

**Open the study:** https://akashbm6.github.io/plm-data-transfer-study/

## Why I started this

I worked as a design engineer before starting my master's in Production Engineering and Management at KTH. Product data rarely stays in one system. 3D models, drawings, bills of materials and revisions get moved, and sometimes they arrive damaged or incomplete.

I want to hear from people who have been through it:

- What was moved, and what condition did it arrive in?
- How were problems found, and how was the data checked?
- How much time did it take to fix?
- What would have helped the most?

## How it works

1. The visitor reads what the study is about and gives consent.
2. They answer a few questions about one real case. It takes about 4 to 5 minutes.
3. They check their answers and submit them.
4. The answers go to a private Google Sheet through Google Apps Script.

The page is plain HTML, CSS and JavaScript, with no framework. It works on phones and laptops.

| File | What it does |
|---|---|
| `index.html` | The questionnaire |
| `config.js` | Settings: where answers are sent, and my contact links |
| `photo.jpg` | My photo on the first page |

## Privacy

No answers are stored in this repository. They are kept in a private sheet, are not passed on, and are deleted within 12 months. Anyone who takes part can ask me to show, correct or delete their data.

## Contact

Akash Busunur Mallikarjuna
[akash.6bm@gmail.com](mailto:akash.6bm@gmail.com) · [LinkedIn](https://www.linkedin.com/in/b-m-akash)

This is my own project. It is not run by KTH.
