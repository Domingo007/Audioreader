# 🎧 AudioReader

**AudioReader** to aplikacja Streamlit stworzona z myślą o podcasterach, youtuberach i twórcach treści. Umożliwia:
- transkrypcję plików audio i wideo (MP4, MOV),
- tworzenie transkrypcji ze znacznikami czasowymi,
- generowanie podsumowania i najważniejszych tematów rozmowy,
- tworzenie opisów i hashtagów do klipów social media,
- generowanie opisów do YouTube.

---

## 🚀 Uruchomienie aplikacji

1. **Krok 1 – Stwórz środowisko (opcjonalnie):**
```bash
python -m venv venv
source venv/bin/activate       # Linux/macOS
venv\Scripts\activate          # Windows
````

2. **Krok 2 – Zainstaluj zależności:**

```bash
pip install -r requirements.txt
```

3. **Krok 3 – Ustaw swój klucz OpenAI:**

Stwórz plik `.env` w katalogu głównym i dodaj:

```
OPENAI_API_KEY=sk-...
```

4. **Krok 4 – Uruchom aplikację:**

```bash
streamlit run app.py
```

> Domyślnie aplikacja otworzy się w przeglądarce pod adresem `http://localhost:8501`

---

## 📦 Zawartość projektu

* `app.py` – główny plik aplikacji Streamlit
* `requirements.txt` – zależności projektu
* `.env` – plik z kluczem API (trzymany lokalnie)
* `README.md` – dokumentacja projektu

---

## ⚙️ Wymagania systemowe

* Python 3.9 lub wyższy
* ffmpeg (do konwersji audio z wideo)

Na systemie Linux/macOS zainstaluj ffmpeg:

```bash
sudo apt install ffmpeg        # Ubuntu/Debian
brew install ffmpeg            # macOS
```

Na Windows: pobierz z [https://ffmpeg.org/download.html](https://ffmpeg.org/download.html) i dodaj do zmiennej PATH.

---

## 📬 Kontakt

Projekt stworzony przez Dominika w ramach ścieżki Data Science.

