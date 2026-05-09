# 💰 AI Expense Leak Finder

A dynamic, interactive web app that analyzes your monthly expenses and identifies "leaks" — subscriptions, habits, and categories where money is wasted.

## 🌟 Features

- **Dark Theme UI** — Modern, professional interface with gradient backgrounds and smooth animations
- **Interactive Charts**
  - Pie chart showing expense distribution
  - Bar chart comparing spending to budget
  - High-resolution rendering for all devices
  
- **Smart Analysis**
  - Leak Score (0-100) identifying problematic spending
  - Top 3 leak categories highlighted
  - Per-category breakdown with progress bars
  
- **Currency Support** 💱
  - USD, EUR, GBP, JPY, INR, AUD, CAD
  - Real-time currency symbol updates across the app
  
- **AI-Powered Suggestions** 💡
  - Personalized tips for each expense category
  - Specific savings calculations
  - Smart recommendations for better budgeting
  
- **Dynamic Effects**
  - Smooth animations and transitions
  - Hover effects on all interactive elements
  - Staggered card animations for visual appeal
  - Glowing focus states on inputs

## 🚀 How It Works

1. **Enter Your Income** — Input your monthly take-home amount
2. **Add Expenses** — Fill in 8 expense categories (rent, food, subscriptions, etc.)
3. **Select Currency** — Choose your preferred currency
4. **Analyze** — Click "Find Leaks" to get instant analysis
5. **Review Results** — See charts, suggestions, and potential savings

## 📊 Smart Suggestions Include

- Housing cost optimization (if > 35% of income)
- Meal planning strategies (if dining out > 10%)
- Subscription audits
- Smart shopping techniques (30-day rule)
- Commute alternatives to reduce transport costs
- Wealth building tips (for savers)

## 💻 Technologies

- **HTML5** — Semantic markup
- **CSS3** — Gradients, animations, flexbox, responsive design
- **Vanilla JavaScript** — No frameworks, pure JS logic
- **Canvas API** — High-resolution chart rendering

## 📱 Responsive Design

- Works on desktop, tablet, and mobile
- Auto-scaling charts for all screen sizes
- Touch-friendly inputs and buttons

## 🎨 Design

- Professional dark theme (#0d1117)
- GitHub-inspired color palette
- Glassmorphic cards with depth effects
- Monospace/sans-serif typography
- Smooth 0.3s transitions

## ⚙️ Leak Thresholds

Categories flagged as "leaks" based on % of income:
- **Rent/Housing**: > 35%
- **Groceries**: > 12%
- **Dining Out**: > 10%
- **Subscriptions**: > 5%
- **Shopping**: > 15%
- **Entertainment**: > 10%
- **Transport**: > 12%

## 🔧 Installation & Usage

Simply open `index.html` in your browser! No installation, build tools, or dependencies required.

```
1. Download or clone the repository
2. Open index.html in any modern web browser
3. Start analyzing your expenses
```

## 📄 Files

- `index.html` — Main application
- `style.css` — All styling and animations

## 🌐 Live Demo

Visit the GitHub Pages link: [Your repo URL]

## 💡 Tips for Better Results

- Be honest with your expense entries
- Include all regular monthly expenses
- Review results monthly to track progress
- Use suggestions as starting points for budget adjustments

## 📝 Example Scenario

**Income**: $5,000/month

**Expenses**:
- Rent: $1,500 (30%) ✓
- Groceries: $350 (7%) ✓
- Dining Out: $600 (12%) ⚠️ Leak!
- Subscriptions: $80 (1.6%) ✓
- Transport: $800 (16%) ⚠️ Leak!
- Shopping: $400 (8%) ✓
- Entertainment: $200 (4%) ✓
- Misc: $150 (3%) ✓

**Results**: Leak Score 28/100, Potential Monthly Savings: $300

## 🎯 Future Enhancements

- Save data to localStorage
- Monthly comparison charts
- Export reports as PDF
- Budget goal tracking
- Investment recommendations

---

**Made with ❤️ for smarter spending**
