# RAG Project with LlamaIndex 

## סקירה כללית
פרויקט זה מיישם מערכת Retrieval-Augmented Generation (RAG) מתקדמת המבוססת על ספריית **LlamaIndex**. המערכת מאפשרת לתשאל ולהפיק תובנות מתוך מאגר מסמכי Markdown שנאספו במהלך פיתוח פרויקט ה-"Text Analyzer".

הייחודיות של המערכת טמונה בשילוב של שני ערוצי מידע:
1.  **חיפוש סמנטי (Vector Store):** שימוש ב-Pinecone לאחזור מידע מתוך טקסט חופשי ומאמרים.
2.  **נתונים מובנים (Structured Data):** חילוץ נתונים למסד נתונים MongoDB ושאילתת נתונים ספציפיים.

---

## ארכיטקטורה וזרימת עבודה (Workflows)

המערכת בנויה משני נתיבי עיבוד נתונים מרכזיים המופעלים בעת אתחול המערכת:

### 1. מסלול המידע הבלתי-מובנה (Vector Search)
במסלול זה, המערכת קולטת את קבצי ה-Markdown, מפרקת אותם ליחידות מידע (Nodes) ומאנדקסת אותם בבסיס נתונים וקטורי.
* **Ingestion:** קריאת הנתונים והכנתם.
* **Pinecone Engine:** יצירת מנוע השאילתות הסמנטי.

<p align="center">
  <img src="./workflows_drowings/ingestion.png" width="45%" />
  <img src="./workflows_drowings/pinecone_query.png" width="45%" />
</p>

### 2. מסלול המידע המובנה (Structured Data)
במסלול זה, המערכת משתמשת ב-LLM כדי לחלץ ישויות, החלטות ונתונים טכניים מתוך הטקסט ושומרת אותם כנתונים מובנים ב-MongoDB.
* **Extractor Workflow:** תהליך החילוץ והגדרת הסכימה.
* **Mongo Engine:** יצירת מנוע המאפשר שאילתות מורכבות על הנתונים שחולצו.

<p align="center">
  <img src="./workflows_drowings/exctractor_workflow.png" width="45%" />
  <img src="./workflows_drowings/mongo_query_workflow.png" width="45%" />
</p>
---

## טכנולוגיות
* **Framework:** LlamaIndex (Core, LLMs, Embeddings, Vector Stores)
* **LLM & Embeddings:** Google Gemini (GoogleGenAI)
* **Vector Database:** Pinecone
* **NoSQL Database:** MongoDB (AsyncIOMotorClient)
* **UI:** Gradio
* **Environment Management:** python-dotenv

---

## מבנה הפרויקט
* `main.py`: נקודת הכניסה לאפליקציה, אתחול המערכות וניהול ה-Router.
* `src/config.py`: הגדרות מרכזיות עבור ה-LLM, מודל ה-Embeddings וקישוריות ל-Pinecone.
* `src/mongo_workflow_engine.py`: מנוע עזר להרצת שאילתות מול ה-Workflow של MongoDB בצורה אסינכרונית.
* `src/agent_events.py` & `src/extractor_events.py`: הגדרת ה-Workflows השונים לעיבוד המידע.
* `data/`: תיקייה המכילה את קבצי ה-Markdown (כמו ה-README של Text Analyzer) המשמשים כבסיס הידע.

---

## הוראות הרצה

### דרישות קדם
* Python 3.12 ומעלה.
* מפתחות API עבור Google Gemini ו-Pinecone.
* מסד נתונים MongoDB פעיל.

### התקנה והרצה
1.  העתק את הפרויקט למחשב המקומי.
2.  צור קובץ `.env` והזן את המשתנים הבאים:
    ```env
    GEMINI_API_KEY=your_key
    LLM=gemini-1.5-flash
    EMBEDDING_LLM=models/text-embedding-004
    PINECONE_API_KEY=your_key
    PINECONE_INDEX_NAME=your_index
    MONGO_URI=your_mongodb_uri
    DB_NAME=your_db
    COLLECTION_NAME=your_collection
    ```
3.  התקן את התלותיות באמצעות המנהל המועדף עליך (pip/uv).
4.  הרצת היישום:
    ```bash
    python main.py
    ```
המערכת תפעיל ממשק Gradio בכתובת המקומית.

---

## הערות טכניות
* המערכת כוללת הגדרת תעודת SSL ספציפית ב-`config.py` עבור תאימות עם רשת נטפרי בעבודה מול Pinecone.
* התקשורת מול MongoDB מתבצעת בצורה אסינכרונית מלאה לביצועים אופטימליים.

_הערה: פרויקט זה בוצע למטרות לימודיות בלבד._
