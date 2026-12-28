# Day 1: Your own AI, on your own computer

▶️ Video: coming Sun 3 Jan 2027

Time: about 20 minutes, mostly download. No code needed.

## New words today

| Word | Meaning |
|---|---|
| AI model | A big file that guesses the next word, again and again, until there is a full answer |
| Open model | A model you can download and run yourself |
| Ollama | The free app that loads the model, like a video player loads a film |
| Terminal | A window where you type one line and the computer answers |
| Server | A computer (or program) that answers other computers |
| Hallucination | When an AI gives a wrong answer that sounds right |

## Step 1: install Ollama

1. Open <https://ollama.com/download>.
2. Choose Mac, Windows or Linux and install it like any other app.
3. Open Ollama once and leave it running.

You need about 4 GB of free space on Windows, plus 0.8 GB for the model.

## Step 2: open the terminal

- **Mac:** press Command + Space, type `Terminal`, press Enter.
- **Windows:** click Start, type `PowerShell`, press Enter.

Type this line and press Enter:

```
ollama --version
```

You should see a version number, for example `ollama version is 0.40.26`. Yours may be newer.

**It says "not found"?** Close the terminal, open Ollama again, then open a new terminal.

## Step 3: talk to your AI

```
ollama run gemma3:1b
```

- `ollama` is the app
- `run` means start
- `gemma3:1b` is the model: its name is Gemma 3, and `1b` means about 1 billion numbers inside

The first time, it downloads about 800 MB. When you see `>>>`, type your question and press Enter.

To stop, type `/bye` and press Enter.

## Your task

1. Ask it to explain something from your job.
2. Ask this three times: `How many times does the letter r appear in the word strawberry? Answer with one number.`
3. Ask: `What did I eat for breakfast today? One sentence.`
4. Switch off your wifi and ask: `What is the capital of France? One sentence.`

<details>
<summary>What I got</summary>

- Strawberry: 4, 6 and 4. The right answer is 3. I asked many more times later, and about half of the answers were right.
- Breakfast: "I ate toast with peanut butter." It can't know that, so it made something up.
- Without internet: "Paris is the capital of France." The model is a file on the disk, so it still works.

Your answers can be different. Day 4 shows why.

</details>

## Remove it again (optional)

```
ollama rm gemma3:1b
```

This deletes the model file. Then uninstall Ollama like any other app.
