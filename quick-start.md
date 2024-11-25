## Installation Guide

### Step 1: Clone the Repository
Make sure you have [Git](https://git-scm.com/) installed. Clone the repository and navigate into the project directory:
```bash
git clone https://github.com/The-Powerpuff-Girls3/slash-phase7.git
cd slash-phase7
```

### Step 2: Install Python and Required Packages
Ensure [Python 3](https://www.python.org/downloads/) and [Pip](https://pip.pypa.io/en/stable/installation/) are installed. Install the required Python packages:
```bash
pip3 install -r requirements.txt
```

### Step 3: Install PostgreSQL
Download and install [PostgreSQL](https://www.postgresql.org/download/) if it's not already installed on your system.

### Step 4: Configure Database Connection
1. Open the database.py file in the project directory.

2. Locate the section defining database connection settings
```python
username = 'postgres'
password = 'pass'
```

### Step 5: Run the Backend
```bash
cd src

# For Mac/Linux
python3 main.py

# For Windows
python main.py
```

### Step 6: Launch the User Interface
```bash
cd ..

# For Mac/Linux
python3 -m streamlit run slash_user_interface.py

# For Windows
streamlit run slash_user_interface.py
```
Enjoy!
Start using the app to explore its functionality. 🎉