
# 📝 Dialogue Text Summarization Using a Fine-Tuned T5 Model

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue.svg" />
  <img src="https://img.shields.io/badge/Model-T5--Small-orange.svg" />
  <img src="https://img.shields.io/badge/Framework-PyTorch-red.svg" />
  <img src="https://img.shields.io/badge/HuggingFace-Transformers-yellow.svg" />
  <img src="https://img.shields.io/badge/Interface-Gradio-purple.svg" />
  <img src="https://img.shields.io/badge/Status-Completed-success.svg" />
</p>

<p align="center">
  An NLP-based dialogue summarization system that uses a fine-tuned T5 Transformer model to generate concise and meaningful summaries from conversational text.
</p>

---

## 📌 Project Overview

**Dialogue Text Summarization Using a Fine-Tuned T5 Model** is a Natural Language Processing (NLP) project that automatically generates short and meaningful summaries from two-person conversational dialogues.

The project uses the pre-trained **T5-small (Text-to-Text Transfer Transformer)** model and fine-tunes it on the SamSum dialogue summarization dataset.

The system learns to identify important information from conversations and convert it into concise summaries while preserving the original meaning.

This project implements the complete deep learning workflow, including:

- Dataset loading and exploration
- Text preprocessing and tokenization
- Transformer model fine-tuning
- Model evaluation using ROUGE metrics
- Interactive summarization using Gradio

## 🎯 Objectives

- To develop an automated dialogue summarization system.
- To understand and implement Transformer-based NLP models.
- To fine-tune a pre-trained T5-small model for abstractive summarization.
- To evaluate summarization performance using ROUGE metrics.
- To build an interactive web interface for real-time dialogue summarization.

## 📂 Dataset

