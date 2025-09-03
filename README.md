import streamlit as st
from transformers import pipeline
from gtts import gTTS
import tempfile

# Page config
st.set_page_config(page_title="Echoverse Audiobook", page_icon="📖", layout="centered")

# Title and description
st.title("📖 Echoverse - AI Audiobook Generator")
st.markdown("""
Welcome to **Echoverse**!  
Upload or enter your text, let our AI **summarize** it, and listen to a **concise audiobook narration**.  
A seamless way to consume content quickly. 🎧
""")

# Input section
option = st.radio("Choose input type:", ("✍️ Enter Text", "📂 Upload File"))

text_content = ""

if option == "✍️ Enter Text":
    text_content = st.text_area("Enter your text here:", height=200, placeholder="Paste an article, story, or notes...")

elif option == "📂 Upload File":
    uploaded_file = st.file_uploader("Upload a .txt file", type=["txt"])
    if uploaded_file is not None:
        text_content = uploaded_file.read().decode("utf-8")

# Summarization + TTS
if st.button("✨ Generate Audiobook"):
    if text_content.strip() == "":
        st.warning("⚠️ Please enter or upload some text first.")
    else:
        with st.spinner("Processing your audiobook... ⏳"):

            # Step 1: Summarize the text
            summarizer = pipeline("summarization", model="facebook/bart-large-cnn")
            summary = summarizer(text_content, max_length=120, min_length=40, do_sample=False)[0]['summary_text']

            st.subheader("📝 AI Summary")
            st.write(summary)

            # Step 2: Convert summary to audio
            tts = gTTS(text=summary, lang="en")
            audio_path = tempfile.mktemp(suffix=".mp3")
            tts.save(audio_path)

            # Step 3: Play + Download
            st.subheader("🎧 Audiobook Narration")
            st.audio(audio_path)
            with open(audio_path, "rb") as f:
                st.download_button("⬇️ Download Audiobook", f, file_name="audiobook_summary.mp3")

        st.success("✅ Audiobook generated successfully!")
