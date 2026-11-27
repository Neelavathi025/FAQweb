# 🎓 Campus FAQ – College Help Center

A simple and responsive web-based FAQ (Frequently Asked Questions) application designed to help college students quickly find answers to common campus-related queries.

## 📌 About the Project

Campus FAQ is a web application that provides students with quick access to important college information, such as library timings, password resets, fee payments, and leave applications.

It also includes an admin panel that allows users to add new questions and answers. The FAQs are stored in the browser's Local Storage, ensuring that added questions remain available even after refreshing the page.

## ✨ Features

- **FAQ Display:** Displays commonly asked college-related questions and answers.
- **Search Functionality:** Search for questions using keywords.
- **Expandable FAQs:** Click on a question to reveal or hide its answer.
- **Admin Panel:** Add new questions and answers.
- **Duplicate Prevention:** Prevents adding questions that already exist.
- **Local Storage:** Saves FAQs in the browser so they persist after refreshing.
- **Responsive Design:** Works on desktop and mobile devices.
- **User-Friendly Interface:** Clean layout with simple navigation.

## 🛠️ Technologies Used

- **HTML5** – Structures the webpage.
- **CSS3** – Provides styling, layout, animations, and responsive design.
- **JavaScript** – Handles search, FAQ interactions, form validation, and data storage.
- **Browser Local Storage** – Stores FAQ data locally.

## 📂 Project Structure

```text
Campus-FAQ/
│
├── index.html      # Main webpage structure
├── style.css       # Styling and responsive layout
├── script.js       # FAQ functionality and logic
└── README.md       # Project documentation
```

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Navigate to the project folder:

   ```bash
   cd Campus-FAQ
   ```

3. Open `index.html` in your web browser.

4. Explore the FAQs, use the search bar, and add new FAQs through the Admin Panel.

## 💡 How It Works

1. The application initially displays a set of predefined FAQs.
2. Users can search for questions using the search bar.
3. Clicking a question expands or collapses its corresponding answer.
4. The admin panel allows users to add new questions and answers.
5. JavaScript checks for duplicate questions before adding them.
6. New FAQs are saved using browser Local Storage.
7. Saved FAQs are automatically loaded when the page is reopened.

## ⚠️ Limitations

- FAQ data is stored locally in the user's browser.
- Data is not synchronized across different devices or browsers.
- The admin panel does not have authentication or access control.
- It is currently a frontend-only application without a backend database.

## 🔮 Future Enhancements

- Admin login and authentication.
- Backend integration with a database.
- Separate categories for different college departments.
- Edit and delete FAQ options.
- Cloud-based storage for sharing FAQs across devices.

## 👩‍💻 Author

Developed as a frontend web development project using HTML, CSS, and JavaScript.

---

⭐ If you find this project useful, consider giving the repository a star!
