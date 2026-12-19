# Personal Profile Badge

A responsive, single-page personal profile card presented as a hanging employee ID badge. The project is built with plain HTML, CSS, and JavaScript and does not require a build step or external dependencies.

## Features

- Profile information for Deepesh Pratap, Software Engineer, with React.js, JavaScript, and Node.js skills
- CSS lanyard, banner, avatar, and metallic attachment details with subtle animation
- Light and dark themes; the selected theme is saved in the browser
- Add, change, and remove a profile picture; the selected image is saved in the browser
- Contact by email and a LinkedIn profile link
- Responsive layout and reduced-motion support

## Technologies

- **HTML5** for page content and structure
- **CSS3** for layout, responsive styling, themes, badge effects, and animation
- **Vanilla JavaScript** for theme controls and profile-picture selection and storage
- **Browser localStorage** to retain the theme and profile picture on the current browser/device

## Getting started

No installation is required. Open `index.html` directly in a modern browser, or serve this folder with any static web server.

## Personalize your details

Edit `index.html` to update the profile information and contact destinations:

- Change the name, role, location, availability, or skills in the page markup.
- Replace `your.email@example.com` in the `mailto:` link with your email address.
- Replace `your-linkedin-profile` in the LinkedIn URL with your profile slug.
- Update the initials (`DP`) if you change the name.

The profile photo and theme are stored in browser localStorage. They are not uploaded to a server and do not automatically move to another browser or device.

## Project structure

```text
.
├── index.html   # Complete webpage, including CSS and JavaScript
└── README.md    # Project overview and usage notes
```

## Accessibility and compatibility

The page uses semantic HTML, keyboard-focus styles for interactive controls, accessible button labels, and a `prefers-reduced-motion` rule. Use a recent browser with support for CSS gradients, custom properties, and localStorage for the intended experience.
