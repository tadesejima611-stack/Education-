# Education Platform 🎓

A modern, accessible web platform providing educational resources including PowerPoint presentations, PDFs, worksheets, and exams for students from Grade 1-8, Grade 9-12, and university level.

## Features

✨ **Easy Search & Filtering** - Find resources by grade, subject, and type
📱 **Fully Responsive** - Works on mobile, tablet, and desktop
🔐 **Admin Panel** - Manage all educational content
♿ **Accessible Design** - WCAG 2.1 AA compliant
🎨 **Modern UI** - Built with React and Tailwind CSS
⚡ **Fast Performance** - Optimized for quick loading

## Supported Content Types

- 📊 PowerPoint Presentations (PPT)
- 📄 PDF Documents
- 📝 Worksheets
- 📋 Exam Materials

## Grade Levels

- **Primary Level**: Grade 1-8
- **Secondary Level**: Grade 9-12
- **University Level**: All university courses

## Tech Stack

- **Frontend**: React 18
- **Styling**: Tailwind CSS
- **State Management**: Context API
- **Routing**: React Router
- **Hosting**: GitHub Pages

## Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/tadesejima611-stack/Education-.git
cd Education-

# Install dependencies
npm install

# Start development server
npm start
```

The app will open at `http://localhost:3000`

## Project Structure

```
src/
├── components/           # React components
│   ├── Header.jsx
│   ├── SearchBar.jsx
│   ├── ResourceCard.jsx
│   └── AdminPanel.jsx
├── context/             # Context API setup
│   └── ResourceContext.jsx
├── hooks/               # Custom React hooks
│   └── useResources.js
├── data/                # Static data
│   ├── config.json
│   └── resources.json
├── App.jsx              # Main app component
└── index.css            # Global styles
```

## Available Scripts

### Development
```bash
npm start
```
Runs the app in development mode.

### Build
```bash
npm run build
```
Builds the app for production.

### Deploy
```bash
npm run deploy
```
Deploys the app to GitHub Pages.

## Usage

### For Students
1. Navigate to the home page
2. Use the search bar to find resources
3. Filter by grade level and subject
4. Filter by resource type (PPT, PDF, Worksheet, Exam)
5. Click on a resource card to view details
6. Download the resource

### For Admins
1. Access the Admin Panel (protected area)
2. Add new resources with title, description, grade level, subject, and resource type
3. Edit existing resources
4. Delete resources as needed
5. View all uploaded resources

## Subjects Supported

- Mathematics
- Science
- English
- Social Studies
- History
- Geography
- Language
- Computer Science
- Arts
- Physical Education
- And more...

## Configuration

Edit `src/data/config.json` to customize:
- Grade levels
- Subject categories
- Resource types
- Other platform settings

## Accessibility Features

- ✅ Semantic HTML
- ✅ ARIA labels
- ✅ Keyboard navigation
- ✅ Color contrast compliance
- ✅ Responsive text sizing

## Future Enhancements

- [ ] User authentication system
- [ ] Download tracking
- [ ] Rating and reviews
- [ ] User progress tracking
- [ ] Payment integration
- [ ] Backend API integration
- [ ] Content recommendation system
- [ ] Mobile app version

## Contributing

We welcome contributions! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support, email support@educationplatform.com or open an issue on GitHub.

## Author

**tadesejima611-stack**
- GitHub: [@tadesejima611-stack](https://github.com/tadesejima611-stack)

---

**Made with ❤️ for Education**
