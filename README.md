# 💱 Currency Converter

<div align="center">

![Currency Converter](https://img.shields.io/badge/Currency-Converter-brightgreen?style=for-the-badge&logo=javascript)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

*A sleek, real-time currency converter with live exchange rates and country flags*

[🚀 Live Demo](#demo) • [📋 Features](#features) • [🛠️ Installation](#installation) • [📖 Usage](#usage)

</div>

---

## 🌟 Features

<table>
<tr>
<td width="50%">

### ✨ **Core Features**
- 🔄 **Real-time Exchange Rates** - Live data from reliable API
- 🏳️ **Dynamic Country Flags** - Visual currency representation
- 💰 **Multi-Currency Support** - 150+ currencies available
- 📱 **Responsive Design** - Works on all devices
- ⚡ **Instant Conversion** - No page refresh needed

</td>
<td width="50%">

### 🎨 **User Experience**
- 🎯 **Clean Interface** - Minimalist and intuitive design
- 🔄 **Currency Swap** - Quick currency switching
- ✅ **Input Validation** - Smart error handling
- 🎨 **Beautiful Styling** - Modern CSS design
- 🚀 **Fast Performance** - Optimized JavaScript

</td>
</tr>
</table>

---

## 🖼️ Preview

<div align="center">

```
┌─────────────────────────────────────┐
│           Currency Converter        │
├─────────────────────────────────────┤
│  Enter Amount: [    1.00    ]      │
│                                     │
│  From: 🇺🇸 USD  ⇄  🇮🇳 INR  :To   │
│                                     │
│  1 USD = 83.25 INR                 │
│                                     │
│     [ Get Exchange Rate ]           │
└─────────────────────────────────────┘
```

</div>

---

## 🚀 Quick Start

### Prerequisites
- 🌐 Modern web browser
- 🔗 Internet connection (for API calls)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/currency-converter.git
   cd currency-converter
   ```

2. **Open in browser**
   ```bash
   # Simply open index.html in your browser
   open index.html
   # or
   double-click index.html
   ```

3. **Start converting!** 🎉

---

## 📁 Project Structure

```
currency-converter/
├── 📄 index.html          # Main HTML structure
├── 🎨 style.css           # Styling and layout
├── ⚙️ script.js           # Main functionality
├── 📊 codes.js            # Currency-country mapping
├── 🔧 script2.js          # Alternative implementation
└── 📖 README.md           # This file
```

---

## 🛠️ Technical Details

### 🔧 **Technologies Used**

| Technology | Purpose | Version |
|------------|---------|---------|
| ![HTML5](https://img.shields.io/badge/-HTML5-E34F26?style=flat&logo=html5&logoColor=white) | Structure | HTML5 |
| ![CSS3](https://img.shields.io/badge/-CSS3-1572B6?style=flat&logo=css3&logoColor=white) | Styling | CSS3 |
| ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) | Functionality | ES6+ |
| ![Font Awesome](https://img.shields.io/badge/-Font%20Awesome-339AF0?style=flat&logo=fontawesome&logoColor=white) | Icons | 6.6.0 |

### 🌐 **APIs Used**
- **Exchange Rates**: [Fawaz Ahmed Currency API](https://github.com/fawazahmed0/currency-api)
- **Country Flags**: [FlagsAPI](https://flagsapi.com/)

---

## 💻 Code Highlights

### 🔄 **Dynamic Currency Loading**
```javascript
// Populate dropdowns with all available currencies
for (let select of dropdowns) {
    for (let currCode in countryList) {
        let newOption = document.createElement("option");
        newOption.innerText = currCode;
        newOption.value = currCode;
        select.append(newOption);
    }
}
```

### 🏳️ **Flag Updates**
```javascript
// Update flag when currency changes
const updateFlag = (element) => {
    let currCode = element.value;
    let countryCode = countryList[currCode];
    let newSrc = `https://flagsapi.com/${countryCode}/flat/64.png`;
    element.parentElement.querySelector("img").src = newSrc;
};
```

### 💱 **Real-time Conversion**
```javascript
// Fetch live exchange rates
const URL = `${BASE_URL}/${fromCurr.value.toLowerCase()}/${toCurr.value.toLowerCase()}.json`;
let response = await fetch(URL);
let data = await response.json();
let rate = data[toCurr.value.toLowerCase()];
```

---

## 🎯 Usage Guide

### 📝 **Step-by-Step**

1. **Enter Amount** 💰
   - Input the amount you want to convert
   - Minimum value is 1

2. **Select Currencies** 🔄
   - Choose source currency from "From" dropdown
   - Choose target currency from "To" dropdown
   - Flags update automatically

3. **Get Rate** 📊
   - Click "Get Exchange Rate" button
   - View real-time conversion result

4. **Swap Currencies** ⚡
   - Use the swap icon to quickly reverse conversion

---

## 🌍 Supported Currencies

<details>
<summary><strong>Click to view all 150+ supported currencies</strong></summary>

| Code | Currency | Country |
|------|----------|---------|
| USD | US Dollar | United States |
| EUR | Euro | European Union |
| GBP | British Pound | United Kingdom |
| JPY | Japanese Yen | Japan |
| INR | Indian Rupee | India |
| CAD | Canadian Dollar | Canada |
| AUD | Australian Dollar | Australia |
| CHF | Swiss Franc | Switzerland |
| CNY | Chinese Yuan | China |
| ... | *and 140+ more* | ... |

</details>

---

## 🎨 Customization

### 🎨 **Styling**
Modify `style.css` to customize:
- Color scheme
- Layout dimensions
- Font styles
- Button designs

### ⚙️ **Functionality**
Extend `script.js` to add:
- Historical rates
- Currency trends
- Favorite currencies
- Offline mode

---

## 🐛 Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| 🚫 Exchange rates not loading | Check internet connection |
| 🏳️ Flags not displaying | Verify FlagsAPI accessibility |
| 💰 Invalid amount error | Enter positive numbers only |
| 🔄 Conversion not working | Ensure both currencies are selected |

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### 💡 **Ideas for Contribution**
- [ ] Add currency history charts
- [ ] Implement dark/light theme toggle
- [ ] Add currency calculator
- [ ] Create mobile app version
- [ ] Add cryptocurrency support

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- 🌟 [Fawaz Ahmed](https://github.com/fawazahmed0) for the free currency API
- 🏳️ [FlagsAPI](https://flagsapi.com/) for country flag images
- 🎨 [Font Awesome](https://fontawesome.com/) for beautiful icons
- 💡 The open-source community for inspiration

---

## 📞 Contact & Support

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yourusername)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your.email@example.com)

**Found this helpful? Give it a ⭐!**

</div>

---

<div align="center">

**Made with ❤️ and JavaScript**

*Happy Converting! 💱*

</div>