# Course Outlines Website

A GitHub Pages website for hosting and organizing course outlines with reusable templates.

## Quick Start

1. **Clone/Fork this repository** to your GitHub account
2. **Enable GitHub Pages** in repository settings (Settings → Pages → Source: main/master)
3. **Add your courses** by creating new `.html` files in the `courses/` folder
4. **Use the template** in `courses/template.html` as a starting point

## Project Structure

```
├── index.html              # Main landing page
├── _config.yml             # Jekyll configuration
├── README.md               # This file
├── css/
│   └── style.css          # Main stylesheet
├── courses/
│   ├── template.html      # Course outline template (copy and customize)
│   └── sample-course.html # Example course
└── assets/                # Images, documents, etc.
```

## Creating a New Course Outline

### Method 1: Copy the Template (Recommended)

1. Copy `courses/template.html` to a new file: `courses/your-course-code.html`
2. Edit the course information (title, code, description, etc.)
3. Add sections and learning outcomes
4. Commit and push to GitHub

### Method 2: Customize the HTML

The template includes all sections you'll typically need:
- Course information (code, title, credits)
- Course description
- Learning outcomes
- Prerequisites
- Course content/modules
- Assessment methods
- Resources

## Customization

### Change Colors and Styling
Edit `css/style.css` to customize the look and feel.

### Update the Main Page
Edit `index.html` to create a custom landing page with links to your courses.

### Add Navigation
Links between courses can be added in the `<nav>` sections.

## Hosting on GitHub Pages

1. Go to your repository settings
2. Enable GitHub Pages with your preferred branch (usually `main` or `master`)
3. Your site will be available at `https://yourusername.github.io/outlines`

### Optional: Custom Domain
If you have a custom domain, add it in GitHub Pages settings and create a `CNAME` file in the repo.

## Tips

- Use semantic course codes for file naming (e.g., `cs101-intro-programming.html`)
- Keep course descriptions clear and concise
- Include links to textbooks, resources, and online materials
- Update outlines at the start of each semester/term
- Use meaningful commit messages when updating courses

## License

Feel free to use this template for your own course outlines. Attribution appreciated!
