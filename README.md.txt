# 1. Clone repo
git clone https://github.com/yourusername/address-book-api.git
cd address-book-api

# 2. Create virtual environment
python -m venv venv

# 3. Activate
# Windows
venv\Scripts\activate
# Mac/Linux
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Run app
uvicorn app.main:app --reload