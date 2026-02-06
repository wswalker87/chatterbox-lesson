# Chatterbots — Lesson Project

A minimal lesson project demonstrating a simple chatbot using the [ChatterBot](https://github.com/gunthercox/ChatterBot) library in Python.

This project is a great starting point for learning about chatbots, natural language processing, and how to train a bot with custom data.

## Project Layoutdd

```
.
├── .gitignore
├── main.py
└── README.md
```

-   `main.py`: The main script to create, train, and run the chatbot.
-   `README.md`: This file, containing instructions and information about the project.
-   `.gitignore`: A file that tells Git which files and folders to ignore.

After running the setup, you will also have:

-   `chatbot-env/`: A directory containing the Python virtual environment.
-   `db.sqlite3`: The SQLite database where the chatbot's training data is stored.

## Prerequisites (macOS)

-   Python 3.x (3.11 recommended for compatibility)
-   `pip` (Python's package installer)
-   A virtual environment

## Quick Setup

1.  **Create and activate a virtual environment:**

    ```bash
    python3.11 -m venv chatbot-env
    source chatbot-env/bin/activate
    ```

2.  **Install dependencies:**

    ```bash
    pip install chatterbot chatterbot-corpus pyyaml
    ```

3.  **Download the Spacy language model:**

    ```bash
    python -m spacy download en_core_web_sm
    ```

## How to Run

1.  **Train the chatbot and chat:**

    ```bash
    python3 main.py
    ```

    The first time you run this, it will train the bot using the English corpus and a small custom list. This will create the `db.sqlite3` file.

2.  **Start a conversation:**

    Type a message and press Enter. The chatbot will respond.

3.  **Exit the chat:**

    Type `exit` and press Enter to quit the program.

**Tip:** Training can take time. Once the `db.sqlite3` file is created, you can comment out the training lines in `main.py` for a much faster startup time!

## Extension Activities for Students

Here are some ideas to extend the lesson and let students get creative:

### 1. Give Your Bot a Custom Personality

You can train your chatbot on custom conversation lists to give it a unique personality.

**Example:** Let's create a pirate chatbot!

-   Create a new file called `pirate.yml` in a `corpus/` directory.

    ```yaml
    categories:
      - pirates
    conversations:
      - - "Ahoy!"
        - "Ahoy, matey!"
      - - "What's your name?"
        - "They call me Captain Chat."
      - - "Where is the treasure?"
        - "Arrr, that be a secret!"
    ```

-   Modify `main.py` to train on your new corpus file:

    ```python
    from chatterbot.trainers import ChatterBotCorpusTrainer

    trainer = ChatterBotCorpusTrainer(chatbot)
    trainer.train("./corpus/") # Train on the whole corpus directory
    ```

### 2. Save and Load the Trained Database

Training the bot every time can be slow. Modify `main.py` to only train if the database doesn't exist.

-   In `main.py`, you can check if `db.sqlite3` exists before training:

    ```python
    import os
    from chatterbot import ChatBot
    from chatterbot.trainers import ChatterBotCorpusTrainer, ListTrainer

    db_exists = os.path.exists('db.sqlite3')

    chatbot = ChatBot("My ChatBot")

    if not db_exists:
        print("Training chatbot...")
        # Train the chatbot
        trainer = ChatterBotCorpusTrainer(chatbot)
        trainer.train("chatterbot.corpus.english")

        list_trainer = ListTrainer(chatbot)
        list_trainer.train([
            "Hi, how are you?",
            "I'm good, thank you!",
            "What is your name?",
            "I am a chatbot.",
            "What can you do?",
            "I can chat with you!"
        ])
        print("Training complete!")

    # Function to chat with the bot
    def chat():
        # ... (rest of the chat function)
    ```

### 3. Experiment with Different Logic Adapters

Logic adapters determine how the chatbot selects a response. The default is `BestMatch`. You can try others!

-   **Example:** Use the `TimeLogicAdapter` to teach your bot to tell the time.

    ```python
    from chatterbot import ChatBot
    from chatterbot.logic import BestMatch, TimeLogicAdapter

    chatbot = ChatBot(
        "My ChatBot",
        logic_adapters=[
            {
                'import_path': 'chatterbot.logic.BestMatch',
                'default_response': 'I am sorry, but I do not understand.',
                'maximum_similarity_threshold': 0.90
            },
            'chatterbot.logic.TimeLogicAdapter'
        ]
    )
    ```

    Now you can ask the bot "What time is it?".

## Common Errors

**`AttributeError: 'list' object has no attribute 'split'`**

-   **Cause:** Calling `ChatterBotCorpusTrainer.train()` with a Python list. This trainer expects corpus path strings (e.g., `"chatterbot.corpus.english"`).
-   **Fix:** Use `ListTrainer` for Python lists and `ChatterBotCorpusTrainer` for corpus names.