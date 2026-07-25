# CalcMate 🧮

A beautifully designed, highly scalable, and comprehensive all-in-one calculator application built with **Flutter**. CalcMate aims to replace the need for multiple single-purpose calculation apps by offering everything from standard mathematical operations to complex financial and unit conversions in a single, cohesive, and fast application.

## 🚀 Features

CalcMate currently features **13 robust calculators**, each built with precision and a unified design language:

### 🔢 Mathematics
* **Scientific Calculator**: Advanced mathematical expressions including trigonometry, logarithms, exponents, and history using `math_expressions`.
* **Percentage Calculator**: Quick percentage increases, decreases, and ratio calculations.

### 💰 Finance & Business
* **Currency Converter**: Real-time exchange rates powered by the [Frankfurter API](https://www.frankfurter.app/), complete with offline caching via Hive.
* **EMI & Loan Calculator**: Detailed loan amortization schedules with principal/interest breakdowns.
* **GST Calculator**: Quickly add or remove Goods and Services Tax with predefined tax slabs.
* **Profit & Loss Calculator**: Calculate margins, profit, loss, and ROI.
* **Discount Calculator**: Determine final prices after applying multiple discount rates.

### 📐 Everyday Utilities
* **Unit Converter**: Extensive unit conversions for Length, Weight, Temperature, Area, Volume, and more.
* **Weight Calculator**: Calculate total weights and prices based on custom rates.
* **BMI Calculator**: Body Mass Index calculator with health categorization.
* **Age Calculator**: Precise age calculation down to the days and months.
* **Date Difference**: Calculate the exact duration between two calendar dates.
* **Fuel Cost Calculator**: Estimate travel costs based on distance, mileage, and fuel price.

---

## 🎨 Architecture & Tech Stack

CalcMate is designed with scalability and maintainability in mind, utilizing modern Flutter best practices.

* **Framework**: [Flutter](https://flutter.dev/) & Dart
* **State Management**: [Riverpod](https://riverpod.dev/) (`flutter_riverpod`) for reactive, predictable, and testable state handling.
* **Routing**: [GoRouter](https://pub.dev/packages/go_router) utilizing `StatefulShellRoute.indexedStack` to ensure bottom navigation state and animations are perfectly preserved across tabs.
* **Local Storage**: [Hive](https://docs.hivedb.dev/) for blazing-fast, lightweight NoSQL persistence (used for history, favorites, and settings).
* **Networking**: HTTP package combined with the Repository Pattern for robust API interactions.
* **Design System**: Strict adherence to **Material 3 (M3)** with a highly polished, custom dark-mode aesthetic. 

### 🏗️ Shared UI Framework
Rather than rebuilding UIs from scratch, CalcMate relies on a custom Shared UI Framework located in `lib/core/widgets`. 
* Standardized `TextFormField` inputs (`CalculatorNumberField`).
* Consistent `CalculatorResultCard` for displaying breakdowns.
* Unified action buttons (Copy, Share, Save, Clear).

---

## 🛠️ Getting Started

### Prerequisites
* Flutter SDK (Latest Stable)
* Dart SDK
* Android Studio / VS Code

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/calcmate.git
   ```

2. Navigate into the project directory:
   ```bash
   cd calcmate/app
   ```

3. Install dependencies:
   ```bash
   flutter pub get
   ```

4. Run the app:
   ```bash
   flutter run
   ```

## 📂 Folder Structure

```text
lib/
├── core/
│   ├── calculators/      # Shared calculation interfaces & history models
│   ├── themes/           # Material 3 color schemes and typography
│   └── widgets/          # Shared UI Framework components
├── features/
│   ├── age/
│   ├── currency/
│   ├── home/
│   ├── loan/
│   ├── scientific/
│   └── ... (all calculators are modularized by feature)
├── screens/              # Global screens (Settings, Favorites, History)
└── main.dart             # App entry point & GoRouter configuration
```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/yourusername/calcmate/issues).

1. Fork the project.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📝 License
This project is open-source and available under the [MIT License](LICENSE).