**Dataset:** [SamSum Dataset](https://huggingface.co/datasets/knkarthick/samsum)

The SamSum dataset contains approximately 16,000 messenger-style conversations with corresponding human-written summaries.

Each dataset record contains:

| Column | Description |
|---|---|
| Dialogue | Original conversational text |
| Summary | Human-written summary |
| ID | Unique dialogue identifier |

**Dataset characteristics:**
- Two-person messenger-style conversations.
- Informal language and everyday discussions.
- Human-generated reference summaries.
- Training, validation, and test splits.

## 🧠 Model Architecture

**Model:** T5-small

T5 (Text-to-Text Transfer Transformer) is a sequence-to-sequence Transformer architecture that converts NLP tasks into a text-to-text format.

In this project, T5-small is fine-tuned to understand conversations and generate their summaries.

**Model configuration:**

| Parameter | Value |
|---|---|
| Pre-trained model | t5-small |
| Input prefix | `summarize: ` |
| Maximum input length | 512 tokens |
| Maximum summary length | 64 tokens |
| Number of epochs | 3 |
| Learning rate | 3e-4 |
| Batch size | 8 |
| Framework | PyTorch |

## ⚙️ Project Workflow

The project follows these steps:

1. **Data Collection:** Load the SamSum dataset using Hugging Face Datasets.
2. **Data Exploration:** Analyze dialogue lengths, summary lengths, and dataset distributions.
3. **Preprocessing:** Clean and prepare dialogue and summary text.
4. **Tokenization:** Convert text into numerical token representations using the T5 tokenizer.
5. **Fine-Tuning:** Train the pre-trained T5-small model on the dialogue summarization dataset.
6. **Evaluation:** Measure model performance using ROUGE-1, ROUGE-2, and ROUGE-L.
7. **Deployment:** Create an interactive Gradio interface for generating summaries.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| PyTorch | Deep learning framework |
| Hugging Face Transformers | Pre-trained Transformer model |
| Hugging Face Datasets | Dataset loading and processing |
| Evaluate | Model evaluation |
| ROUGE | Summarization evaluation metrics |
| Gradio | Interactive web interface |
| Google Colab | Model training environment |

## 📊 Model Evaluation

The model is evaluated using ROUGE (Recall-Oriented Understudy for Gisting Evaluation), a metric commonly used to assess automatic text summarization.

The following metrics are used:

- **ROUGE-1:** Measures unigram overlap between generated and reference summaries.
- **ROUGE-2:** Measures bigram overlap between generated and reference summaries.
- **ROUGE-L:** Measures the longest common subsequence between generated and reference summaries.

### Performance Comparison

| Model | ROUGE-1 | ROUGE-2 | ROUGE-L |
|---|---:|---:|---:|
| Base T5-small | XX.XX | XX.XX | XX.XX |
| Fine-tuned T5-small | XX.XX | XX.XX | XX.XX |

**Note:** Replace the placeholder values with the actual evaluation scores obtained from your notebook. Do not report estimated scores as experimental results.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
```

### 2. Navigate to the Project Directory

```bash
cd YOUR-REPO-NAME
```

### 3. Install Dependencies

```bash
pip install torch transformers datasets evaluate rouge_score sentencepiece gradio accelerate
```

### 4. Run the Project

The easiest way to execute this project is through Google Colab.

<p align="center">
  <a href="https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO-NAME/blob/main/YOUR-NOTEBOOK-NAME.ipynb">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/>
  </a>
</p>

**Execution steps:**

1. Open the notebook using Google Colab.
2. Select **Runtime → Change runtime type**.
3. Choose **GPU** as the hardware accelerator.
4. Run all notebook cells.
5. Wait for model training and evaluation to complete.
6. Launch the Gradio interface.
7. Enter a conversation and generate its summary.

## 💻 Example

**Input Dialogue:**

```text
Person 1: Hey, are you coming to the meeting tomorrow?
Person 2: Yes, I will be there at 10 AM.
Person 1: Great! Please bring the project report.
Person 2: Sure, I have already completed it.
```

**Expected Summary:**

```text
Person 2 confirms attendance at tomorrow's 10 AM meeting
and agrees to bring the completed project report.
```

*Note: This is an illustrative example. Actual generated output may vary.*

## 🌐 Interactive Demo

The project includes a Gradio-based web interface that allows users to:

- Enter custom conversational text.
- Generate summaries using the fine-tuned T5 model.
- View the generated summary instantly.
- Experiment with different dialogue inputs.

**Demo Screenshot:**

<!-- Add your Gradio interface screenshot below -->

![Gradio Demo](images/gradio_demo.png)

## 📁 Project Structure

```text
Dialogue-Text-Summarization/
│
├── notebook/
│   └── dialogue_summarization.ipynb
│
├── images/
│   └── gradio_demo.png
│
├── model/
│   └── README.md
│
├── README.md
│
└── requirements.txt
```

*The structure above is a suggested organization. Update it to match your actual repository.*

## ⚠️ Limitations

- May struggle with extremely long conversations.
- May miss important context in complex discussions.
- Informal language, slang, and grammatical errors can affect summary quality.
- Generated summaries may occasionally contain inaccurate or missing information.
- The T5-small model has limited capacity compared with larger Transformer models.

## 🔮 Future Enhancements

- Experiment with larger Transformer models such as T5-base.
- Improve summarization accuracy through hyperparameter tuning.
- Support multi-person conversations.
- Handle longer conversations using improved context management.
- Explore multilingual dialogue summarization.
- Deploy the application using Hugging Face Spaces or other cloud platforms.

## 👩‍💻 Author

**Nivedha**

Final Year Project

Artificial Intelligence and Data Science

## 📚 References

1. [T5: Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer](https://arxiv.org/abs/1910.10683)
2. [SamSum Dataset](https://huggingface.co/datasets/knkarthick/samsum)
3. [Hugging Face Transformers Documentation](https://huggingface.co/docs/transformers/index)
4. [Hugging Face Datasets Documentation](https://huggingface.co/docs/datasets/index)
5. [Gradio Documentation](https://www.gradio.app/docs)

---

<p align="center">
  ⭐ If you find this project useful, consider giving it a star!
</p>

