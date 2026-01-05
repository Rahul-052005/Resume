Portfolio Website – Mosuru Rahul

This project is a simple, fast, and fully responsive personal portfolio website built using HTML, CSS, and vanilla JavaScript. It includes dark mode, animated skill bars, and a clean layout suitable for showcasing personal information, skills, education, and achievements.

📌 Features

Responsive layout that works on all screen sizes

Dark mode toggle with smooth transitions

Animated skill progress bars

Clean UI with editable sections

Resume download button

Profile photo support

Simple and lightweight (no external frameworks)

📁 Project Structure
/
│── index.html        # Main website file
│── profile.jpg       # Your profile photo (replace with your own)
│── resume.pdf        # Your downloadable resume
└── README.md         # Project documentation

🛠️ Technologies Used

HTML5

CSS3

JavaScript (basic DOM manipulation)

No frameworks, no dependencies — runs on any browser.

🚀 How to Use

Clone or download this repository.

Open index.html in any browser.

Replace these files with your own:

profile.jpg — your photo

resume.pdf — your actual resume

Edit the text inside index.html to match your details.

🌓 Dark Mode

Dark mode works via a simple toggle button.
It dynamically switches CSS variables using:

document.body.classList.toggle("dark");


No stored state, no cookies — straightforward and reliable.

📈 Skill Bar Animation

Each bar expands to a preset width on page load using the value from data-level.

Example:

<div class="skill-level" data-level="85%"></div>

📨 Contact Section

You can update your social links directly in the footer:

<div class="social-links">
    <a href="https://github.com/..." title="GitHub">🐱‍💻</a>
    <a href="https://linkedin.com/..." title="LinkedIn">🔗</a>
    <a href="mailto:you@example.com" title="Email">✉️</a>
</div>

📄 License

This project is free for personal use.
Modify it however you want — no restrictions.
