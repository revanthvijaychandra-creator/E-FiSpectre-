This guide provides comprehensive instructions for contributing to **E-fiSpectre** 🎙️, a high-performance framework for CSI-based human activity recognition and sensing.

---

## 📋 Table of Contents

* [🤝 Code of Conduct](https://www.google.com/search?q=%23-code-of-conduct)
* [🚀 First-Time Contributors](https://www.google.com/search?q=%23-first-time-contributors)
* [🛠️ Development Setup](https://www.google.com/search?q=%23%EF%B8%8F-development-setup)
* [💻 Code Contributions](https://www.google.com/search?q=%23-code-contributions)
* [📊 Data Contributions](https://www.google.com/search?q=%23-data-contributions)
* [📝 Documentation](https://www.google.com/search?q=%23-documentation)
* [🐛 Reporting Issues](https://www.google.com/search?q=%23-reporting-issues)
* [⚖️ License](https://www.google.com/search?q=%23%EF%B8%8F-license)

---

## 🤝 Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](https://www.google.com/search?q=CODE_OF_CONDUCT.md). By participating, you agree to maintain a respectful and inclusive environment for everyone.

---

## 🚀 First-Time Contributors

New to open source? We welcome you! 🌟

1. Read this entire guide before starting your first Pull Request (PR).
2. Browse [GitHub Issues](https://www.google.com/search?q=https://github.com/revanthvijaychandra-creator/E-fiSpectre/issues) for labels like `good first issue` or `documentation`.
3. Don't be afraid to ask questions in issue comments—we're here to help!

---

## 🛠️ Development Setup

### Prerequisites

* 
**Python 3.12** (Recommended) 


* 
**ESP32 hardware**: S3 or C6 models are recommended for optimal CSI support 


* 
**Home Assistant**: Optional, for testing ESPHome component integration 



### Environment Setup

Run these commands to prepare your workspace:

```bash
# Clone the official repository
git clone https://github.com/revanthvijaychandra-creator/E-fiSpectre
cd E-fiSpectre

# Setup virtual environment
python3 -m venv venv
source venv/bin/activate  # macOS/Linux
# venv\Scripts\activate   # Windows

# Install required dependencies
pip install -r micro-e-fispectre/requirements.txt

```

(Note:  specifies the install path relative to the `micro-e-fispectre` directory.)

### 🧪 Running Tests

* 
**Python (Micro-ESPectre)**: Run `pytest tests/ -v`.


* 
**C++ (ESPHome component)**: Run `pio test` within the `test` directory.



---

## 💻 Code Contributions

### Git Workflow

1. 
**Fork** the repository at [revanthvijaychandra-creator/E-fiSpectre](https://github.com/revanthvijaychandra-creator/E-fiSpectre).


2. 
**Clone** your fork and create a branch: `git checkout -b feat/your-feature-name`.


3. **Commit** your changes using descriptive messages:
* 
`feat`: New features.


* 
`fix`: Bug fixes.


* 
`docs`: Documentation updates.


* 
`refactor`: Code cleanup without functional changes.





### 📏 Coding Standards

* 
**Python**: Must be MicroPython compatible (avoid `asyncio`, focus on memory efficiency).


* 
**C++**: Use the ESP-IDF framework (not Arduino) and follow ESPHome component standards.


* 
**Logging**: Use `ESP_LOGD`, `ESP_LOGI`, etc., for C++ components.



---

## 📊 Data Contributions

Help us build the world's best CSI dataset for ML training! 🧠

### How to Help

1. 
**Collect**: Follow the [ML_DATA_COLLECTION.md](https://www.google.com/search?q=micro-espectre/ML_DATA_COLLECTION.md) guide.


2. 
**Quality Control**: Provide at least 10 samples per label (30+ seconds each).


3. 
**Submit**: Upload data to `micro-espectre/data/<label>/` via a PR.



### Priority Gestures 🔴

We are currently prioritizing the following motions:

* **High**: `swipe_left`/`right`, `push`/`pull`, `circle_cw`/`ccw`.
* **Medium**: `clap`, `sit_down`/`stand_up`, `fall`.
* **Low**: `idle` (baseline noise).

---

## 📝 Documentation

Documentation is as important as code! 📖

* 
**README.md**: General overview.


* 
**SETUP.md**: Technical installation guides.


* 
**ALGORITHMS.md**: Deep dives into the science of CSI sensing.



---

## 🐛 Reporting Issues

### Bug Reports

Before opening a new issue, search existing ones. If you find a new bug, include:

1. 
**Environment**: Your ESP32 model and firmware version.


2. 
**Steps**: Clear, numbered steps to reproduce the error.


3. **Logs**: Relevant terminal output or error messages.

### Feature Requests

Clearly state the **Use Case** (why we need it) and your **Proposed Solution**.

---

## ⚖️ License

By contributing to **E-fiSpectre**, you agree that your work will be licensed under the **GPLv3**. You retain copyright over your contributions while ensuring the project remains free and open source.

---